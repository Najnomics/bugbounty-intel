# XML External Entity (XXE) — OWASP (Bahasa Indonesia)

- **Source URL:** https://naufalardhani.medium.com/xml-external-entity-xxe-owasp-bahasa-indonesia-79917015a30?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126141810/https://naufalardhani.medium.com/xml-external-entity-xxe-owasp-bahasa-indonesia-79917015a30
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2031 (id 2031)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# XML External Entity (XXE) — OWASP (Bahasa Indonesia)

Berawal dari mengerjakan soal CTF picoCTF 2023 bersama tim Cyber Security IPB, saya menemukan kerentanan XXE atau XML External Entity pada soal `SOAP`. Maka dari itu saya berniat untuk menulis artikel ini dalam bahasa Indonesia agar memperbanyak resource belajar cyber security di Indonesia.

## Apa itu XXE?

XXE (XML External Entity) adalah serangan keamanan pada aplikasi web yang memproses dokumen XML. Dalam serangan ini, penyerang memanfaatkan kemampuan aplikasi untuk memuat dokumen eksternal dalam dokumen XML yang diproses. Penyerang kemudian dapat memanfaatkan dokumen eksternal yang dimuat ini untuk melakukan serangan seperti membaca file sistem atau menjalankan kode jahat.

Dalam serangan XXE, penyerang biasanya memanfaatkan celah keamanan pada aplikasi web yang memungkinkan pengiriman input XML dari pengguna. Penyerang kemudian dapat memasukkan dokumen XML yang mengandung referensi ke dokumen eksternal yang diinginkan, misalnya dengan menggunakan entity reference.

## Penyebab Terjadinya XXE

Beberapa penyebab celah keamanan pada parser XML yang dapat memungkinkan terjadinya serangan XXE meliputi:

- Parser XML yang tidak melakukan sanitasi input dengan benar, sehingga memungkinkan dokumen XML yang mengandung entity berbahaya untuk diproses.
- Parser XML yang tidak memperhatikan atau mematikan fitur entity pada dokumen XML yang diterima, sehingga memungkinkan entity eksternal yang merujuk pada sumber daya eksternal untuk diproses.
- Parser XML yang menggunakan konfigurasi default yang kurang aman, seperti DTD (Document Type Definition) yang mengizinkan entity eksternal.

## Impact / Dampak

1. Pembocoran informasi sensitif: Penyerang dapat memanfaatkan serangan XXE untuk membaca file sistem yang sensitif seperti file konfigurasi atau data pengguna yang disimpan di server. Informasi ini dapat digunakan untuk melakukan serangan lanjutan.
2. Penyalahgunaan akses: Penyerang dapat menggunakan serangan XXE untuk menjalankan kode jahat pada server yang terkait dengan aplikasi web. Hal ini dapat menyebabkan akses tidak sah pada sistem atau bahkan mengambil alih kontrol dari server.
3. Penghentian layanan: Penyerang dapat memanfaatkan serangan XXE untuk mengirimkan input yang salah atau dokumen yang buruk ke aplikasi web. Hal ini dapat menyebabkan aplikasi web menjadi tidak responsif atau bahkan crash, sehingga menghentikan layanan yang terkait.
4. Kerusakan data: Serangan XXE dapat menyebabkan kerusakan pada data yang disimpan pada server. Hal ini dapat menyebabkan kehilangan data atau bahkan mengubah data yang disimpan.

## Contoh Eksploitasi

Misalkan sebuah aplikasi web menerima input XML dari pengguna dan memprosesnya. Pengguna memasukkan dokumen XML berikut:

- `<?xml version=”1.0" encoding=”UTF-8"?>` - Mendefinisikan versi dan encoding dari dokumen XML.
- `<!DOCTYPE data [` - Mendefinisikan tipe dokumen dan menyisipkan definisi entity.
- `<!ELEMENT stockCheck ANY>` - Mendefinisikan elemen stockCheck yang dapat mengandung apapun tipe data (ANY).
- `<!ENTITY file SYSTEM >` - Mendefinisikan entity file yang merujuk ke file sistem `/etc/passwd`.
- `]>` - Menutup definisi tipe dokumen.
- `<data><ID>&file;</ID></data>` -Mendefinisikan elemen data dan menyisipkan entity file ke dalam elemen ID.

Jika aplikasi web tidak melakukan sanitasi input XML, maka dokumen tersebut akan diproses oleh aplikasi dan entity `xxe` akan di-ekspansi menjadi isi dari file `/etc/passwd`. Dalam hal ini, isi dari file `/etc/passwd` akan ditampilkan pada halaman web atau dikirim kembali ke pengguna.

## Apakah dampak XXE hanya seperti itu?

Sejauh ini, XXE masih dianggap sebagai serangan yang cukup serius dan masih bisa dilakukan oleh para penyerang. XXE masih bisa dilakukan pada sistem yang menggunakan parser XML yang tidak aman atau tidak terbaru, serta pada sistem yang tidak melakukan sanitasi input XML dengan benar.

Selain itu, XXE juga dapat digabungkan dengan serangan lain seperti SSRF (Server Side Request Forgery) untuk melakukan serangan yang lebih kompleks dan memanipulasi sistem lebih jauh.

## Antisipasi / Mitigasi

1. Menyaring input XML: Melakukan filter atau sanitasi pada input XML yang diterima dari pengguna dengan membuang entity yang tidak dikenal atau yang tidak diperlukan. Hal ini akan mencegah serangan XXE pada input yang tidak sah.
2. Menggunakan parser yang aman: Menggunakan parser XML yang aman dan terbaru, yang dapat mencegah serangan XXE dan celah keamanan lainnya.
3. Mengatur permission file sistem: Mengatur permission file sistem pada server yang digunakan untuk mengakses file-file sistem yang sensitif. Hal ini akan membatasi akses pada file-file tersebut sehingga tidak dapat diakses oleh aplikasi web yang berjalan dengan privilege rendah.
4. Menggunakan mekanisme keamanan tambahan: Menggunakan mekanisme keamanan tambahan seperti firewall, IDS (Intrusion Detection System), dan WAF (Web Application Firewall) dapat membantu mencegah serangan XXE dan serangan keamanan lainnya.
5. Memperbarui dan mengaktifkan fitur keamanan pada aplikasi: Memperbarui aplikasi secara teratur dan mengaktifkan fitur keamanan seperti enkripsi dan autentikasi dapat membantu mencegah serangan XXE dan serangan keamanan lainnya.
6. Melakukan tes keamanan: Melakukan tes keamanan pada aplikasi web secara teratur dapat membantu menemukan celah keamanan dan mencegah serangan XXE serta serangan keamanan lainnya.
