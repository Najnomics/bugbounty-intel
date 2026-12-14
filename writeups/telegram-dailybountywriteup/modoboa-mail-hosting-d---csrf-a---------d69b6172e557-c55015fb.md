# Modoboa mail hosting-də CSRF açığı

- **Source URL:** https://memmedrehimzade.medium.com/modoboa-mail-hosting-d%C9%99-csrf-a%C3%A7%C4%B1%C4%9F%C4%B1-d69b6172e557?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142752/https://memmedrehimzade.medium.com/modoboa-mail-hosting-d%C9%99-csrf-a%C3%A7%C4%B1%C4%9F%C4%B1-d69b6172e557
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2398 (id 2398)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Modoboa mail hosting-də CSRF açığı

Bu dəfə CSRF açığı ilə bağlı kiçik məqalə hazırlamaq qərarına gəldim.Düşünürəm ki CSRF açığını yazıyla izah etmək çətindir amma yenə də çalışacam real nümunələr göstərim. Məsələn aşağıdakı “attack scenario” -nu misal göstərə bilərik:

Bir bankın internet saytında hesab açdınız və transfer edilməsi lazım olan bir əməliyyatı icra edirsiniz. Bu əməliyyat şifrəniz və müvafiq bir güvənlik sorğusu ilə birlikdə həyata keçirilməsi tələb olunur.

Bir neçə saat sonra bir fayl paylaşımı saytında dolaşırsınız və bir fayla daxil olursunuz. Bu saytın arxasında, bir bədniyyətlinin olduğunu bilmədən sizin adınıza bir HTTP POST tələbi göndərilir. Bu tələb, sizin kimliyinizin təsdiqləməsini və transferi həyata keçirmək üçün lazım olan bütün məlumatları da daxil edir.

Siz bunu bilmədən, fayl paylaşımı saytı tərəfindən göndərilən bu tələb sizin bank hesabınıza giriş etməyə çalışır və pul transferi həyata keçirir. Siz bunun həyata keçirildiyini anlamırsınız, çünki sizin hesabınıza giriş edərkən sizə məlumatların doğruluğunu təsdiqləyən bir güvənlik sorğusu göstərilməyib.

Modoboa mail hosting-də tapdığım CSRF açığı

Modoboa open source mail hosting sistemidir və source kodlarını lokalda çalışdırdıqda pentest daha effektli olur.Müşahidələrimdən sonra məlum oldu ki csrf token bəzi sorğularda tələb olunsa da bəzi sorğularda tələb olunmur.Məsələn admin hesabını silmək və ya editləmək üçün sorğu göndərdikdə csrf token tələb olunmur.

Sual yarana bilər ki əgər adminin cookie və session məlumatları attacker-də yoxdursa adminin hesabını necə silmək olar? Cavab — təbii ki bu boşluq RCE deyil, CSRF-dir. Belə bir hücum ssenarisi hazırlaya bilərik report zamanı:

1. attacker admin hesabına delete sorğusu göndərən html faylı hazırlayaraq öz serverinə yerləşdirir. ( [https://attacker.tld/request.html)](<https://attacker.tld/request.html)>)
2. html faylının mətni təqribi olaraq aşağıdakı kimi olur:

```
<body>
  <script>history.pushState('', '', '/')</script>
    <form action="http://vulnerabledomain/admin/domains/4/delete/">
      <input type="submit" value="sorğunu təsdiqləyin" />
    </form>
    <script>
      document.forms[0].submit();
    </script>
  </body>
```
3\. bu html faylını və ya [https://attacker.tld/request.html](<https://attacker.tld/request.html)>) linkini hədəf adminə göndərir.

4\. Hədəf admin bu html faylını açdıqda və ya həmin linkə daxil olduğu anda öz saytına sorğu gedərək hesabı silinir. Ona görə silinir ki bu dəfə sorğu adminin öz sessiyası öz cooki-ləri vasitəsilə göndərilir .

Uğurlar hər birinizə ..
