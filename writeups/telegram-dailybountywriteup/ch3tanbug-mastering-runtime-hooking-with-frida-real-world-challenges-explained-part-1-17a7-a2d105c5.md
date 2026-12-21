# Mastering Runtime Hooking with Frida — Real-World Challenges Explained (Part -1)

- **Source URL:** https://medium.com/@ch3tanbug/mastering-runtime-hooking-with-frida-real-world-challenges-explained-part-1-17a7f57ea87b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250912034517/https://medium.com/@ch3tanbug/mastering-runtime-hooking-with-frida-real-world-challenges-explained-part-1-17a7f57ea87b
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9500 (id 9500)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Mastering Runtime Hooking with Frida — Real-World Challenges Explained (Part -1)

Hey folks! I know it’s been a while since I last published an article — but hey, better late than never, right? For those of you who are new here, I’m **Chetan Kashyap**, a security engineer passionate about digging into the internals of mobile applications. While there’s a wealth of content online about web pentesting, the mobile security space is still vastly underexplored.

In this series, we’re diving deep into **real-world challenges** to uncover how **runtime hooking** works using **Frida**, a powerful tool that every reverse engineer and mobile security enthusiast should have in their toolkit.

Please find all the labs uploaded on [Github](https://github.com/ch3tanbug/runtime-hooking-labs).

Let’s jump in.

## **🚀 What Is Frida?**

**Frida** is a dynamic instrumentation framework that lets you inject your own code into running applications. Think of it as your Swiss Army knife for reverse engineering, debugging, and dynamic analysis.

With Frida, you can:

- Hook into functions without source code access
- Trace internal behavior of black-box apps
- Intercept and modify network traffic
- Spy on or override internal logic — all in real time

All this is done using **JavaScript**, making Frida incredibly flexible and developer-friendly.

## **🧠 What Is Runtime Hooking?**

**Runtime hooking** refers to intercepting or modifying how an app behaves **while it’s running** — without touching the source code or recompiling the app.

In the Android world, runtime hooking is used for:

- Reverse engineering
- Debugging
- Mobile app security testing
- Game hacking
- App feature customization

By changing the runtime behavior of classes or functions, we can manipulate application logic and uncover vulnerabilities that would otherwise go unnoticed.

Tools like **Frida** and **Objection** make this process simpler. While Frida provides the core hooking capabilities, Objection builds on top of it to offer a user-friendly interface for mobile security assessments — no custom scripting needed.

## 🎯 The Challenge: Understand & Exploit Runtime Behavior

After decompiling the app using **Jadx**, we see that the `MainActivity` is exported. Within it, we discover two critical functions:

- `get_random()` – generates a random number
- `check()` – compares user input with a calculated result using this formula: `(i * 2) + 4 == i2`
- where `i` is the random number and `i2` is the user’s input.

## 🔧 Time to Hook

The goal? Hook the `get_random()` method to **return a predictable value** instead of a random one. For instance, if we make `get_random()` always return `1`, then: `(1 * 2) + 4 == 6`

So the correct answer will **always be 6**. This completely defeats the purpose of randomness, letting us win the challenge every time.

Here’s a simple Frida script to hook and override the return value of `get_random()` (full video walkthrough linked below):

```
Java.perform(()=>{
    const Activity = Java.use("com.ad2001.frida0x1.MainActivity");
    Activity.get_random.implementation = function(){
        console.log("original function returns", this.get_random());
        return 1;
    }
})
```
And boom — you’ve just bypassed the app’s intended logic.

## 🏁 Conclusion

This challenge demonstrates the **real-world impact** of runtime hooking. By modifying runtime behavior, attackers can manipulate application logic, bypass validation, or gain unauthorized access — all **without touching a single line of source code**.

If you enjoyed this write-up, feel free to clap, comment, or share your thoughts. Stay tuned for **Part 2**, where we’ll tackle more advanced mobile app exploitation scenarios.

Thanks for reading!

— *Chetan Kashyap*
