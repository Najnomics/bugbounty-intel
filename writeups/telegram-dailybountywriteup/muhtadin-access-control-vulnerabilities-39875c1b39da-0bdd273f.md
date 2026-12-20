# Access control vulnerabilities

- **Source URL:** https://medium.com/@MUHTADIN/access-control-vulnerabilities-39875c1b39da?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905081529/https://medium.com/@MUHTADIN/access-control-vulnerabilities-39875c1b39da
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10214 (id 10214)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Access control vulnerabilities**

Access control vulnerabilities adalah celah keamanan yang terjadi ketika aplikasi gagal membatasi hak akses pengguna sesuai peran atau otorisasinya, memungkinkan pengguna biasa melakukan tindakan yang seharusnya hanya bisa dilakukan oleh admin, seperti mengakses data sensitif atau memodifikasi informasi penting. Kerentanan ini sering muncul akibat kontrol sisi klien yang lemah atau validasi yang tidak tepat di sisi server, dan dapat menyebabkan dampak serius seperti pencurian data, pengambilalihan akun, hingga pelanggaran privasi.

1. **Unprotected admin functionality**

**Description:**

Aplikasi web mengandung fungsionalitas administratif yang seharusnya hanya dapat diakses oleh pengguna yang berwenang. Namun, URL untuk mengakses panel admin tersembunyi secara tidak aman dalam kode JavaScript di sisi klien. Tidak ada proteksi autentikasi atau otorisasi tambahan pada endpoint ini. Hal ini memungkinkan penyerang yang tidak terautentikasi untuk mengakses panel admin dan melakukan tindakan berbahaya, seperti menghapus akun pengguna lain.

**severity:**

**Severity:** High (CVSS v3.0 Base Score: 8.2)

Step To Reproduce:

1. melakukan reconnaissance dan mendapatkan endpoint /administrator-panel.
2. Panel admin akan terbuka tanpa autentikasi.
3. Klik tombol Delete pada akun carlos atau kirim permintaan manual
4. POST /administrator-panel/delete?username=carlos HTTP/1.1
5. sistem akan mengonfirmasi bahwa user carlos telah dihapus.

**Supporting Material/references:**

**Technical Reference:**

A01 Broken Access Control — OWASP Top 10:[2021](https://owasp.org/Top10/id/A01_2021-Broken_Access_Control/)

[CWE — CWE-285: Improper Authorization (4.17)](https://cwe.mitre.org/data/definitions/285.html)

**Recommendations:**

1. Terapkan kontrol autentikasi dan otorisasi pada setiap endpoint sensitif seperti /administrator-panel.
2. Hindari menyembunyikan endpoint penting menggunakan robots.txt, karena file ini dapat diakses publik.
3. validasi hak akses pengguna di sisi server, bukan hanya di sisi client

### **2. Unprotected admin functionality with unpredictable URL**

**Deskription:**

fungsionalitas pada admin tersedia tanpa ada nya kontrol autentikasi yang memadai. meskipun URL admin tidak terlihat di tampilan halaman utama, pada code javascript di halaman utama tanpa sengaja membocorkan endpoint admin. dalam hal ini penyerang dapat mengakses panel admin secara langsung dan melakukan tindakan sensitif seperti menghapus pengguna.

**Severity:**

High (CVSS V3.1 Base Score: 8.5)

**Step To Reproduce:**

1. lihat halaman sorce code pada endpoint /login di temukan code javascript yang berisi endpoint url admin.

```
var isAdmin = false;
if (isAdmin) {
    var topLinksTag = document.getElementsByClassName("top-links")[0];
    var adminPanelTag = document.createElement('a');
    adminPanelTag.setAttribute('href', '/admin-hdvrj');
    adminPanelTag.innerText = 'Admin panel';
    topLinksTag.append(adminPanelTag);
    var pTag = document.createElement('p');
    pTag.innerText = '|';
    topLinksTag.appendChild(pTag);
}
```
2\. akses langsung url admin tersebut melaui browser:

`https://[lab-id].web-security-academy.net/admin-hdvrj/`
3\. maka ini akan menampilkan halaman admin klik tombol delete user untuk menghapus pengguna tanpa autentikasi.

**Supporting Material/References:**

Recommendations:

1. lindungi semua endpoint administrator dengan mekanisme autentikasi dan otorisasi.
2. hindari mengekspos jalur administrator dalam source code atau file yang dapat di akses secara publik
3. implementasi Role Base Access Control (RBAC) untuk membatasi akses ke fungsionalitas sensitif.

**3. User role controlled by request parameter**

**Description:**

Pada aplikasi web memiliki panel admin yang tidak di lindungi dengan baik. akses pada halaman admin hanya di kontrol oleh parameter Admin yang di simpan di cookie. nilai ini dapat di manipulasi secara langsung oleh pengguna. tanpa validasi di sisi server. hal ini dapat menyebabkan panel admin di akses dan melakukan perubahan data atau pengahapusan user akun.

**Severity:**

High (CVSS V 3.1 Score Base: 8.1)

Step To Reproduce:

1. akses URL dan muncul pesan Halaman admin tidak bisa diakses secara langsung.

`https://<YOUR-LAB-ID>.web-security-academy.net/admin`
2\. Login dengan kredensial wiener:peter

3\. update email dan capture requestnya ubah nilai cookie Admin=false menjadi Admin:true lalu send request.

4\. akses URL /admin dan attacker bisa melakukan remove user pada halaman admin.

**Supporting Manual/References:**

**Recommendations:**

1. Jangan pernah menyimpan status otorisasi (seperti peran `admin`) di sisi klien (cookie/browser).
2. **Lakukan validasi role pengguna sepenuhnya di sisi server, dengan session atau database.**
3. Implementasikan mekanisme otorisasi berbasis session ID yang aman dan tidak bisa dimanipulasi dari sisi pengguna.

## **4. User role can be modified in user profile**

**Description:**

ditemukan sebuah vulnearbility pada fungsi profile pengguna yang bisa melakukan perubahan role control dengan hanya memofifikasi data JSON dalam permintaan Request HTTP. pada vulneability ini memungkinkan user biasa dapat merubah Role Control menjadi administrator dan melakukan perubahan data atau menghapus data user.

Severity:

High (CVSS V 3.1 Base Score:8.1)

Step To Reproduce:

1. melakukan update email lalu tangkap requestnya
2. akases halaman my-account dan ganti email pada fitur email
3. kemudian setelah request di capture maka send permintaan, akan tampil roleid berupa JSON
4. lalu tambahkan Roleid pada request menjadi roleid:2 lalu send request.
5. lalu Periksa response, peran (`roleid`) Anda telah berubah menjadi admin.
6. buka halaman /admin ini bisa menghapus user.

### Supporting Material/References:

Recommendation:

1. Validasi sisi server agar hanya peran yang sah dapat dimodifikasi oleh user yang berwenang.
2. **Jangan izinkan pengguna untuk mengatur atribut role secara langsung melalui permintaan klien.**
3. Terapkan Role Base Access Control (RBAC) yang ketat pada endpoint sensitif seperti `/admin`.

### 5. User ID controlled by request parameter

Description:

ditemukan kerentanan Insecure Direct Object Rereference (IDOR) pada paramester id yang digunakan untuk mengakses endpoint /my-account. paramester ini dapat dimanipulasi untuk mengakses akun pengguna lain tanpa otentikasi tambahan, sehingga menyebabkan pelangaran kerahasian data user.

Severity:

Medium (CVSS V 3.1 Score Base: 4.3)

Step To Reproduce:

1. akses endpoint /my-account?id=wiener.
2. send request ke burp repeater

`GET /my-account?id=carlos`
3\. send request ini akan menampilkan user milik carlos.

Supportting Material /Reference:

### Recommendation:

1. Gunakan Identitas Berdasarkan Session, Bukan Parameter Klien
2. Implementasikan Kontrol Akses Otomatis di Server
3. Lakukan Audit dan Uji Keamanan Berkala

### 6. User ID controlled by request parameter, with unpredictable user IDs

### Description:

Aplikasi web memiliki celah kontrol akses horizontal yang memungkinkan pengguna biasa mengakses data milik pengguna lain dengan memanipulasi parameter id dalam URL. Meskipun ID pengguna bersifat tidak mudah ditebak (unpredictable), URL profil pengguna dapat diungkap secara tidak langsung melalui fitur publik seperti blog post yang menampilkan ID milik pengguna lain seperti “carlos”. Hal ini memungkinkan penyerang mendapatkan akses ke data pribadi atau sensitif pengguna lain seperti API key tanpa autentikasi tambahan.

### Serverity:

Medium (VCSS V 3.1 Score Base: 6.5)

### Step To Reproduce:

1. Buka halaman utama dan cari blog post milik user carlos.
2. Klik nama carlos, lalu salin nilai parameter id dari URL (misalnya: /user/1l4hpws7ke0q89g1).
3. Login menggunakan kredensial yang disediakan (misalnya wiener:peter).
4. Akses halaman akun pengguna (/my-account?id=YOURID).
5. Ganti parameter id dengan ID milik carlos yang telah dicatat.
6. Hasilnya, Anda dapat melihat API key milik carlos tanpa autentikasi tambahan.

Supporting Material/Refences:

### Recommendation:

1. Implementasikan kontrol akses di sisi server untuk memastikan bahwa pengguna hanya dapat mengakses data miliknya berdasarkan sesi, bukan berdasarkan input parameter URL.
2. Hindari menampilkan user ID atau informasi sensitif dalam URL yang dapat diakses publik.
3. Gunakan ID internal yang tidak dapat ditebak dan pastikan permintaan ke data sensitif diverifikasi terhadap identitas pengguna yang telah terautentikasi.

### 7. User ID controlled by request parameter with data leakage in redirect

### Description:

Aplikasi gagal menerapkan kontrol akses yang memadai terhadap parameter `id` pada permintaan pengguna. Hal ini memungkinkan pengguna biasa untuk mengakses informasi sensitif milik pengguna lain dengan mengubah nilai parameter `id` pada URL. Meskipun permintaan diarahkan kembali ke halaman utama, konten respons masih memuat data pribadi milik pengguna target, yaitu API key milik `carlos`.

## Severity:

Medium (CVSS V 3.1 Base Score: 6.5)

### Step To Reproduce:

1. Akses halaman akun, misalnya:

`GET /my-account?id=wiener`
2\. send request ini ke Burp Repeater.

3\. Ubah parameter `id` menjadi `carlos`, seperti:

`GET /my-account?id=carlos`
4\. Amati bahwa walaupun respons HTTP mengarahkan ke halaman utama, **body respons** masih memuat **API key** milik `carlos.`

### Supporting Material/Refences:

### Recommedations:

1. Terapkan validasi akses di sisi server untuk memverifikasi bahwa pengguna hanya dapat mengakses data miliknya sendiri.
2. Jangan sertakan informasi sensitif dalam body respons, terutama saat melakukan pengalihan (redirect).
3. Gunakan mekanisme kontrol akses berbasis session atau token, bukan parameter yang dapat dimanipulasi pengguna.

### 8. User ID controlled by request parameter with password disclosure

### Description:

Aplikasi web memiliki kelemahan pada kontrol akses pengguna yang memungkinkan manipulasi parameter `id` dalam URL untuk mengakses data akun pengguna lain. Dalam kasus ini, kerentanan tersebut memungkinkan pengungkapan kata sandi dari akun administrator, yang dapat dimanfaatkan untuk mengambil alih kontrol penuh aplikasi.

### Severity:

High (CVSS V 3. 1 Base Score: 8.1)

### Step To Reproduce:

1. Akses halaman akun pengguna dan perhatikan URL, misalnya:

`https://YOUR-LAB-ID.web-security-academy.net/my-account?id=wiener`
2\. Ubah parameter `id` menjadi `administrator`:

`https://YOUR-LAB-ID.web-security-academy.net/my-account?id=administrator`
3\. Lihat respon header di Burp Repeater temukan password administrator.

4\. Logout, lalu login sebagai administrator menggunakan password yang ditemukan.

5\. Akses panel admin dan hapus user **carlos**.

### Supporting Material/Reference:

### Recommendation:

1. Validasi dan kontrol akses pengguna harus dilakukan sepenuhnya di sisi server, berdasarkan sesi autentikasi, bukan dari parameter yang dikirim oleh klien.
2. Sembunyikan atau batasi informasi sensitif seperti password dalam respon API.
3. Terapkan prinsip Least Privilege dan audit akses secara rutin untuk mendeteksi anomali.

### 9. Insecure direct object references

### Description:

Aplikasi tidak melakukan validasi akses yang benar terhadap file transcript chat berdasarkan ID numerik. Hal ini memungkinkan penyerang untuk mengakses data milik pengguna lain hanya dengan mengubah parameter ID pada URL. Kerentanan ini merupakan jenis *Insecure Direct Object Reference*, yang bisa menyebabkan pelanggaran data sensitif dan pengambilalihan akun.

### Severity:

Medium(CVSS V 3.1 Base Score: 6.5)

### Step To Reproduce:

1. Klik tab **Live Chat** dan kirim pesan acak.
2. Setelah itu, klik **View transcript**. Perhatikan URL yang muncul:

`https://<lab-id>.web-security-academy.net/files/transcript/4.txt`
3\. Ubah angka pada URL menjadi `1.txt` dan akses URL tersebut.

4\. Anda akan melihat transkrip percakapan pengguna lain, termasuk kredensial login.

5\. Kembali ke halaman utama dan login menggunakan kredensial yang ditemukan.

### Supporting Material/Reference:

### **Recommendations:**

1. Terapkan kontrol akses berbasis objek di sisi server agar hanya pengguna yang berwenang yang dapat mengakses resource tertentu.
2. Gunakan pengidentifikasi yang tidak dapat ditebak, seperti UUID, untuk referensi file.
3. Lakukan audit keamanan berkala terhadap seluruh endpoint yang menerima input pengguna untuk mencegah akses tidak sah.

10\. URL-based access control can be circumvented

### Description:

Aplikasi tidak menerapkan kontrol akses yang kuat pada URL yang dilindungi. Meskipun akses langsung ke endpoint `/admin` dibatasi, penyerang dapat mem-bypass kontrol ini dengan memanipulasi header `X-Original-URL`. Hal ini memungkinkan akses tidak sah ke fungsi administratif, termasuk penghapusan akun pengguna.

### Severity:

### Supporting Material/Reference:

1. Kirim permintaan tersebut ke Burp Repeater. Ubah URL menjadi / dan tambahkan header:

`X-Original-URL: /admin`
2\. Untuk menghapus pengguna, ubah URL menjadi:

`/?username=carlos`
dan set header: Akun carlos berhasil dihapus.

`X-Original-URL: /admin/delete`
### Supporting Material/Reference:

Recommendations:

1. Jangan andalkan header non-standar seperti X-Original-URL untuk kontrol akses.
2. Terapkan otorisasi berbasis peran di sisi server untuk setiap endpoint sensitif.
3. Lakukan audit menyeluruh terhadap semua mekanisme routing dan reverse proxy yang digunakan.

### 11. Method-based access control can be circumvented

### Description:

Aplikasi web yang diuji memiliki kelemahan kontrol akses berbasis metode HTTP. Fitur administratif seperti promosi pengguna ke peran admin hanya dilindungi oleh metode HTTP tertentu (misalnya POST), namun tidak dilakukan validasi menyeluruh di sisi server. Hal ini memungkinkan penyerang dengan kredensial pengguna biasa untuk menyalahgunakan metode HTTP lain (seperti GET) untuk mengakses fungsi-fungsi terbatas tanpa otorisasi.

### Severity:

High (CVSS V 3.1 Base Score: 7.1)

### Step To Reproduce:

1. Masuk ke aplikasi menggunakan kredensial admin.
2. Akses panel admin dan kirim permintaan untuk mempromosikan pengguna carlos ke Burp Repeater.
3. Buka jendela penyamaran, login sebagai pengguna non-admin.
4. Salin cookie sesi pengguna non-admin ke permintaan sebelumnya di Repeater. Kirim ulang permintaan POST dan perhatikan bahwa respons menunjukkan Unauthorized.
5. Ubah metode permintaan dari POST lalu ke GET, dan kirim ulang.
6. Ubah parameter username=carlos menjadi

`GET /admin-roles?username=wiener&action=upgrade`
kirim permintaan GET dan perhatikan bahwa permintaan berhasil.

Supporting Material/Reference:

### Recommendations:

1. Validasi otorisasi pengguna di sisi server terlepas dari metode HTTP yang digunakan.
2. Terapkan kontrol akses berbasis peran (RBAC) secara konsisten untuk semua fungsi sensitif.
3. Gunakan middleware atau filter otentikasi di setiap endpoint administratif, bukan hanya tergantung pada jenis request.

### 12. Multi-step process with no access control on one step

### Description:

Aplikasi memiliki proses multi-langkah untuk melakukan aksi sensitif (promosi hak akses pengguna), namun salah satu langkah penting tidak dilindungi oleh kontrol akses yang memadai. Hal ini memungkinkan pengguna biasa mengakses langkah tersebut secara langsung dan melakukan tindakan administratif yang seharusnya dibatasi untuk peran admin saja.

### Severity:

High (CVSS V 3.1 Base Score: 8.1)

### Step To Reproduce:

1. Login ke aplikasi menggunakan kredensial admin.
2. Akses panel admin dan lakukan aksi promosi terhadap pengguna carlos, lalu capture request HTTP-nya menggunakan Burp Repeater.
3. Buka jendela browser baru dalam mode incognito, login dengan kredensial pengguna biasa (non-admin).
4. Salin session cookie dari pengguna biasa ke permintaan HTTP di Burp Repeater.
5. Ubah parameter username menjadi

`GET /admin-roles?action=upgrade&confirmed=true&username=wiener`
lalu kirim ulang request tersebut.

6\. Pengguna biasa berhasil dipromosikan tanpa hak akses admin yang sah.

### Supporting Material/References:

### Recommendations:

1. Terapkan kontrol akses berbasis peran (RBAC) secara konsisten pada setiap endpoint sensitif, termasuk pada langkah-langkah individual dalam proses multi-tahap.
2. Lakukan validasi otorisasi di sisi server, bukan hanya melalui antarmuka pengguna.
3. Audit semua endpoint backend untuk memastikan tidak ada fungsi administratif yang dapat diakses oleh pengguna biasa.

### 12. Referer-based access control

### Description:

Aplikasi web mengandalkan header `Referer` untuk mengontrol akses ke fungsi administratif tanpa menerapkan validasi berbasis sesi atau otorisasi pengguna yang sah. Hal ini memungkinkan pengguna biasa untuk mengakses endpoint sensitif hanya dengan memalsukan atau menghilangkan header `Referer`.

### Severity:

High (CVSS V 3.1 Base Score:8.1)

### Step To Reproduce:

1. Login sebagai admin dan akses panel /admin.
2. Gunakan Burp Suite untuk meng-capture request saat melakukan aksi promosi terhadap user carlos.
3. Buka jendela browser dalam mode incognito dan login sebagai user biasa.
4. Akses endpoint berikut langsung:

`GET /admin-roles?username=carlos&action=upgrade`
5\. lalu capture request wiener dan modifikasi endpoint nya seperti:

```
GET /admin-roles?username=wiener&action=upgrade
Referer: https://0a7f005f03ca13a7818657d700b20007.web-security-academy.net/admin
```
6\. Akses akan diberikan meskipun user bukan admin — karena hanya `Referer` yang dijadikan dasar akses kontrol.

### Supporting Material/Reference:

### Recommendation:

1. Gunakan otorisasi berbasis peran (Role-Based Access Control) pada sisi server, bukan berdasarkan header seperti Referer yang bisa dimanipulasi.
2. Validasi hak akses di semua endpoint penting dengan memverifikasi peran pengguna dari sesi aktif.
3. Implementasi middleware otorisasi di sisi server untuk memastikan semua permintaan dilindungi secara konsisten.
