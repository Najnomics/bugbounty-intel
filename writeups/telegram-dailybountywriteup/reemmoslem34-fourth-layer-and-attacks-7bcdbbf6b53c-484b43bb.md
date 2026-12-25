# Fourth Layer And Attacks !

- **Source URL:** https://medium.com/@reemmoslem34/fourth-layer-and-attacks-7bcdbbf6b53c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240816013241/https://medium.com/@reemmoslem34/fourth-layer-and-attacks-7bcdbbf6b53c
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6985 (id 6985)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
تعالوا نختصر الحوار !

ال Layer الرابعة وشرحها على أسس ال Cyber Security 🍷

وطبعاً وهي ال Transport Layer 

وباختصار شديد هي وسيلة المواصلات الخاصة بالداتا وال Packets في شبكة الإنترنت 🤝

وأهم وسائلها وهي UDP / TCP Protocols 

وبكل بساطة برضو TCP هي المسؤولة عن توصيل الداتا بأمان وبدون ما يضيع حرف ولو حرف ضاع من رسالة كنت باعتها مثلاً فا بيرجع يبعت الرسالة كلها عشان يتأكد ان الحروف في ترتيبها الصحيح ومفيش حاجه ناقصه وبيستخدم في كل حاجة ما عدا الستريم أو أي حاجه live لأنه بطيء نسبياً عقبال ما يتأكد إن الرسالة مظبوطه 

والي بيستلم هذه المهمة هو ال UDP هو عشان يوفر لحضرتك السرعة دي فا بيستغنى عن التأكد من سلامتها

طب إرسال الداتا دي مش محتاجة تتأمن ؟

هنخيب ولا إي لا طبعاً !

أشهر إتنين مساعدين لهذه العملية وهم ال TLS و SSL Protocols

بمساعده من الSession Layer وبيتم التأمين في مرحلة ال TCP Connection ودا الي بيبدأ يبعت للطرف التاني يقوله أنا في الشبكه ( SYN ) فا الطرف التاني يقوله وأنا كمان في الشبكة ( ACK ) فا يقوله خلاص هبعتلك حاجة أستنى ( SYN ACK ) ...

قبل ما تسأل وتقول إي الفرق بين الإتنين Layer دول دلوقتي يا هندسه ...

الي بيبدأ الاتصال هو Transport Layer والي بيحافظ عليه Session Layer ..

والإتنين ماسكين الكونكشن وكل واحد بوظيفته ..

\- نخش في الموضوع على طول 😅 ...

فاكر أكيد المثال بتاع الواتساب وإنت بتبعت في الشات لصاحبك و أن رسايلك بتتبعت متشفره يا صديقي اليوزر أكيد من البوست الي فات ..

طب تخيل معايا في مشكلة في التشفير وال Attacker صارف ومكلف ومعاه كل الأدوات الي تساعده على فك أي تشفير وقاعد في نص طريق الرسالة بتاعه حضرتك وبياخدها قبل ما توصل لصاحبك ويفك التشفير ويشوف باعتله إي بقا .. 

دا ما يسمى MAN IN THE MIDDLE ATTACK : MIM

وفي منه ثلاث سيناريوهات 

- يفك التشفير ويقرأ الي في الشات ويبعت الرسالة لصاحبك تاني 

- يفك التشفير ويبعت لصاحبك رسالة تانية 

- يفك التشفير ليكم انتوا الاتنين ويبعت لأي حد فيكم أي حاجة 😅

ومع تاني Attack وهو ( Syn/Ack ) Flooding

ما هذا ؟

فاكر شرح ال DDOS في أول بوست لنا ؟ 

نفس الفكرة لكن هنا بدال ما بنبعت طلبات لدخول الموقع بالبوتات .. إنت هنا بتبعت طلبات بناء إتصال بال TCP Connection الي شرحناها وبيوقع جلسه الاتصال أو خط الشبكة المستخدم

وتالت Attack وهو TCP/IP Vulnerabilities

ومنها ال Sequence number attack 

وهو السيناريو التاني والتالت من MIM ال بيبدأ يعرف ال Sequence Number ودا بأسهل شرح له هو الدور بتاع الحرف في الرسالة بتاعتك 

( طبعا دا مثال ومش شرط يكون حرف في رسالة نصية ممكن أي حاجة لأن أي حاجه بتتجزأ وتتبعت علىى هيئة قطع صغيرة اسمها Segment عن طريق عملية ال Segmentation في هذه ال Layer ) فا بيبدأ يعرف دور الحرف الي عايز يغيره ويغير الحروف واحده واحده مثلاً

وبس كدا !

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

Let’s simplify the discussion!

Layer 4 and its explanation based on Cyber Security 🍷

This is the Transport Layer. In brief, it is the transportation method for data and packets across the Internet 🤝. Its primary protocols are UDP and TCP.

To put it simply, TCP ensures data is transmitted securely and without losing any part of it. If a letter is lost from a message you sent, TCP will resend the entire message to ensure all characters are in the correct order and nothing is missing. It is used in everything except streaming or live activities because it is relatively slow, as it verifies that the message is correct.

UDP, on the other hand, provides speed by not checking the data's integrity.

But isn’t data transmission supposed to be secure?

Of course! The two main protocols that assist in this process are TLS and SSL. They work with the Session Layer to secure the data during the TCP connection phase. This phase starts with one side sending a SYN message to the other, which responds with an ACK, and then the first side sends a SYN-ACK to confirm the connection.

Now, what’s the difference between these two layers?

The Transport Layer initiates the connection, while the Session Layer maintains it. Both work together, each fulfilling its role.

\- Let’s get straight to the point 😅 ...

You’re likely familiar with the WhatsApp example where your messages are sent encrypted. Imagine an attacker with the tools to decrypt messages intercepts your message mid-transmission and reads it before it reaches the recipient. This is called a Man-in-the-Middle Attack (MIM). There are three scenarios:

1. The attacker decrypts and reads the chat, then forwards the message to the recipient.

2. The attacker decrypts the message and sends a different message to the recipient.

3. The attacker decrypts messages from both parties and sends any message to either party.

The second attack is SYN/ACK Flooding. 

What is this?

Remember the DDOS explanation from our first post? It’s similar, but instead of sending requests to a website with bots, here you’re sending connection requests with TCP, which disrupts the connection session or the network line used.

The third attack is TCP/IP Vulnerabilities, including the Sequence Number Attack. This involves manipulating the sequence number, which is like the role of a letter in your message. Any data is split into segments and sent in pieces. The attacker identifies and alters sequence numbers to manipulate the message.

And that’s it!
