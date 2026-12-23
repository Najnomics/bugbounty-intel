# Introduction to Symbolic Execution

- **Source URL:** https://ari5ti.medium.com/introduction-to-symbolic-execution-how-it-works-tools-a-practical-angr-walkthrough-0acd3e30ab62?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251012180746/https://ari5ti.medium.com/introduction-to-symbolic-execution-how-it-works-tools-a-practical-angr-walkthrough-0acd3e30ab62
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11152 (id 11152)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Introduction to Symbolic Execution: How It Works, Tools & a Practical Angr Walkthrough

*Imagine a bug in a large codebase that only shows up when two variables meet in a rare condition — you never hit it through fuzzing or random testing. Symbolic execution can help find such bugs by reasoning about all possible inputs.*

In this post you’ll learn how symbolic execution works, why it’s useful for Android native code, and how to solve a real Android crackme using **Angr**.

Understanding symbolic execution might sound complicated, but let’s try to make simple.

Normally, when a program runs it takes real inputs.

```
# python code example 
x = 5
if x > 0:
    print("Positive - Input greater than 0")
else:
    print("Negative - Input not greater than 0")
```
Here, *x = 5* is a **real input**, and the program prints **Positive**.

In **symbolic execution**, instead of using real inputs, we use **symbols** to represent possible inputs. For example, we say `x = X` (where `X` can be anything)(you can take any variable as a placeholder).

Now, the program doesn’t run with just one value. Instead, it explores/tracks **all possible paths** the program could take without giving specific inputs:

- If *X > 0* → path leads to "Positive"
- If *X ≤ 0* → path leads to "Negative"

## Why is Symbolic Execution Useful?

1. **Bug finding** — It can automatically discover cases where the program may crash.
2. **Security testing** — It can find hidden vulnerabilities like SQL injection, insecure storage or privilege escalation by exploring paths attackers might exploit.
3. **Test case generation** (**Automated Testing**)— It creates input values that cover all possible branches in the program.
4. **Malware Analysis:** Understanding hidden or suspicious behaviors.

Lets see how it can be useful by taking login system as an example:

```
if password == "admin123":
  access = True
else:
  access = False
```
With symbolic execution:

- It replaces ***password*** with a symbol ***P.***
- It finds the condition ***P == "admin123”*** for access.
- It also finds ***P != “admin123”*** for denial.

So, it automatically generates test inputs:

- ***P = “admin123”***(success)
- ***P = anything else*** (failure)

**Why in Android security?**

We can use symbolic execution to analyse Android applications (APKs) to uncover bugs, vulnerabilities or security flaws either in automated or semi-automated way. *Especially while dealing with problems where you need to find a correct input for reaching a certain block of code.*

Enough theory, let’s apply it.

We will solve a simple android crackme challenge ***Android Licence Validator*** using the **Angr** binary analysis framework as our symbolic execution engine.

*Android Licence Validator* implements a key validation function in native code, packaged as a standalone **ELF** executable for android devices. Analyzing native code is often more challenging than java, which is why critical business logic is frequently written this way.

This can be applied when dealing with android apps that include obfuscated native libraries. In fact, obfuscated code is often put into native libraries specifically to make the process of de-obfuscation more challenging.

*Watch my full tutorial where I apply symbolic execution with the angr framework to solve a real-world Android Crackme step by step.*


Back story goes like

A brand new Android app sparks your interest. Of course, you are planning to purchase a license for the app eventually, but you’d still appreciate a test run before shelling out $1. Unfortunately no keygen is available! Generate a valid serial key that is accepted by this app.


**Note:** Executable is compiled for arm architecture.

**Installation:**

Run the following cmd’s in shell to copy the binary to your android device, make it executable and execute with sample serial.

```
 $ adb push validate /data/local/tmp
 [100%] /data/local/tmp/validate
 $ adb shell chmod 755 /data/local/tmp/validate
 $ adb shell /data/local/tmp/validate
 Usage: ./validate <serial>
 $ adb shell /data/local/tmp/validate 12345
 Incorrect serial (wrong format).
```
So far so good, but we know nothing about what a valid license key looks like.

To get started, Let us open the ELF executable in a disassembler. Here we use radare2 with gui plugin [iaito](https://github.com/radareorg/iaito/releases)

**NOTE:** Deb file and Flatpak doesn’t work. use the below steps to build from source.

```
$ sudo apt install git qttools5-dev qttools5-dev-tools qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools libqt5svg5-dev make pkg-config build-essential
$ git clone https://github.com/radareorg/radare2 && radare2/sys/install.sh
$ git clone https://github.com/radareorg/iaito.git && cd iaito
$ ./configure
$ make
$ sudo make install
$ iaito
```
Click on **continue** and select the **validate** file to open and click on **start** and click on **ok** with default load options.

It is important to note that the binary is PIE-enabled and iaito chooses to load the binary at 0x0 as image base address.

When a binary is **PIE-enabled** (**Position Independent Executable**), it means the code is compiled in a way that allows it to be loaded at **any memory address**, rather than a fixed one. This is a security feature that works hand-in-hand with **ASLR (Address Space Layout Randomization)**.

Double click on any item in the functions sidebar or click on the **disassembly** tab to open the disassembler.

It’s common to start the analysis with the main function, as its typically the entry point of a program but the function names have been stripped from the binary. However, especially in embedded systems or stripped binaries, the main function might not be explicitly named.

Let us hope there are enough debugging strings to provide us a context to the code.

We know few strings from the above execution like ***Incorrect serial (wrong format)*** . switch to **Strings** tab and search for the same string.

double click on the 1st item, this will take us to its address *0x00001a98.*

Lets analyze the code around the highlighted string as surrounding code will likely contain the validation logic itself, including the checks performed on the serial number input and the conditions that determine whether the “Incorrect serial” message is displayed.

scrolling above the string location, found this section which looks important as we can see the **product activation** and **incorrect serial** message.

```
0x00001834                     mov      r3,     r0
0x00001838                     cmp      r4,     r3
0x0000183c                     bne      0x1854              ; unlikely
```
Lets understand the instructions around the message.

- ***r0*** likely holds the result of the validation function.
- ***r4*** is probably the expected value (e.g., ***1*** for success).
- bne (branch if not equal). If they don't match, it jumps to ***0X1854***

lets analyse the code further down and see if we can find the start of the main function

```
0x00001864       sub      sp,     fp,     8
0x00001868       pop      {r4,    fp,     pc} # restore registers and return
```
the above instructions are cleaning up the stack and returns and the below instructions are the standard ***functions prologue (***few lines of code at the beginning of a function***)*** to setup stack frame

```
0x00001874       push     {fp,    lr}  # save frame pointer and link register
0x00001878       add      fp,     sp,     4   ; r13  # set up new frame pointer
0x0000187c       sub      sp,     sp,     0x28  # allocate 0x28 bytes on stack
```
that means **0x00001874** is the main function address and we can verify by looking at the content like ***str\_len***, ***base32\_decode***, ***check\_license.*** and will still analyse to understand few more instructions.

```
0x00001880       str      r0,     [fp, -0x20] # argc
0x00001884       str      r1,     [fp, -0x24] # argv
```
saves cmd line arguments.

```
0x00001888       ldr      r3,     [fp, -0x20]    # load argc
0x0000188c       cmp      r3,     2  # compare and branch
0x00001890       beq      0x1898     ; unlikely  # branch if argc == 2
```
Checks if the user provided one argument (besides program name). If not, it likely exits or prints usage instructions.

Now, that we have identified the entry function at offset ***0x00001874.*** We will also try to identify the code regions which are suitable for symbolic execution

***strlen*** is called at offset **0x000018a8** and the returned value is compared to ***0x10*** at offset **0x000018b0.**

Immediately after that, the input string is passed to a base32 decoding function at offset **0x00001340.**

*This provide us with valuable information that the input licence key is a base32-encoded 16-character string (total 10 bytes in raw)*

`0x000018ec       mov      r2,     0x10  # 10 bytes -> 16 decimal`
The decoded input is then passed to the function at offset **0x00001760,** which validates the licence key as shown below in disassembly.

This function is having the core validation logic, there is a loop present at **0x00001784** which performs the **XOR** operation at offset **0x00001798** to check if input serial matches a specific pattern**.**

XOR is a very commonly used technique to *encrypt* information where obfuscation is the goal rather than security. **XOR should not be used for any serious encryption**, as it can be cracked using frequency analysis. Therefore, the mere presence of XOR encryption in such a validation logic always requires special attention and analysis.


moving forward, at offset **0x000017dc,** the XOR decoded value obtained from above is being compared against the return value from a sub-function call at **0x000017e8.**

Clearly this function is not complex and can be analyzed manually, but still remains a heavy task. Especially while working on a big code base, time is a major constraint and would be great to automate such analysis.

Dynamic symbolic execution is helpful in exactly these situations. the symbolic execution engine can determine each byte of the input string by mapping a path between the first instruction of the licence check (at **0x00001760**) and the code that prints the “***Product activation passed***” message (at **0x00001840**).

The constraints obtained from the above steps are passed to a solver engine, which finds an input that satisfies them (a **valid licence key**).

we need to perform several steps to initialize **Angr’s** symbolic execution engine:

- Load the binary into a **Project,** which is the starting point for any kind of analysis in **Angr**.
- Pass the address from which the analysis should start. In this case, we will initialize the state with the first instruction of the serial validation function. This makes the problem significantly easier to solve because you avoid symbolically executing the Base32 implementation.
- Pass the address of the code block that the analysis should reach. In this case, that’s the offset **0x00001840,** where the code responsible for printing the "Product activation passed" message is located.
- Also, specify the addresses that the analysis should not reach. In this case, the code block that prints the “Incorrect serial” message at **0x00001854** is not interesting.

**Note that the Angr loader will load the PIE executable with a base address of 0x400000, which needs to be added to the offsets from iaito before passing it to angr.**


The final solution script is below:

```
import angr # version: 9.2
import base64
load_options = {}
b = angr.Project("./validate", load_options = load_options)
# The key validation function starts at 0x401760, so that's where we create the initial state
# This speeds things up a lot because we're bypassing the Base32-encoder
options = {
  angr.options.SYMBOL_FILL_UNCONSTRAINED_MEMORY,
  angr.options.ZERO_FILL_UNCONSTRAINED_REGISTERS,
}
state = b.factory.blank_state(addr=0x401760, add_options=options)
simgr = b.factory.simulation_manager(state)
simgr.explore(find=0x401840, avoid=0x401854)
# 0x401840 = Product activation passed
# 0x401854 = Incorrect serial
found = simgr.found[0]
# Get the solution string from *(R11- 0x20).
addr = found.memory.load(found.regs.r11- 0x20, 1, endness="Iend_LE")
concrete_addr = found.solver.eval(addr)
solution = found.solver.eval(found.memory.load(concrete_addr,10), cast_to=bytes)
print(base64.b32encode(solution))
```
**What Angr does in Symbolic Execution**

- Angr looks at all the different ways a program might run based on the input.
- It builds a kind of decision(binary) tree showing every possible path the program could take.
- For each path, it creates a math equation that describes the conditions needed to follow that path.
- Angr sends these equations to a solver, which figures out real input values that make those paths happen.
- You can see the successful paths (the ones that meet your goal) in `simulation_manager.found`.

**What’s Happening in the script**

- The script is trying to figure out the correct input (license key) that makes the program say “activation successful.”
- The key clue comes from the function at address **0x00001760,** which checks if the input is valid.
- Inside that function, the input string (passed in register **R0**) is saved to a local variable on the stack at **fp — 0x20.**
- Later in the script, we use this same memory location — **fp — 0x20** —to ask Angr’s solver: “What input value must have been here to reach the success state?”
- In ARMv7, **R11** is the **frame pointer** (**fp**).
- So **R11–0x20** points to the exact spot where the input string was stored.
- That’s how the script knows where to look for the solution.

Running this script should return the following output:

```
python3 symbolic.py
b'BRAE6AAMIBNAAIIA'
```
Now, you can run the validate binary on your android device to verify the solution.

**Note:** You may obtain different solutions using the script, as there are multiple valid licence keys possible.
