# Open Redirect Nedir?

- **Source URL:** https://medium.com/@silverxcyber/open-redirect-n%C9%99dir-519cc1897d0a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905075753/https://medium.com/@silverxcyber/open-redirect-n%C9%99dir-519cc1897d0a
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9907 (id 9907)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Open Redirect Nedir?

Open redirect zəifliyi OWASP Top 10 siyahısında da yer alan geniş yayılmış bir zəiflikdir.Bu zəiflik URL-dəki parametr vasitəsilə istifadəçini başqa bir sayta yönləndirən boşluqdur.Əgər bir attacker istədiyi URL-ə yönləndirə bilirsə deməli həmin parametrlə idarə olunan saytda open redirect zəifliyi mövcuddur.

### Məsələn:

**https://target.com/redirect?url=http://attacker.com**

Bu link ilk baxışda ***target.com***-a gedirmiş kimi görünür amma əslində **attacker.com** açılacaq.

### Bu zəiflik necə istifadə olunur?

Bir attacker baxış bucağından bu zəifliklə aşağıdakı hücumları həyata keçirmək mümkündür:

**Phishing hücumları Cookie oğurluğu SSRF hücumlarının yaranması URL manipulyasiyası və sosial mühəndislik**

Təbii ki biz bu zəifliyi bug bounty proqramlarında tapıb report edərək gəlir əldə etmək yolunu seçəcəyik :)

## Open Redirect necə yaranır?

### Python Flask Kod misalı:

```
from flask import Flask, request, redirect
app = Flask(__name__)
@app.route('/redirect')
def unsafe_redirect():
 target = request.args.get('url')
 return redirect(target)
if __name__ == '__main__':
 app.run(debug=True)
```
Burada gördüyünüz kimi heç bir filtrasiya olmadan \`redirect()\` funksiyası ilə URL parametri nədirsə ora yönləndirmə edilir.Bu da open redirect zəifliyinə yol açır.

Bu cür zəifliyin qarşısını almaq üçün yalnız icazə verilmiş domenlərə yönləndirməyə icazə vermək və ya sadəcə daxili yönləndirmə aparmaq tövsiyə olunur.

## Open Redirect zəifliyi necə tapılır?

Bu zəiflik əsasən belə URL parametrlərdə axtarılır:

**redirect?url= ?url= ?redirectto= ?next\_url= ?r\_url=**


Pentest zamanı bu kimi parametrlər varsa open redirect zəifliyini test etmək olar.Bu parametrləri saytın URL-lərini fuzzing edərək və ya Google dorklardan istifadə edərək tapmaq mümkündür.

Tapıldıqdan sonra manual və ya avtomatik testlər aparmaq olar.Məsələn Burp Suite vasitəsilə \`Intruder\` bölməsində həmin parametr hissəsinə payload-lar göndərərək testlər aparıla bilər.

### Nuclei ilə test etmək:

Nuclei alətində istifadə edə biləcəyiniz open redirect şablonu:

[https://github.com/coffinxp/nuclei-templates/blob/main/openRedirect.yaml](https://github.com/coffinxp/nuclei-templates/blob/main/openRedirect.yaml)

### OpenredireX — xüsusi fuzzer:

OpenRedirect zəifliyi üçün hazırlanmış OpenredireX adlı fuzzer vasitəsilə testlər aparmaq olar.

GitHub səhifəsi:

[https://github.com/devanshbatham/OpenRedireX](https://github.com/devanshbatham/OpenRedireX)

### Open Redirect Payload siyahısı:

Zəiflik testlərində istifadə edilə biləcək geniş payload siyahısı:

[https://github.com/payloadbox/open-redirect-payload-list](https://github.com/payloadbox/open-redirect-payload-list)

## HackerOne Reportları:

Aşağıdakı HackerOne reportlarında bu zəiflik necə tapılıb və.s gore bilersiniz:

1. [https://hackerone.com/reports/46980](https://hackerone.com/reports/469803)3
2.[https://hackerone.com/reports/1338437](https://hackerone.com/reports/1338437)
3.[https://hackerone.com/reports/1213580](https://hackerone.com/reports/1213580)
4.[https://hackerone.com/reports/846389](https://hackerone.com/reports/846389)
2. Əlavə olaraq bu reporta da baxa bilərsiniz:

**https://xxx.com/bxxx?redirecturl=https://example.com**

Buradada cox asand formada openredirect zeyifliyi tapilib.Url example.com-a yonlendirilir.

**Not**:\`redirecturl=\` hissəsi developer tərəfindən təyin edilir və bu parametrlər hər saytda fərqli ola bilər.

📌 Report Linki: [https://hackerone.com/reports/1457736](https://hackerone.com/reports/1457736)

### Author: SilverX

**You Tube Kanalim**: [https://youtube.com/@silverxcyber](https://youtube.com/@silverxcyber)

**Telegram Kanalim**: [https://t.me/silverxvip](https://t.me/silverxvip)

**Github Profilim**: [https://github.com/silverxpymaster](https://github.com/silverxpymaster)
