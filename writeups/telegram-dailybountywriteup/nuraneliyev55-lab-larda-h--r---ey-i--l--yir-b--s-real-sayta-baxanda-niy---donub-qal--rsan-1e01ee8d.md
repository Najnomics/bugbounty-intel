# Lab-larda hər şey işləyir, bəs real sayta baxanda niyə donub qalırsan?

- **Source URL:** https://medium.com/@nuraneliyev55/lab-larda-h%C9%99r-%C5%9Fey-i%C5%9Fl%C9%99yir-b%C9%99s-real-sayta-baxanda-niy%C9%99-donub-qal%C4%B1rsan-bc795e7fd00f?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@nuraneliyev55
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15030 (id 15030)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Kibertəhlükəsizlik öyrənməyə başlayanda adamın ilk vaxtlar çox aydın bir yolu olur: TryHackMe otaqları, əsas Linux əmrləri, nmap, gobuster, Burp Suite-də sorğu tutmaq. Hər yeni lab-ı bitirdikcə özünü daha inamlı hiss edirsən. Çünki sistem səndən nə istədiyini bilir, sən də nə axtardığını bilirsən.

Sonra bir gün deyirsən ki, artıq real bir bug bounty proqramına və ya canlı veb tətbiqə baxım. Saytı açırsan, Burp-u qoşursan və… səssizlik. Nə aydın bir “hint” var, nə də qarşına çıxan ilk portdan içəri girmək olur. Sadəcə böyük bir tətbiq, onlarla endpoint, WAF blokları və “mən indi nə etməliyəm?” sualı qalır.

Məncə, security öyrənən tələbələrin çoxunun keçdiyi ən səssiz, amma ən real mərhələ elə budur.

### Lab-ların verdiyi gizli rahatlıq

Lab mühitində bir qayda var: orada mütləq bir boşluq var və o boşluq sənin tapmağın üçün qoyulub. Sən dirbuster və ya gobuster işlədəndə bilirsən ki, bir azdan gizli bir /admin və ya /backup çıxacaq. Çıxmasa da bilirsən ki, problem sənin wordlist-indədir.

Real sistemdə isə elə deyil. Bəzən günlərlə bir funksiyanı test edirsən və orada doğrudan da heç nə olmur. Ya da boşluq var, amma sənin öyrəndiyin standart payload-la deyil, sistemin biznes məntiqindəki kiçik bir məntiq xətasında gizlənib. Lab-larda “texnikanı tətbiq etməyi” öyrənirik, realda isə əvvəlcə tətbiqin özünü başa düşməyə məcbur qalırıq.

### Tool əzbərləməkdən anlayışa keçid

Başlanğıcda mənim də etdiyim əsas səhvlərdən biri alətlərə çox güvənmək idi. Elə bilirdim ki, nə qədər çox skaner işlətsəm, nə qədər çox avtomatlaşdırılmış komanda bilsəm, bir o qədər tez nəticə alacağam.

Amma bir müddət sonra görürsən ki, nmap və ya hər hansı skaner sənə sadəcə səthi göstərir. Əsl iş səhifədəki adi bir düyməyə basanda arxa planda hansı sorğunun getdiyinə, serverin nə qaytardığına, cookie-nin və ya tokenin necə dəyişdiyinə baxanda başlayır. Yəni aləti işlətməkdən daha çox, qarşındakı sistemin "necə nəfəs aldığını" anlamaq lazım gəlir.

Bir məhsulun və ya saytın arxitekturasını az-çox təsəvvür edə biləndə — məsələn, “bu məlumat yəqin buradan gəlir, bu yoxlama frontend-də qoyulubsa bəs backend-də nə baş verir?” deyə sual verəndə — artıq təsadüfi payload atmırsan, məqsədli yoxlayırsan.

### Boş əllə qayıtmağı qəbul etmək

Security-də kənardan görünməyən tərəflərdən biri də budur: saatlarla bir hədəfin üzərində işləyib heç nə tapmamaq tamamilə normaldır. Sadəcə sosial mediada hamı tapdığı boşluğu, aldığı mükafatı və ya sertifikatı paylaşdığı üçün elə təəssürat yaranır ki, guya hamı hər gün nəsə tapır.

Halbuki o tapılan bir boşluğun arxasında onlarla uğursuz test, oxunan sənədlər və “niyə işləmədi?” deyə sərf olunan axşamlar olur. Məncə, lab-lardan real mühitə keçəndə adamı saxlayan əsas şey bilik çatışmazlığı yox, ilk uğursuzluqlarda “deməli, hələ hazır deyiləm” fikrinə düşməkdir.

*Əslində isə donub qalmaq pis əlamət deyil — sadəcə artıq hazır ssenarilərdən çıxıb real mühitə keçdiyinin göstəricisidir.*
