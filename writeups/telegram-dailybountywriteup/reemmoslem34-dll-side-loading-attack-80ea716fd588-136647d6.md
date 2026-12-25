# Dll Side Loading Attack

- **Source URL:** https://medium.com/@reemmoslem34/dll-side-loading-attack-80ea716fd588?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240924060000/https://medium.com/@reemmoslem34/dll-side-loading-attack-80ea716fd588
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7298 (id 7298)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
In the name of Allah, let’s summarize a new discussion on Cyber Security Attack.

CVE-2023-29059 has been recorded on MITRE.

\- Let’s get back to our topic..

It is said that there is a group called Labyrinth Chollima. Honestly, I don’t remember the full story, but they executed a DLL Side Loading Attack.

\- What is this?

I talked about DLLs more thoroughly in a previous post, which you can refer to after finishing reading this.

But briefly, we can say it is a library of functions for many applications on your OS.

This file, as mentioned, is only executed when needed, even if you run the program containing that function.

So, the OS or operating system has to refer to the file path every time it is needed.

What if we put malware with morphic properties, as discussed in the previous conversation?

Exactly, even if any vendor blocks the DLL file, we can still put it in malware.

The concept of Side Loading is that we managed to run the malware code alongside the DLL file.

In this attack, the program running was 3CXDesktopApp, a video call application, as I understand it.

It had functions in two files:

ffmpeg.dll and d3dcompiler\_47.dll.

The function was in ffmpeg.dll, and then it executed d3dcompiler\_47.dll, which contained embedded shellcode.

When the program needed the function, it executed, and the malware code downloaded malicious files from GitHub, like info stealers, and established encrypted communication with a C2 server, using RC4 for encryption.

It generally doesn’t need anything else.

— — — — — — — — — — — — — — —

بسم الله تعالوا نختصر حوار جديد Cyber Security Attack

اتسجل CVE-2023-29059 على MITRE

- نرجع لموضوعنا ..

يحكى أن هناك مجموعة اسمها Labyrinth Chollima وبصراحة مش فاكرة القصة بس نفذوا Dll Side Loading Attack ..

-ايش هذا

اتكلمت عن ال Dll بشكل أفضل في بوست سابق ممكن ترجعله بعد ما تخلص قراءة ..

بس باختصار شديد نقدر نقول انه مكتبة لـ functions كتير لـ Applications كتير للـ Os بتاع حضرتك ..

الملف دا زي ما قولنا مش بنعمله Execute إلا لما نحتاج الـ Function حتى لو شغلنا البرنامج الي فيه الـ Function دي ..

فا بالتالي الـOs أو نظام التشغيل بيضطر يرجع للـ Path للفايل كله كل ما يحتاجه ...

طيب برضو لو حطينا Malware جميل فيه خاصية الـ Morphic الي اتكلمنا عليها في الحوار الي فات ؟

بالظبط حتى لو أي Vendor عمل Block للـ dll file هنقدر نحط في Malware برضو ..

المهم يعني مفهوم ال Side Loading اننا قدرنا نشغل الـ Malware Code غصب جنب ال Dll File 

بيقولك يا بشمهندس في الـ Attack البرنامج الي كان شغال هو 3CXDesktopApp ودا برنامج Video Call الي فهمته يعني ..

ودا كان فيه Functions له في Two Files :

ffmpeg.dll & d3dcompiler\_47.dll

الـ Function كانت في ffmpeg.dll وبعدين شغل d3dcompiler\_47.dll إلي كان فيه empeded shellcode ..

لما البرنامج احتاج الـ Function اشتغل والـ Malware Code دا راح نزل Malicious Files من GitHub زي الـ info stealer وعمل encrypted communication with c2 server واستخدم في الـ Encryption دا RC4 ..

هو مش محتاج حاجه تاني عامه 😅 ..

وبس كدا ..
