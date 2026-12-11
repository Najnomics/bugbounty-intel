# ZDay Olarak Bulduğum PostMessage XSS Zafiyetinin Analizi

- **Source URL:** https://grolar.medium.com/zday-olarak-buldu%C4%9Fum-postmessage-xss-zafiyetinin-analizi-4c81471e32e5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240717034954/https://grolar.medium.com/zday-olarak-buldu%C4%9Fum-postmessage-xss-zafiyetinin-analizi-4c81471e32e5
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6507 (id 6507)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Geçen yıl bulduğum bir güvenlik açığı hakkında yazmak istiyorum. Bu açığı bugün tekrar kontrol ettiğimde, basit bir arama ile 100'den fazla yerde hala self olarak çalıştığını gördüm. Postmessage xss hakkındaki bir kaç tane güzel kaynağı aşağıya bırakacağım.

# Keşif

Zafiyeti test etmek için \`message event listener\` kodunu incelerken şu adımları izledim:

İlk olarak, XSS elde edebileceğim sink’leri inceliyorum. Bu sink’leri internetten bulabilirsiniz (1), ama ben genellikle konsolda şüphelendiğim yerleri test etmeyi tercih ediyorum.

Sonra bu kodu tetiklemek için gereken koşulları anlamaya ve sağlamaya çalışıyorum. Tarayıcının debuggerı ile kodla biraz uğraştıktan sonra ilk vaka olan \`iframe resize\` ile XSS elde ediyorum. Burada görebileceğiniz gibi karmaşık koşullar yok, sadece basit bir şekilde \`type\` kontrol ediliyor.

\`type\`’ı daha önceden gönderilen mesajlardan elde edip payload’ı oluşturuyorum. Aşağıdaki payload’ı konsola yapıştırdığımızda XSS tetikleniyor:

`window.postMessage({“type”:”gA5zf9WfzjO6O8B”, “event”:”iframe-resize”,”style”:”\n grolar;\n </style><img src=a onerror=alert(document.domain)><style> “},”*”)`
# Exploit

Buraya kadar basit bir postMessage XSS örneği. Ancak bunu sömürmeyi denediğimde birkaç zorlukla karşılaştım. \`type\` dinamik olarak oluşturuluyordu ve birkaç farklı zafiyet ile zincirlemeyi denedim, fakat işe yaramadı. Sonra diğer mesajlardan \`type\` değerini çalabileceğimi fark ettim. Eski kodu olmadığı için örnek koyamıyorum, ancak en son exploit kodu bu şekilde oldu:

# Önleme

Bu zafiyeti önlemek için \`type\`’da taşınan ID’yi sadece chat iframe ile paylaşarak çözmüşler. postMessage sadece chat iframe’i ile paylaşıldığı için biz erişemiyoruz. XSS’i tetiklemenin tek yolu \`type\` ID’yi kopyalayıp yapıştırmak. Sömürmenin başka bir yolunu bulabilirseniz iş birliği yapabiliriz.

Bu kısımdan kesin emin değilim önceki kod elimde olmadığı için sadece tahminde bulunuyorum.

# Kaynaklar ve İlgili Yazılar

Aşağıda bu tür zafiyetler hakkında daha fazla bilgi edinebileceğiniz kaynaklar ve yazılar bulabilirsiniz:

- (1) [https://book.hacktricks.xyz/pentesting-web/xss-cross-site-scripting/dom-xss](https://book.hacktricks.xyz/pentesting-web/xss-cross-site-scripting/dom-xss#:~:text=Database-,Common%20Sinks%3A,-Open%20Redirect)
- [https://book.hacktricks.xyz/pentesting-web/postmessage-vulnerabilities](https://book.hacktricks.xyz/pentesting-web/postmessage-vulnerabilities)
- [https://labs.detectify.com/2016/12/08/the-pitfalls-of-postmessage/](https://labs.detectify.com/2016/12/08/the-pitfalls-of-postmessage/)
- [https://kindergartner.computerhacker.ring0.lol/](https://kindergartner.computerhacker.ring0.lol/)

— -

Bulduğum bu açık üzerine yazdığım blog postu bu şekilde. İlk denemem olduğu için her türlü geri bildirimi memnuniyetle karşılarım.
