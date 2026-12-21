# Hooking React Native JS Code with Frida by Modifying the Hermes Engine

- **Source URL:** https://medium.com/@Ano_F_/hooking-react-native-js-code-with-frida-by-modifying-the-hermes-engine-2ab403492cde
- **Fetched from:** https://medium.com/feed/@Ano_F_
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15055 (id 15055)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
I like Frida a lot. Most of the time, when I have to verify anything, whether it is a mobile application or a desktop application, I rely on Frida to hook, debug and log. It is the first tool I open along with Ghidra or Jadx.

The problem comes when the application is a hybrid application. React Native, Flutter and similar frameworks are different, and direct hooking with Frida is not possible on the code the developer wrote. It can be done on the native code of the hybrid framework, as at the end of the day every hybrid application is C or C++ at the bottom. The framework, the library or the engine, it is always there.

But when I am testing an application, I want to hook into the actual application code, the JS or TypeScript code written by the developer, like a \`login\` function. I don’t want to hook the lib, the engine or the framework code.

This is not a fully ready solution. This is just a random experiment I was trying to see if I can hook into the JS code of a React Native application. The idea comes from Flutter. If you have worked with Flutter on desktop or mobile applications you know how the snapshot reversing concept works. One of the solutions I like there is directly modifying the Flutter engine C++ source code, and in the actual application replace the engine with the modified one. I randomly tried the same thing on React Native this time, only to see if we can add or find a method where we can add a custom hooking solution or plug Frida into it.

One of the methods was directly adding a function in the part of the engine that loads the bytecode, but it didn’t work as I expected.

### **Basics**

If you are not familiar with how React Native works on Android, the short version is this. The developer writes the code in JavaScript or TypeScript. During the build, the code is bundled by Metro, and then compiled by the Hermes compiler into Hermes bytecode (HBC). The bundle file is assets/index.android.bundle inside the APK. At runtime, the application loads the Hermes engine, which is the file lib/\<abi>/libhermesvm.so, and the engine runs the bytecode.

So there are two important files in a React Native application:

- assets/index.android.bundle: This is the developer’s code, compiled into bytecode, not readable JS anymore.
- lib/\<abi>/libhermesvm.so: This is the Hermes engine. It can be reversed using Ghidra or IDA, but it is C++ and the engine is not the code I want to hook.

In my previous blog on Cordova I mentioned that React Native uses a JavaScript VM and creates a bundle that doesn’t fully disclose the actual source. This is the reason Frida can’t just see a function called \`checkLogin\`. The function doesn’t exist as a native function, it is just bytecode that is run by the interpreter loop of the engine.

Hermes is open source, so we can get the same version of the engine as the application, change it, build it and replace the file in the APK. That is the same as the Flutter engine idea.

### **Test Application**

I decided to create a React Native application myself, the application code is in App.tsx:

const ADMIN\_PASSWORD = 'S3cr3t!Prod#2026';

function checkLogin(user: string, pass: string): boolean {

return user === 'admin' && pass === ADMIN\_PASSWORD;

}

function isPremiumUser(user: string): boolean {

const flags: Record\<string, boolean> = { admin: true, guest: false };

return flags\[user\] === true;

}

I wanted to test this on an application that looks like a production application, so I built it as a release build. The release build has R8 minify and resource shrink enabled, debuggable false, and the Hermes compiler with the -O flag. All of this is in android/app/build.gradle.

def enableProguardInReleaseBuilds = true

hermesFlags = \["-O"\]

release {

signingConfig signingConfigs.release

debuggable false

minifyEnabled enableProguardInReleaseBuilds

shrinkResources true

}

One thing I found by default, a React Native release build with Hermes does not minify the JavaScript code. I was expecting the function names to be gone like the old way. After checking the React Native Gradle plugin source code, I found it is minifyEnabled = !hermesEnabled, which means when Hermes is enabled, the plugin sends — minify false. And even if we send — minify true, Metro skips the minify for the default \`hermes-stable\` transform profile.

So a normal production React Native application has readable function names. To get a hardened bundle I had to pass the arguments manually in the react {} block of android/app/build.gradle:

extraPackagerArgs = \[“ — unstable-transform-profile”, “default”, “ — minify”, “true”\]

and add the mangle option of Terser in metro.config.js. After this, the function names are gone from the bundle.

### **Finding the Hermes Version**

The engine must be the same as the one the application uses. If it is a different version the bytecode will not load or the application will crash. So the first thing is to find the version, and we can do it with a few simple commands directly on the APK.

First, check that the application uses Hermes at all. The APK should have the engine library and the bundle file.

$> unzip -l app.apk | grep -i -E "libhermes|index.android.bundle"

2744512 lib/x86\_64/libhermesvm.so

2620000 lib/arm64-v8a/libhermesvm.so

1168586 assets/index.android.bundle

(In older React Native versions the engine file is named libhermes.so.)

Now read the header of the bundle. The bytecode version is stored in the first 12 bytes of \`assets/index.android.bundle\`: 8 bytes of magic number, and after that 4 bytes with the bytecode version.

$> unzip -p app.apk assets/index.android.bundle | xxd -l 12

00000000: c61f bc03 c103 191f 6300 0000 ........c...

Let’s read it:

c6 1f bc 03 c1 03 19 1f     the magic number of Hermes bytecode (0x1F1903C103BC1FC6, little endian)

63 00 00 00 the bytecode version, little endian: 0x63 = 99

If the first 8 bytes are not c6 1f bc 03 c1 03 19 1f, the bundle is not Hermes bytecode, it can be plain JavaScript or another engine like JSC.

In my application the version is **99**. Now we need to know which Hermes release is that. The bytecode version is defined in one file of the Hermes source code, [include/hermes/BCGen/HBC/BytecodeVersion.h](https://github.com/meta/hermes/blob/hermes-v260318099.0.9/include/hermes/BCGen/HBC/BytecodeVersion.h).

### **Method 1: Dumping the Bytecode**

The first thing I tried was to find the place where the engine receives the bytecode and add a function there. If I can get the bytecode there, I can dump it. The code of Hermes is in the file [API/hermes/hermes.cpp](https://github.com/meta/hermes/blob/hermes-v260318099.0.9/API/hermes/hermes.cpp). There are two functions where the engine receives a bytecode buffer:

- [HermesRuntimeImpl::evaluateJavaScriptWithSourceMap](https://github.com/meta/hermes/blob/hermes-v260318099.0.9/API/hermes/hermes.cpp#L1930) (line 1930)
- [HermesRuntimeImpl::prepareJavaScriptWithSourceMap](https://github.com/meta/hermes/blob/hermes-v260318099.0.9/API/hermes/hermes.cpp#L2055) (line 2055)

I added a new function researchDumpHbc in the same file, just before evaluateJavaScriptWithSourceMap, and call it from both functions when the buffer is bytecode.

static void researchDumpHbc(const uint8\_t \*data, size\_t len,

const std::string &sourceURL) {

static std::atomic\<int> counter{0};

char pkg\[256\] = {0};

FILE \*cf = fopen("/proc/self/cmdline", "r");

if (cf) { size\_t n = fread(pkg, 1, sizeof(pkg) - 1, cf); pkg\[n\] = 0; fclose(cf); }

int idx = counter++;

std::string path = std::string("/data/data/") + pkg + "/files/hbcdump\_" +

std::to\_string(idx) + ".hbc";

FILE \*f = fopen(path.c\_str(), "wb");

if (f) { fwrite(data, 1, len, f); fclose(f); }

\_\_android\_log\_print(ANDROID\_LOG\_INFO, "HermesDump",

"HBC buffer #%d size=%zu url=%s -> %s",

idx, len, sourceURL.c\_str(), path.c\_str());

}

// in evaluateJavaScriptWithSourceMap, after isBytecode is calculated

if (isBytecode)

researchDumpHbc(buffer->data(), buffer->size(), sourceURL);

// in prepareJavaScriptWithSourceMap, in the branch where the input is already bytecode

researchDumpHbc(jsiBuffer->data(), jsiBuffer->size(), sourceURL);

The function reads the package name from /proc/self/cmdline, and saves every bytecode buffer the engine receives in the application's private folder. I built the engine, replaced it in the APK and ran the application, and I can see the log.

$> adb logcat -s HermesDump

HermesDump: HBC buffer #0 size=925920 url=index.android.bundle -> /data/data/com.hermeslab/files/hbcdump\_0.hbc (ok)

So the method works, but not as I expected. I was hoping for something more useful than the file I can already get by unzipping the APK. The engine doesn’t have the JS code, a release build has only bytecode, so there is no JS to dump. Making the engine print JS means writing a decompiler inside the engine, which is not what I can do and not worth investing time.

### **Method 2: Hooking the Interpreter Loop**

I need to hook the function. So let’s see how Hermes runs the code.

Hermes has one big function that reads the bytecode instructions one by one, the interpreter: Interpreter::interpretFunction in the file [lib/VM/Interpreter.cpp](https://github.com/meta/hermes/blob/hermes-v260318099.0.9/lib/VM/Interpreter.cpp). When a JS function calls another JS function, the engine doesn’t call a C++ function. It prepares a new stack frame and jumps to a label called tailCall:. Every bytecode function goes through this one label when it starts. And when the function returns, it goes through the Ret instruction.

That is a good place to add the hook. I added two lines in [lib/VM/Interpreter.cpp](https://github.com/meta/hermes/blob/hermes-v260318099.0.9/lib/VM/Interpreter.cpp). The first one is at the tailCall: label

Original [line 643](https://github.com/meta/hermes/blob/hermes-v260318099.0.9/lib/VM/Interpreter.cpp#L643):

tailCall:

PROFILER\_ENTER\_FUNCTION(curCodeBlock);

researchTraceEnter(runtime, curCodeBlock); // new added

The second one is in the Ret case, original [line 1429](https://github.com/meta/hermes/blob/hermes-v260318099.0.9/lib/VM/Interpreter.cpp#L1429)

researchTraceLeave(curCodeBlock, O1REG(Ret));   // new added

// Store the return value.

res = O1REG(Ret);

curCodeBlock is the function that is going to run, it has the name and the function ID. The arguments are in the current stack frame. And O1REG(Ret) is the register that has the value which is returned.

I don’t want to build the engine every time I want to hook a different function. So I added a small rule table in the memory of the engine and two exported C functions, in the same file, before [Runtime::interpretFunctionImpl](https://github.com/meta/hermes/blob/hermes-v260318099.0.9/lib/VM/Interpreter.cpp#L393) (line 393):

```
extern "C" {
__attribute__((visibility("default"), used))
int hermes_hook_set(const char *name, const char *spec);
__attribute__((visibility("default"), used))
void hermes_hook_clear(void);
}
```
The Hermes build uses -fvisibility=hidden, so without the visibility(“default”) the function will not be exported from the .so file and Frida will not find it.

The rule has a name and a spec. The name is the function name, \* for all functions, or #\<function id>. The spec is a small text:

trace       log every call with the arguments and the return value

ret=true force the function to return true (false, null, undefined and numbers also work)

arg0=42 replace the argument 0

off remove the rule

The other new things in the same file:

- ruleTable() is the map of rules, with a mutex.
- lookupRule finds the rules that match a function, by name, by #id and the \* trace-all rule.
- researchTraceEnter runs at the function start, it logs the name and the arguments, and can replace an argument in the frame.
- researchTraceLeave runs at Ret, it logs the return value and can replace the register that is returned.

Changing the return value is just this line in researchTraceLeave:

```
if (r.ret.kind != RKind::None) {
  retReg = toHV(r.ret);
}
```
When there is no rule, the cost is one atomic load for every function call. The code never allocates on the GC heap, so I can read the string for logging, but I can’t set a string as an argument or as the return value. Only true, false, null, undefined and numbers.

Next, we need to build and compile, we can follow the doc, and it's simple.

### **Replacing the Engine**

The APK is just a zip file, so we only need to replace the .so file inside it, align it, sign it and install it. I wrote a small Python script repack.py to copy the APK and replace the file.

$> python repack.py app.apk app-new.apk lib/x86\_64/libhermesvm.so=libhermesvm.so

$> zipalign -f -P 16 4 app-new.apk app-aligned.apk

$> apksigner sign --ks release.keystore --out app-patched.apk app-aligned.apk

$> adb install -r app-patched.apk

### **Frida Script**

Now the Frida part. frida-server is running as root on the Android.

The Frida script is very simple. It doesn’t hook the JS function, it only finds the two functions that I exported from the engine and calls them. The hook itself runs inside the engine. Everything is plain JavaScript and the normal frida CLI, nothing else is needed. Full file: hermes\_hook.js.

const RULES = \[

\['\*', 'trace'\], // trace every function

// \['#4054', 'trace'\], \['#4054', 'ret=true'\],

\];

function init() {

const mod = Process.findModuleByName('libhermesvm.so');

if (mod === null) return false;

setRule = new NativeFunction(mod.getExportByName('hermes\_hook\_set'),

'int', \['pointer', 'pointer'\]);

clearRules = new NativeFunction(mod.getExportByName('hermes\_hook\_clear'), 'void', \[\]);

// show the engine log lines in the frida console

Interceptor.attach(Process.getModuleByName('liblog.so')

.getExportByName('\_\_android\_log\_print'), {

onEnter(args) {

if (args\[1\].readUtf8String() === 'HermesTrace') console.log(args\[3\].readUtf8String());

},

});

clearRules();

RULES.forEach(r => hook(r\[0\], r\[1\]));

return true;

}

function hook(name, spec) {

setRule(Memory.allocUtf8String(name), Memory.allocUtf8String(spec));

}

function clearAll() { clearRules(); }

if (!init()) { // wait for the engine, works with -f spawn too

const t = setInterval(() => { if (init()) clearInterval(t); }, 200);

}

Attach it to the running application with the CLI:

$> frida -U -N com.prodlab -l hermes\_hook.js

Let's log in to the application without a Frida hook running

Now the same login with the Frida script, with the rule to make the login function return true. This is the output in the Frida console:

\[rule\] #4054 ret=true -> rc=0

-> #4054("sourav", "password")

\<- #4054 = false \[overridden -> true\]

-> #4055("sourav")

\<- #4055 = false

The log shows the function got sourav and password as arguments and returned false, and we changed it to true. The application accepts the login.

The application shows \[FREE\] because the second function, the premium check, returned false for sourav. Let’s add one more rule and make it return true.

```
[Android Emulator 5554::com.prodlab ]-> hook('#4055', 'trace')
[Android Emulator 5554::com.prodlab ]-> hook('#4055', 'ret=true')
```
Then login again:

```
-> #4054("sourav", "password")
<- #4054 = false [overridden -> true]
-> #4055("sourav")
<- #4055 = false [overridden -> true]
```
So with the wrong username and the wrong password we are a premium user. These are not exported functions and not global, they are private functions inside the bundle, and we changed them from a Frida script.

### Function Names and Function ID

This is the reason I built the minify application. In my first test application the function names were in the bytecode, so I could write the rule with the function name checkLogin and it worked. After I enabled the real minify, the trace of the login function looks like this:

```
-> ("admin", "S3cr3t!Prod#2026")
<-  = true
```
The function doesn’t have any name. A hook based on the name will not work anymore. What the engine always has is the function ID, the index of the function in the bytecode file, CodeBlock::getFunctionID(). I added it to the trace, so now every line shows name#id, and the rule can use #\<id> as the name.

The process is:

1. Add the rule \* with trace and do the action in the application, like login.
2. Search the output for the call with the values we typed.
3. Use the function ID from that line in the rule.

$> frida -U -N com.prodlab -l hermes\_hook.js

\[Android Emulator 5554::com.prodlab \]-> hook('#4054', 'trace')

\[Android Emulator 5554::com.prodlab \]-> hook('#4054', 'ret=true')

The function ID is the same for one build of the application, but it will change when the JS code is built again, so we need to find it again for every new version.

### Limitations

I said this is a random experiment, so these are the things that don’t work or I didn’t test.

I can read strings for logging but I can’t set a string as an argument or return value, only true, false, null, undefined and numbers. Creating a string means allocating memory inside the interpreter loop, and I didn’t want to touch the GC part.

The engine must be the same version as the application and the application must be repackaged and signed again. If the application has a signature check, root or Frida detection, those need a separate bypass.

The async function and generator resume don’t go through the tailCall: label, so those calls are not traced.

The method might not work on every application, it depends on the Hermes version and how the application is built. But I like that the C++ part is done only once. After that everything is a Frida script again.

### Files I Changed

All links point to the original Hermes repository ([https://github.com/meta/hermes](https://github.com/meta/hermes)), at the tag hermes-v260318099.0.9, the version the application uses.

All the Frida hooking changes (Method 2) are in one commit on my fork, on top of the same tag. You can see the full diff here:

[https://github.com/Anof-cyber/hermes/commit/54a698837bec52367f570d928b6a8792a5fdefbb](https://github.com/Anof-cyber/hermes/commit/54a698837bec52367f570d928b6a8792a5fdefbb)

You can find me on the following channels:

Twitter/X — [https://x.com/Ano\_F\_](https://x.com/Ano_F_)

GitHub — [https://github.com/Anof-cyber/](https://github.com/Anof-cyber/)

Linkedin — [https://www.linkedin.com/in/sourav-kalal/](https://www.linkedin.com/in/sourav-kalal/)
