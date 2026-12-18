# Web Uygulama Güvenliği | OWASP | Bug Bounty

- **Source URL:** https://medium.com/@utkuclskn/web-uygulama-g%C3%BCvenli%C4%9Fi-owasp-bug-bounty-4e214ba98ba?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251127064211/https://medium.com/@utkuclskn/web-uygulama-g%C3%BCvenli%C4%9Fi-owasp-bug-bounty-4e214ba98ba
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3723 (id 3723)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Web Uygulama Güvenliği | OWASP | Bug Bounty

## Web Uygulama Güvenliği

E-ticaretten sosyal medyaya, bankacılıktan sağlık hizmetlerine kadar birçok alanda web uygulamaları kullanılmaktadır. Ancak, bu uygulamaların kullanıcı verilerini güvende tutma sorumluluğu da beraberinde gelmektedir. Web uygulama güvenliği, kullanıcı verilerinin gizliliğini, bütünlüğünü ve erişilebilirliğini sağlamayı amaçlayan bir dizi yöntemi içermektedir. Web sunucu uygulamalarının karmaşık bir yapıya sahip olması ve veri tabanı uygulamalarının kod enjeksiyon saldırılarına potansiyel olarak açık olmasının yanı sıra güvenlik göz önünde bulundurularak yazılmayan kodlar kurumu çeşitli saldırılara maruz bırakabilmektedir.

### **Web Uygulama Güvenliğinin Önemi**

Web uygulama güvenliği, kullanıcı verilerinin gizliliğini, bütünlüğünü ve erişilebilirliğini koruma amacını taşır. Bir web uygulaması, kullanıcıların giriş yapmasına, bilgileri göndermesine, işlem yapmasına ve daha birçok etkileşimde bulunmasına izin verir. Ancak bu etkileşimler, potansiyel saldırıları da beraberinde getirir. Kötü niyetli saldırganlar, zayıf noktalardan faydalanarak kullanıcı verilerini çalabilir, uygulamanın işlevselliğini bozabilir veya sistemi ele geçirebilirler.

## OWASP Nedir ?

OWASP (Open Web Application Security Project), açık kaynaklı bir topluluk tarafından desteklenen bir projedir ve web uygulamalarının güvenliğini artırmaya odaklanır. OWASP, web uygulamalarının güvenlik açıklarını belirlemek, bu açıkları gidermek ve güvenli uygulama geliştirme pratiği yaymak amacıyla çeşitli rehberler, araçlar ve kaynaklar sağlar.

### OWASP Top 10

OWASP Top 10 her 3 ya da 4 senede bir OWASP tarafından yayınlanan o yıllara ait en riskli güvenlik zafiyetlerini listeledikleri Top 10 listesidir. En son liste, OWASP Top 10–2021 ismiyle 24 Eylül 2021 tarihinde yayınlanmıştır.

OWASP Top 10–2021 listesine göre, en yaygın web uygulama güvenlik açıkları şöyledir:

*1. Broken Access Control (Bozuk Kimlik Doğrulama)*

*2. Cryptographic Failures (Şifreleme Hataları)*

*3. Injections (Enjeksiyon)*

*4. Insecure Design (Güvensiz Tasarım)*

*5. Security Misconfiguration (Yanlış Güvenlik Yapılandırması)*

*6. Vulnerable and Outdated Components (Bilinen Zafiyetlere Sahip Bileşenlerin Kullanımı)*

*7. Identification and Authentication Failures (Kimlik Doğrulama ve Kimlik Belirleme Hataları)*

*8. Software and Data Integrity Failures (Yazılım ve Veri Bütünlüğü Hataları)*

*9. Securty Logging and Monitoring Failures (Yetersiz Günlükleme ve İzleme)*

*10. Server-Side Request Forgery(SSRF)*


OWASP Top 10 hakkında detaylı bilgi için [https://owasp.org/Top10/](https://owasp.org/Top10/) adresini ziyaret edebilirsiniz.

## Bug Bounty Nedir ?

Bug Bounty, bir şirketin veya organizasyonun web siteleri, uygulamaları, yazılımları ve dijital sistemleri üzerindeki güvenlik açıklarını tespit eden ve raporlayan bağımsız güvenlik araştırmacılarına (bounty hunter veya hacker) ödül ya da çeşitli hediyeler verdiği bir programdır. Bu programlar, güvenlik açıklarını tespit eden kişilere finansal ödüller sunarak, organizasyonun uygulamalarını daha güvenli hale getirmesine yardımcı olmayı amaçlar.

Bir Bug Bounty programında süreç yaklaşık şu şekilde işler:

*1. Ödül ve Kapsam Belirleme: Şirket veya organizasyon, hangi sistemlerin veya uygulamaların hangi kapsam dahilinde incelenebileceğini ve bulunan hatalar için ne tür ödüllerin verileceğini belirler.*

*2. Hata Tespiti: Güvenlik araştırmacılar, hedef sistemlerde potansiyel güvenlik açıklarını ararlar.*

*3. Hata Raporlama: Bulunan güvenlik açıkları şirkete veya organizasyona raporlanır.*

*4. Değerlendirme ve Doğrulama: Şirket veya organizasyon, raporlanan güvenlik açıklarını değerlendirir ve gerçekliğini doğrulamak için hataları tekrar üretmeye çalışır.*

*5. Ödül: Ödül miktarı genellikle hata türüne, etkisine ve organizasyonun politikalarına bağlı olarak değişebilir.*

Bug Bounty programları yayınlayan bazı siteler:

### Sonuç

Web uygulama güvenliği, siber tehditlerin ve saldırıların giderek arttığı bir çağda, kullanıcı güvenini ve veri güvenliğini sağlamak için hayati bir rol oynar. Geliştiricilerin, güvenlik uzmanlarının ve kullanıcıların güvenlik konusunda sürekli bir farkındalığa sahip olmaları, tehditlere karşı etkili bir savunma oluşturmanın temelidir. Sürekli güncellenen ve gelişen tehditlere karşı adımlar atarak, web uygulamalarının güvenliğini sağlamak mümkündür.
