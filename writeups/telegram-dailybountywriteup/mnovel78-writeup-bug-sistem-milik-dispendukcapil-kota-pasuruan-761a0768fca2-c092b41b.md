# Writeup Bug Sistem Informasi Milik Dispendukcapil Kota Pasuruan

- **Source URL:** https://medium.com/@mnovel78/writeup-bug-sistem-milik-dispendukcapil-kota-pasuruan-761a0768fca2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221116185048/https://medium.com/@mnovel78/writeup-bug-sistem-milik-dispendukcapil-kota-pasuruan-761a0768fca2
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/833 (id 833)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Writeup Bug Sistem Informasi Milik Dispendukcapil Kota Pasuruan

Alhamdulillah hari ini laporan saya terkait bug pada web application milik Dispendukcapil Kota Pasuruan telah selesai diperbaiki.

Saya, dan pihak dev dispendukcapil telah berkoordinasi terkait kerentanan yang menyebabkan kebocoran data pribadi seperti nik, kk, no tlp.

Bug kali ini yang saya temukan adalah sebuah folder .git yang memungkinkan attacker dapat mengunduh source code dari repositori.

Tools yang digunakan untuk mengunduh source code dari repositori adalah [git-dumper](https://github.com/arthaud/git-dumper).

command :

git-dumper [https://target.com/.git](https://target.com/.git) foldersave


Berikut ini hasil dari tools tersebut

Bisa dilihat dari struktur folder diatas bahwa framework yang digunakan adalah CodeIgniter, langsung saja saya buka config database yang berada pada folder ***application/config/database.php*** untuk mendapatkan kredensial database yang digunakan.

Selanjutnya saya mencoba port scanning menggunakan tools nmap, dan hasilnya port 3306 (MYSQL) Open yang berarti port tersebut dapat diakses.

Saya mencoba mengakses database tersebut menggunakan navicat dan hasilnya adalah connected, database dapat terhubung dan saya dapat melihat, merubah, menambah dan menghapus data pribadi warga Kota Pasuruan.

Saya juga dapat mengakses akun administrator yang mana berfungsi sebagai operator dispendukcapil, seperti memverifikasi berkas pembuatan ktp, akta kematian, dll.

Untuk mengatasi bug ini saya mencoba memberi 2 saran untuk developer dispendukcapil yakni dengan menghapus atau merubah permission dari folder .git tersebut.

Saya menyarankan dengan membuat .htaccess yang berisi ***deny from all*** didalam folder .git.

Fungsi menambahkan htaccess pada folder .git tersebut agar folder tersebut tidak dapat diakses.

Mungkin cukup sekian writeup kali ini. Semoga dengan adanya writeup ini dapat sedikit membantu mengatasi kebocoran data yang ada di Indonesia.
