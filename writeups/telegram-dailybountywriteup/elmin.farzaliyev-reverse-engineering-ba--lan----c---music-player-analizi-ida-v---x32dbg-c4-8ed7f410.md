# Reverse Engineering Başlanğıcı

- **Source URL:** https://medium.com/@elmin.farzaliyev/reverse-engineering-ba%C5%9Flan%C4%9F%C4%B1c%C4%B1-music-player-analizi-ida-v%C9%99-x32dbg-c400e4b7b95a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905075520/https://medium.com/@elmin.farzaliyev/reverse-engineering-ba%C5%9Flan%C4%9F%C4%B1c%C4%B1-music-player-analizi-ida-v%C9%99-x32dbg-c400e4b7b95a
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9999 (id 9999)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Reverse Engineering Başlanğıcı: Music Player Analizi(IDA və x32dbg)

Bu yazıda, klassik bir **Music Player** tapşırığını **IDA** və **x32dbg** istifadə edərək necə həll etdiyimi paylaşacağam.Məqsəd 1 dəqiqəlik limiti keçib Flag’ı tapmaqdı.Analiz zamanı qarşılaşdığım əsas məqamları və təhlil üsullarını da sadə və anlaşılan dillə təqdim edəcəyəm.

## Faylın İlkin Analizi

Challenge-da verilən ***Music\_player.exe*** faylı **32-bit Windows PE executable** formatındadır.

**Visual Basic 6** dan istifade edilib.

Tapşırığda verilən mesajda var.

## İşləmə prinsipi

Mənim musiqin 1 dəqiqədən çoxdu amma sadəcə 1 dəqiqəyə kimi limitləyir və belə bir mesaj verir və bu Flag deyil.1? ilə başlayan mesaj japon dilində olduğuna görə ????? yazılıb.

## Plan

Sadəcə məntiqcə fikirləşsək burada bizi 1 dəqiqə ilə limitləyir və cavab verir.Biz 1 dəqiqəlik limiti keçsək Flag verəcək.İlk öncə Pop-up tapmalıyıq burada men stringsdə 1? deyə tapa bilməyəcəm çünki japon dilindədi.

## Pop-up

Pop-up, proqramda gözlənilmədən çıxan kiçik pəncərədir, məsələn:

- `MessageBox` ilə çıxan xəbərdarlıq (warning), məlumat (info), səhv (error) və ya təsdiq (confirmation) pəncərəsi.
- Amma bizdə **Visual Basic 6** dan istifade edilib ona görədə MsgBox olacaq bizdə.

## Axtarış

İDA da baxanda belə nəticə gəldi:

Həmin yerə gılib Breakpoint qoyuruq o olduğuna əmin olaq.

**x32dbg** daxil olun analiz edirik.

Və düz nəticə oldu Breakpoint qoyduğumuz yer 1 dəqiqə olmamışdayandı çünki Pop-up gözləyir.

## **Araşdırma**

Programda bəzi ipucular var:

1 dəqiqə=60000 (milliseconds)

Orada saniyəni çoxaltdım

## SON

Bundan sonra CALL STACK koreya dilində olduğu üçün araşdırma elədim

Burda son olaraq son baş verən hadisədi burada **JMP** edirik.Çünki saniyələri qiyas edir.Patch edib yenidən yoxlayaq.

Buda Son Cavab:LIstenCare

Diqqətlə baxdığınız üçün Təşşəkür edirəm.

[https://www.linkedin.com/in/elmin-farzaliyev/](https://www.linkedin.com/in/elmin-farzaliyev/)
