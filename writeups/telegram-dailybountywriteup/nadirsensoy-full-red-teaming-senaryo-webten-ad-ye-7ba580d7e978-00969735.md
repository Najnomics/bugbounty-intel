# Full Red Teaming Senaryo “Web’den AD’ye”

- **Source URL:** https://medium.com/@NadirSensoy/full-red-teaming-senaryo-webten-ad-ye-7ba580d7e978?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251003000644/https://medium.com/@NadirSensoy/full-red-teaming-senaryo-webten-ad-ye-7ba580d7e978
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11137 (id 11137)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Full Red Teaming Senaryo “Web’den AD’ye”

Herkese selamlar. Bu yazımda, Microsoft Azure üzerinde kurduğum ve bir web sunucusundan başlayarak Active Directory içerisinde Domain Admin haklarına eriştiğim, kendi oluşturduğum laboratuvar ortamının çözüm yollarını ve öğrendiklerimi kendi üslubumla anlatıyor olacağım. (Ip üzerinde deneme yapmayın sunucuyu kapattım :) İyi okumalar ..

Her şey, elime geçen tek bir IP adresiyle başladı:

20.199.67.22. İlk iş olarak standart bir nmap taraması yaptım ama hedef kapalı gibi görünüyordu.

Bu, bulut ortamlarında güvenlik duvarlarının (NSG) ICMP (ping) isteklerini engellemesinden kaynaklanan yaygın bir durum.

**-Pn** parametresiyle ping kontrolünü atlayarak taramayı tekrarladığımda, hedefin aslında ayakta olduğunu ve top 1000 port arasından **445 (SMB)** ile **3389 (RDP)** portlarının açık olduğunu gördüm.

**-p-** parametresiyle yaptığım tam tarama, **59043** portunda bilinmeyen bir servisin daha çalıştığını ortaya çıkardı.

**curl** ile bu porta istek attığımda “*403 Forbidden*” hatası aldım, bu da dizin listelemenin kapalı olduğu ama portta bir web sunucusunun çalıştığı anlamına geliyordu.

**dirb** aracıyla yaptığım dizin taramasında, **-X** parametresiyle **php** uzantılarını taramama dahil ettim ve sonrasında **-w** parametresiyle uyarıları atlayarak taramaya devam ettiğimde **login.php** adında bir giriş sayfası buldum.

Index sayfamız bu şekilde ve bir c2 sunucusuna ait olduğu belli oluyor. (senaryo :)

Giriş sayfasında, username parametresine tek tırnak ( ‘ ) gönderdiğimde bir SQL hatası aldım. Bu, Error-Based SQL Injection zafiyetinin varlığına işaret ediyordu.

Error-based SQL injection, saldırganın SQL sorgularına hata üreten kod ekleyerek uygulamanın döndürdüğü veritabanı hata mesajlarından doğrudan veri veya şema bilgisi çıkarabildiği bir saldırı tekniğidir.


**sqlmap** kullanarak, **-p** username parametresiyle bu zafiyeti sömürdüm. Amacım bir kullanıcı hesabı ele geçirmekti.

**karakutu\_portal** veritabanındaki **users** tablosundan kullanıcı hesaplarının tablosunu çektim. İki kullanıcı vardı ve ikiside **admin** haklarına sahip değildi.

Ama ilk girişi elde ettim.

İçeri girdikten sonraki hedefim yetki yükseltmekti. Profil ayarları sayfasında **( account\_settings.php )**, giden *POST* isteğini *Burp Suite* ile yakaladım.

Formda görünmeyen ancak arka planda işlenen bir parametre olabileceğini düşündüm ve isteğe manuel olarak **role=admin** parametresini ekledim.

Parameter Addition zafiyeti, uygulama gelen URL/POST parametrelerini doğru şekilde doğrulamaz veya filtrelemezse saldırganın örn. `?role=admin` gibi ek parametreler göndererek yetki yükseltmesi veya hassas işlemleri tetiklemesine olanak veren güvenlik açığıdır.


Bu “*Parameter Addition*” saldırısı başarılı oldu ve yetkim “**ADMIN**” olarak güncellendi. Bu hesapla tekrar giriş yaptım ve **admin\_panel.php** sayfası ile karşılaştım.

Bir file upload özelliği var ve hemen php web shell almayı denedim. Ve basit bir php webshell dosyası hazırladım. Uzantısını da .php olarak düzenledim.

Dosya yükleme zafiyeti, uygulama yüklenen dosyaları yeterince doğrulamaz veya çalıştırma kontrolleri uygulamazsa saldırganın kötü amaçlı bir betik (webshell) yükleyip sunucu üzerinde uzaktan komut çalıştırmasına olanak tanır.


```
<html>
<body>
<form method="GET" name="<?php echo basename($_SERVER['PHP_SELF']); ?>">
<input type="TEXT" name="cmd" autofocus id="cmd" size="80">
<input type="SUBMIT" value="Execute">
</form>
<pre>
<?php
    if(isset($_GET['cmd']))
    {
        system($_GET['cmd'] . ' 2>&1');
    }
?>
</pre>
</body>
</html>
```
Dosya yüklerken .php uzantısını kabul etmediğine dair bir hata aldım. Ama aynı dosya yükleme bölümü .php5 uzantısını kabul etti. Ve php webshell dosyamı hedefe yüklemeyi başarabildim.

Webshell’ler stabil değildir. Bu yüzden, `msfvenom` ile `windows/x64/shell_reverse_tcp` payload'unu kullanarak bir `revshell.exe` dosyası oluşturdum.

Reverse shell zafiyeti, hedef sistemdeki açıklık sayesinde saldırganın hedeften kendi kontrolündeki bir makinaya ters bağlantı açtırıp uzaktan komut çalıştırmasına olanak tanıyan güvenlik açığıdır.


Sonrasında bu **revshell.exe** dosyasını karşı tarafa aynı upload özelliği ile yükledim ve çalıştırdım. Tabiki aynı anda kendi vps im üzerinde *5555* portunu dinlemeye almıştım.

**Initial Access** adımı tamamlanmış oldu ve içeriye giriş sağlayabildim. Ama çok düşük bir yetkiye sahibiz.

İçine girmiş olduğum makinenin **AD (Active Directory)** yapısına dahil olan bir web server olduğunu tespit ettim. Bundan dolayı **AD** ortamı hakkında bilgi toplamak için recon adımlarına başladım.

**Powershell** üzerinden bir takım bilgiler topladım. Ama daha kapsamlı bilgi toplamak için içeriye bir ajan olarak görev yapacak olan **SharpHound** aracını gönderdim ve çalıştırdım.

BloodHound ve SharpHound, Active Directory ortamlarında SharpHound ile kullanıcı, grup, oturumlar, ACL ve ilişkisel verileri toplayıp BloodHound’ta grafik tabanlı olarak görselleştirip analiz ederek potansiyel hak yükseltme yollarını ve güvenlik zayıflıklarını ortaya çıkarır.


SharpHound aracı ile zip formatında output aldım. Uploads klasörünün altında olduğumuzdan kolaylıkla ajanımın topladığı bilgileri local ime çekebildim. Ve bu verileri BloodHound ile analiz ettim.

Topladığım verileri BloodHound’da analiz ettiğimde, svc\_mssql ve diğer 5 hesabın Kerberoastable olduğunu gördüm. Aynı zamanda beni domain admin yapacak en kısa yolu da görmüş oldum.

Diğer zafiyetleri de aynı şekilde bir takım LDAP sorgularıyla keşfettim.

Bu andan sonra hedefim *svc\_mssql* kullanıcısı oldu. Aynı **uploads** dizinine bana lazım olacak araçları yükledim. Ve **Rubeus** aracı ile *svc\_mssql* kullanıcısına kerberoasting saldırısı gerçekleştirdim. Ve hash bilgisini ele geçirdim.

Kerberoasting, Active Directory’de SPN (Service Principal Name) atanmış hizmet hesapları için talep edilen Kerberos servis bileklerinin (TGS) ele geçirilip içlerindeki şifrelenmiş doğrulama verilerinin çevrimdışı kırılarak zayıf hizmet parolalarının elde edilmeye çalışılmasıdır.


Elimdeki kullanıcı hash’ini offline ortamda kali makinemde **hashcat** aracı ile kırmayı denedim. Ve parolasının ***Database99*** olduğunu buldum.

Artık psexec aracı veya rdp sunucusu açık olduğu için rdp üzerinden de bu web server’a yani WEB01 sunucusuna erişebilir hale geldim. Artık WEB01' in tam kontrolü bana ait.

BloodHound üzerinde analiz ettiğim diğer zafiyetler Unconstrained Delegation ve DCSync zafiyetleriydi. Bu zafiyetleri kullanarak Domain Admin olabileceğim.


Sonraki adım, `WEB01` üzerindeki Unconstrained Delegation zafiyetini sömürmekti. Bir terminalde `Rubeus monitor` ile dinlemeye başladım ve diğerinde `SpoolSample` ile `DC01`'i `WEB01`'e kimlikdoğrulamaya zorladım. Bu sayede `DC01`'in bilgisayar hesabına ait TGT biletini ele geçirdim.

Unconstrained delegation, bir hizmet hesabına kullanıcılardan alınan Kerberos TGT’lerinin yönlendirilmesine izin verildiğinde, saldırganın bu hizmeti kötüye kullanarak kullanıcıların kimlik bilgilerini ele geçirip onların adına Active Directory içinde tam yetkiyle hareket edebilmesine olanak veren zafiyettir.


Diğer powershell sekmesinde*SpoolSample**DC01**WEB01*

Bu sayede`DC01`'in bilgisayar hesabına ait TGT biletini ele geçirdim.

***Rubeus ptt*** komutuyla bu bileti kendi oturumuma enjekte ettim **(Pass-the-Ticket)**. Artık Domain Controller yetkilerine sahibim.

Pass-the-ticket zafiyeti, saldırganın çalıntı Kerberos biletlerini (TGT/TGS vb.) kullanarak hedef hesabın parolasını bilmeden onun adına kimlik doğrulaması yapıp kaynaklara erişim sağlayabilmesine olan açıklıktır.


Sonrasında klist komutunun çıktısıyla PTT saldırısının gerçekleştiğini doğruladım. Bundan sonra bu ticket ile AD ortamı üzerinde istediğim şeyi yapabilir hale geldim.

DCSync zafiyeti, Active Directory’de yeterli çoğaltma/replication yetkisine sahip bir kullanıcının kendisini sahte bir domain controller gibi gösterip gerçek DC’lerden kullanıcı parolalarının özetlerini (hash’lerini) ve diğer kimlik bilgilerini senkronizasyon yoluyla çekmesine imkan veren saldırıdır.


**Mimikatz** ‘in ***dcsync*** özelliğini kullanarak ***krbtgt*** hesabının hash’i dahil tüm domain hash’lerini çektim ve operasyonu tamamladım.

Bu laboratuvar ortamı, tek bir web zafiyetinden başlayarak tüm bir Active Directory domain’inin nasıl ele geçirilebileceğini gösteren, baştan sona son derece öğretici bir serüven oldu. (C2 sunucusunu ele geçirmeyi başardık :)

Sonuna kadar okumayı başarabildiyseniz tebrik ederim :) Umarım faydalı olmuştur. Aklınıza takılan herhangi bir kısım olduysa bana medium’dan veya [linkedin](https://www.linkedin.com/in/nadirsensoy/) profilimden ulaşabilirsiniz. Teşekkürler.
