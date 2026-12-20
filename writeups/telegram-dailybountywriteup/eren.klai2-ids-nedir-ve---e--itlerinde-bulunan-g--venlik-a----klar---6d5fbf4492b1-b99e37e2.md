# IDS Nedir ve Çeşitlerinde Bulunan Güvenlik Açıkları ?

- **Source URL:** https://medium.com/@eren.klai2/ids-nedir-ve-%C3%A7e%C5%9Fitlerinde-bulunan-g%C3%BCvenlik-a%C3%A7%C4%B1klar%C4%B1-6d5fbf4492b1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905104813/https://medium.com/@eren.klai2/ids-nedir-ve-%C3%A7e%C5%9Fitlerinde-bulunan-g%C3%BCvenlik-a%C3%A7%C4%B1klar%C4%B1-6d5fbf4492b1
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10426 (id 10426)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# IDS Nedir ve Çeşitlerinde Bulunabilecek Güvenlik Açıkları ?

IDS (Intrusion Detection System) yani Türkçe adı ile izinsiz giriş tespit sistemi/sistemleri , olası güvenlik ihlalleri ve yetkisiz erişim girişimlerini tespit etmek ve bunlara yanıt vermek için ağ trafiğini veya sistem etkinliklerini izlemek üzere tasarlanmış bir güvenlik araçlarıdır . Ancak ,IDS tek başına bir saldırıyı engellemez , sadece tespit eder ve ardından genellikle bir uyarı ya da rapor üretir . Bu özellik , Onu daha sonra göreceğimiz konu olan IPS’den ayırır .

## IDS Kısaca Nedir ?

IDS , ağ trafiğini veya sistem aktivitelerini gerçek zamanlı olarak izler ve analiz eder . Bugün IDS’i çeşitleri ile göreceğiz ve çalışma sistemlerini öğreneceğiz . Sadece IDS diyerek geçemeyiz çünkü kullandığımız sistemin görevine , tarzına , nerede çalıştığına bağlı olarak farklı IDS çeşitleri kullanabiliriz . Bunlarında en yaygınları NIDS , HIDS , Hybrit IDS olsa da bir 2 farklı IDS grubu daha göreceğiz .

## NIDS (Network-based IDS — Ağ tabanlı saldırı tespit sistemi) :

**Nasıl çalışır :** NIDS , bir ağın tamamını veya belirli segmentlerini izler . Ağ üzerinde gerçekleşen tüm trafiği , kötü niyetli davranışları veya anormal aktiviteleri tespit etmek amacıyla inceler .

**Ne yapar :** Temelde olması gerekenden farklı bir etkinlik algıladığı zaman , güvenlik yöneticisine bir uyarı gönderir . Genellikle bir ağın belirli bir bölgesine yerleştirlir ve çoklu cihazların trafiğini izler.

**Oluşabilecek Zafiyerler :**

**1 )Yüksek Trafik Yoğunluğu :** NIDS , çok büyük miktarda ağ trafiğini gerçek zamanlı olarak analiz etmek zorunda olduğu için yoğun trafik altında performans sorunları yaşayaiblir . Bu durumda saldırı kaçırma riski vardır .

**2 )Şifreli Trafik :** NIDS , şifrelenmiş trafiği (HTTPS ,TLS) çözemez , bu nedenle şifrelenmiş saldırılarıdoğrudan tespit edemez .

**3 )False / Negative (Yanlış / Negatif):** Yeni veya bilinmeyen saldırı teknikleri NIDS tarafından tespit edilemeyebilir çünkü sistem, önceden tanımlanmış imzalara veya anormallik kalıplarına dayanır.

**Örnek Bir Zafiyet Senaryosu:**

Bir saldırgan, NIDS’in devrede olduğu bir ağ ortamında , trafiğini şifreleyerek (örneğin, HTTPS üzerinden SQL enjeksiyonu veya RCE saldırısı) saldırı düzenler. NIDS, şifreli trafiği analiz edemediği için bu saldırıyı algılayamaz ve böylelikle ağ ortamında çeşitli sömürü senaryoları oluşabilir .

## 2.HIDS (Host-based IDS — Host Tabanlı Saldırı Tespit Sistemi):

**Nasıl çalışır :** HIDS , belirli bir cihaz (örneğin, bir sunucu veya kullanıcı bilgisayarını) üzerindeki etkinlikleri izler . Bu sistem , dosya bütünlüğünü ,sistem logları , yapılandırma değişiklikleri gibi cihaz içi etkinlikleri izler .

**Ne yapar :** HIDS , belirli bir cihaz üzerinde yerel olarak çalışan işlemleri ve dosya değişikliklerini takip ederek saldırıları tespit eder. Sunucu , veritbanı veya kullanıcı bilgisauarı üzerinde çalışır .

**Oluşabilecek Zafiyetler :**

**1 ) Yetki Seviyesi Saldırıları (Privilege Evasion) :** HIDS genellikle sistem düzeyinde çalışan servisler ve dosya aktivitelerini izler. Ancak saldırgan, sistemde ayrıcalıklı (root/admin) yetki elde ederse bu sefer işler biraz tehlikeli olabilir . Örnek olarak HIDS servislerini devre dışı bırakabilir , log kayıtlarını silebilir veya değiştirir . Yada daha teknik olarak HIDS’in saldırganı görmezden gelecek bir rootkit kullanabilir .

**2 ) Güncellenmeyen İmza ve Davranış Veritabanı :** HIDS, genellikle belirli davranış kalıpları veya imza tabanlı algılama yöntemleri kullanır. Bu durumda saldırgan güncellenmemiş servislerin olduğu bir HIDS ortamında eski bulunan açıklardan yararlanabilir . Veya zero day saldırılarında HIDS bunu tespit edemez. Yani HIDS bu saldırıları tespit edemez. Özellikle polymorphic malware gibi değişken yapılı zararlılar bu durumdan faydalanabilir.

**3 ) Log Manipülasyonu ve Anti-Forensic Teknikler:** HIDS genel olarak kendi HOST’u içerisinden sorumlu olan bir yapıdır ve kendi güvenliğini teorik olarak kendi sağlamak zorundadır . O nedenle bir saldırgan bu sisteme erişirse ve bu sistem içerisinde RCE veya Webshell gibi güvenlik zafiyetlerinden yararlanıp yetki yükseltirse HIDS’i devre dışı bırakabilir ;

sudo systemctl stop auditd

sudo kill -9 $(pidof ossec)

Yada Log temizleyebilir yada manipülasyon yapabilir ;

\> /var/log/auth.log →auth.log içeriğini tamamen siler

sed -i ‘/attack\_ip/d’ /var/log/syslog → IP adresiyle ilgili satırları siler

Haa şunu da unutmamak gerekiyor ki saldırgan sahte loglar da üretebilir :) .

**4 ) Performans ve Kaynak Kullanımı :**HIDS’in bir özelliği de sürekli olarak sistemi izler örnek olarak süreç oluşumları , log dosyaları , konfigürasyon değişiklikleri , kernel seviyesinde yapılan sistem çağırıları (open , write ,execve ) bu da dolayısıyla fazlaca yük kullanır ve bu durum da aslında bir bakıma bir güvenlik açığı ortaya çıkarır . Bu biraz anlaşılması zor bir konu olduğu için adım adım bir saldırganın gözünden bu durum nasıl kullanılır bir inceleyelim ;

1. Saldırgan sistemde bir RCE açığı bulur.
2. Trafiğin yoğun olduğu bir saati bekler .
3. `POST /upload.php` (bu konuya BurpSuite konusunda geleceğiz ) aracılığıyla basit bir reverse shell yükler.
4. O esnada sistem, loglar ile meşguldür.
5. `shell.php` içeriden bağlantı alır (bir nevi SSRF)→ Netcat bağlantı kurulur.
6. Reverse shell üzerinden `cron` dosyasına geri kapı eklenir.
7. HIDS yoğun trafik nedeniyle bu işlemleri o an loglayamaz veya kaçırır.
8. Saldırgan, günlük belirlediği saate çalışan bir görevle yeniden sisteme girer. Ve tekrar içeriden dışarıya kimse log tutmadan bilgi çıkarır . Ama bu basit örneğimiz büyük kuruluşlarda işe yaramayabilir çünkü çoğunda SIEM entegrasyonu veya Real-Time Log Shipping gibi ek varlıklar vardır .

## 3 ) Hibrit IDS :

Hibrit IDS, hem NIDS hem de HIDS sistemlerinin kombinasyonudur. Ağ tabanlı (Port Scan , Brute Force )ve host tabanlı (Dosya Değişikliği , Kullanıcı Aktiviteleri ) izleme yöntemlerini birleştirerek daha geniş bir kapsama alanı sağlar. Hem ağ hem de cihaz üzerindeki tehditlere karşı tespit yeteneklerini artırmayı amaçlar.Hibrit IDS, ağ trafiğini izlerken aynı zamanda cihazların loglarını ve sistem aktivitelerini izler.Aşağıdaki yer alan açıklamalarımda HIDS yazdığım yerlerde Hibrit IDS olarak algılarsanız sevinirim .

**Oluşabilecek Zafiyerler :**

**1 )Bütünlük ve Senkronizasyon Sorunları :** Hibrit yapılar çok sayıda bileşen içerir (Snort , Ossec ) bu bileşimler sonucunda eğer yapılandıran kişi yanlış yapılandırırsa bu durumda loglamalar çakışabilir , aynı saldırıya birden farklı sonuç üretebilir , güncellenme zamanı farkılysa bir servis güncellenmesi atlanmış olabilir de olabilir .. Mesela bir örnek senaryo oluşturalım :

Hedef sistem hem Snort hem de Wazuh kullanıyor diyelim . Snort merkezi Siem’e UTC zaman damgası ile log gönderirken Wazuh yerel saat ile gönderdiğini varsayalım . Saldırganımız ise gece yarısı 00.05'te bir SSH Brute Force saldırısı başlatır ve Snort bunu 21.05 olarak görür fakat Wazuh 00.05 olarak görür ve bu şekilde SIEM’e raporlar, bu durumda SIEM ise iki olayı birbirine bağdaştıramaz ve der ki ,bu iki olay birbirinden bağımsız bu durumda bir sakınca yok . Ancak saldırganımız o sırada belki de 50 tane BruteForce saldırısı gerçekleştirmiştir ve doğru şifreyi bulmuştur .

**2 ) Komplekslik Kaynaklı Yönetim Hataları :** Hibrit IDS sistemi yüksek yapılandırma ve bakım gerektirir . Hangi olay hangi servisten gelmiş , alarmı kim üretmiş , loglar nereye gidiyor ve kim işliyor gibi tonla soruyla başı beladadır . Bu durumu sistemi yapılandıran kişi bilmez ise o zaman yanlış alarm oluşumu, bazı durumlardan iki IDS servisinin birbilerine ulaşamamasına yada kritik durumların sistemi izleyen kişinin görememesine sebep olabilir . Bu durum çok bariz şekilde güvenlik tehtidi oluşturmadığını düşünsek de gelin beraber bir inceleyim :

Bu sefer sistemi kuran arkadaşımız Windows sunucularında Wazuh servisini kullanmış fakat Linux Web Sunucusunu yanlışlıkla atlamış diyelim . Bu durumda saldırgan herhangi bir şekilde RCE açığı keşfetti ve sistemin içerisinde yer edinir ve web shell yükledikten sonra `chmod +s /usr/bin/nc` komutuyla `nc` binary’sine SUID bit’i ekler. HIDS dosya bütünlüğü kontrolü Linux’un web servisinde atlandığından dolayı bu değişikliğin kaydı tutulmaz . Ardından saldırgan reverse shell açar ve saldırgan root olmadan dahi sistemde kalıcı yer edinebilir fakat HIDS bunu göremez ve yetkili kişinin ekranına bu garip olay hiç gelmez .

**3) Kaynak Dağılımı ve Performans Uyuşmazlığı :** Hibrit sistemde NIDS trafiği analiz eder , HIDS ise host içi aktiviteleri izler . Eğer bu kaynaklar doğru dağıtılmaz ise ağ tarafı paketleri göremeyebilir yada host tarafı sisteme yabancı bir kişi tarafından yazılan enteresan komutları göremez veya gecikmeli kaydeder . Daha net anlamak için ufak bir örnek vereceğim ama bu sefer söz uzatmayacağım :) .

Örnek olarak bir sitemiz var sitede ise çılgın bir kampanya , belki saniyede 500 istek alıyoruz o derecede bir yoğunluk . HIDS ise aynı anda her Execve çağrısını loglamaya çalışıyor . Saldırgan ise web shell ile saniyede bir defa çalışan minimal bir reverse shell tatikleyip kapanan bir cron job (sürekli tetiklenip kapanan bir saldırı türü ) . HIDS ise yüksek yoğunluktan dolayı bu cron job Execve çağrılarını atlıyor (droppable event) . Ve böylelikle saldırgan günlerce farketmeden içeride bizim haritamızı çoktan çıkarmış oluyor . Şunu da söylemeyelim söylediğim senaryo tamamen HIDS’in kendi içerisindeki yoğunluk algısından dolayı oluşan bir durum sistemi kuran kişinin yanlış yapılandırması sonucu ortaya çıkan bir hata değildir . Ancak eğer bu sistemi kuran kişi izleme kapsamını daraltsaydı , Buffer ve Backlog ayarlarını arttırsaydı , ayrık bir dizin oluştursaydı ve logları eş zamanlı olarak Siem’e yada log sunucusuna gönderseydi böyle bir durumun olma olasılığını neredeyse imkansız hale getirecekti .

**4 ) İmza ve Anomali Uyumsuzluğu** : Şimdi ise geldik benim araştırmalarıma göre bu konudaki son zafiyet örneğine . HIDS genel olarak karma bir model kullanır yani NIDS genelde imza tabanlı çalışırken HIDS ise davranış ve anamoli olarak çalışır . Eee peki burada nasıl bir zafiyet oluşacak dersek eğer gelin bir örnekle de bunu açıklayalım :) :

Sistemimiz NIDS tarafında imza tabanlı , HIDS ise anamoli eşiği yüksek craft edilmiş olarak varsayalım . Saldırgan bunu bilmiyor ama varsayıyor . Bu yüzden saldırgan içeriden bir DNS tüneli açmaya çalışıyor (iodine) .DNS sorguları her zamanki gibi port 53 üzerinden geçiyor ama Snort hiçbir imzayı tetiklemiyor . İçeride bulunan HIDS anamoli olarak ayarlanmış fakat bir kural olarak da DNS sorgularının aylık 1000'i geçmemesi koşulu getirilmiş . Saldırgan küçük parçalara bölünmüş dosya verilerini DNS üzerinden paketleyip hop diye dışarı atarken ne NIDS bunu görüyor ne de HIDS . Bu durumu dışarıdan da yapabilirsiniz eğer DNS sorguları doğru şekilde okunmuyorsa içeriden çıkarabiliyorsanız dışarıdan da içeriye sokabilirsiniz ( tabii firewall izin verirse) .

## 4 ) Protocol-based Intrusion Detection System (PIDS)

PIDS , ağ üzerinde belirli protokolün doğru ve güvenli şekilde çalışıp çalışmadığını kontrol eder. Bu sistem , belirli bir protokole uygunluk gösteren ağ trafiğini izler ve ağ trafiğinde oluşan anormal durumları tespit eder daha doğrusu tespit etmeye odaklanır . Genellikle OSI modelinin uygulama katmanı ve taşıma katmanı (HTTP, HTTPS,UPD,TCP/IP,ICMP gibi) protokollerine odaklanır. PIDS, bu katmanlarda gerçekleşen trafiği denetler ve protokol ihlalleri, hatalar veya bilinen saldırı çeşitleri konusunda alarm vermeye odaklanır .

**Oluşabilecek Zafiyerler :**

**1 ) Protokol Sürüm Uyumsuzluğu :** PIDS belirli protokolün (FTP , DNS , HTTP/1.1) sabit sürümüne göre analiz yapar bu durum saldırgan için kolay bir saldırı oluşturabilir . Senaryoda sadece PIDS etkin olduğunu düşünelim ve saldırgaın da HTTP/2 ile gömülü bir kod gönderir ve böylelikle PIDS bunu göremez ve başarılı bir saldırı girişimi olmuş olabilir .

**2 ) Şifreli Uygulama Katmanı Trafiği (Application-layer Encryption) :** PIDS , protokollerin açık haliyle yani şifrelenmiş haliyele analiz etmesi için tasarlanmıştır . Bu durumda saldırgan HTTPS üzerinden örnek vermek gerekirse WAF bypass payloudu’u gönderirse ve TLS trafiği sunucuya ulaşmadan önce çözülmez ise ağ seviyesinde şifrelenmiş olur ve PIDS bu şifreli metni okuyamaz ve PIDS’i atlamış olur .

**3 ) Yetersiz Derinlikte İçerik Analizi (Deep Inspection Limitations) :** PIDS genellikle header odaklı analiz yapar , bu durumda ise içeride kalan zararlı komutlar atlanmış olur . Örnek olarak saldırgan SOAP, protokolünde çalışan bir uygulama XML içinde Base64 ile encode edilmiş bir RCE payloadı gönderir

PIDS sadece SOAP action header’ını kontrol ettiği için bu içerik fark edilmez. Oysa sunucu bunu decode edip çalıştırır.

**4 ) Yeni veya Bilinmeyen Protokol Uzantıları** : Protokoller zamanla genişler ve yeni yöntemler/komutlar alır. Ancak PIDS güncellenmezse bu yeni komutları tanımaz ve işlevsel riskleri kaçırır.

**5 ) Yanlış Pozitif ve Negatifler (False Positives / False Negatives)** : PIDS imzaya dayalı çalıştığında, aşırı hassas yapılandırma sonucu zararsız işlemleri tehdit sanabilir (false positive) veya saldırıyı tamamen atlayabilir (false negative).

## 5)Application Protocol-based Intrusion Detection System (APIDS)

APIDS,adından da anlaşılacağı gibi , belirli bir uygulamanın veya hizmetin kullandığı uygulama tabanlı protokolleri izleyerek güvenlik tehditlerini tespit etmeye odaklanan izinsiz giriş tespit sistemidir . BU sistem , özellikle uygualama katmanında çalışan protokollere (HTTP;HTTPS,FTP,SMTP) iletişim kuran sistemlerin trafiğini inceler ve bu trafiğin protokol standartlarına uygun olup olmadığını analiz eder .Diğer ağ tabanlı IDS sistemlerinden farklı olarak APIDS, daha derinlemesine ve uygulamaya özgü bir protokol denetimi sağlar.

PIDS(Protocol Based Intrusion Detection System) ile arasındaki farkları merak ediyorsanız ufak bir değinmek istiyorum . Örnek olarak her iki sistem de HTTP trafiğini izler fakat ikisi de birbirinden farklı zafiyet veya tespitlere odaklanırlar. **Örnek olarak PIDS , HTTP trafiğini izlerken baktığı şey TCP/IP katmanındaki paket yapılarına ve başlıklarna odaklanır .** Örneğin HTTP isteği ile TCP pakterlinni düzgün bir şekilde gidip gitmediğine , paketlerin boyutuna , bayrak yapılarını ve paketlerin ağ üzerinden nasıl geçtiğini izler .APIDS ise , HTTP tarfiğini izlerken HTTP isteklerinin içeriğine , başlıklarına , URL parametrelerine ve kullanıcının gönderdiği veri yapısına odaklanır . Burada APIDS’de SQL İnjection , XSS gibi kötü niyetli işlemlerin tespiti sağlanırken , PIDS(Protocol Based Intrusion Detection System)’de ise SYN Flood , ICMP Flood gibi kötü niyetli saldırıların tespitine odaklanılır .

**Oluşabilecek Zafiyerler :**

**1)Sınırlı Protokol Kapsamı** : Bir e-posta sunucusu üzerinde SMTP protokolüne odaklanmış bir APIDS sistemi, aynı sunucu üzerinden geçen DNS veya FTP tabanlı saldırıları tespit edemez. Bu durum, saldırganların protokol dışı vektörleri kullanarak sistemi ele geçirme olasılığını artırır.

**2 ) Uygulama Katmanı Saldırılarına Özgü Tehditler :** APIDS, sadece uygulama katmanındaki trafiği izler; ancak saldırganlar, daha düşük seviyelerde (örneğin, ağ katmanında) saldırılar gerçekleştirebilir. Ağ katmanındaki saldırılar APIDS’in radarına girmeyebilir ve bu, saldırganların farklı yöntemler kullanarak güvenliği aşmasını mümkün kılabilir.

**3 )Zero-day Saldırıları :**APIDS, belirli uygulama protokollerinin standartlarına dayandığı için bilinen tehditleri iyi bir şekilde tespit edebilir; ancak sıfır gün (zero-day) saldırıları gibiyeni ve bilinmeyen tehditleri tespit etmekte zorlanabilir.

**4 )Şifrelenmiş Trafik (Encrypted Traffic):** APIDS, şifrelenmiş trafiği analiz etmede zorlanabilir. Özellikle HTTPS gibi şifreli protokoller kullanıldığında, APIDS yalnızca genel meta verileri inceleyebilir ve trafiğin içeriğini analiz edemez. Bu da, saldırganların şifrelenmiş bağlantılar üzerinden zararlı faaliyetlerde bulunmasına olanak tanır.
