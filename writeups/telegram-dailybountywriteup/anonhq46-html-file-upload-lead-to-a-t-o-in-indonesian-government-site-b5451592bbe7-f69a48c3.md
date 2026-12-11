# Html File Upload Lead to A.T.O in Indonesian Government Site

- **Source URL:** https://medium.com/@anonhq46/html-file-upload-lead-to-a-t-o-in-indonesian-government-site-b5451592bbe7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221212013837/https://medium.com/@anonhq46/html-file-upload-lead-to-a-t-o-in-indonesian-government-site-b5451592bbe7
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/897 (id 897)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Html File Upload Lead to A.T.O in Indonesian Government Site

Hello Hunters *👋*, perkenalkan saya adalah seorang Bug Hunter, saya hanya mencari celah atau bug disaat saya mempunyai waktu luang saja, karena saya disibukan dengan kegiatan kuliah *🥱*. Ini adalah artikel pertama saya di Medium, jadi jangan berharap yang bagus*😅*


**Awalan**

Seperti yang saya bilang tadi, disaat waktu luang, saya sebisa mungkin melakukan Bug Hunt, dan pada saat ini yang menjadi target saya adalah situs salah satu pemerintah *(Anggap saja target.go.id).*

**Hunt Time 😈**

Langsung saja ke-writeupnya. Setelah saya cari tau, di domain utamanya memiliki sedikit fungsi, jadi saya memutuskan untuk mencari di subdomainnya saja dan menemukan situs yang saya pikir menarik karena disana adalah tempat permintaan informasi (*entah informasi apah*😅), tapi disana jika ingin mengajukan permintaan, sebelumnya harus mendaftar akun terlebih dahulu dengan syarat:

1. Mengisi Nomor KTP,
2. Alamat Domsili,
3. Nama Lengkap,
4. Nomor Telepon, dan

Setelah mendaftar kita diwajibkan untuk memverifikasikan dengan mengklik url di inbox email, tapi sebelum itu kita diarahkan ke halaman yang dimana nama kita yang diinputkan ada disana (Reflected). Langsung saja saya daftar lagi tapi memasukan payload XSS di nama saya, kemudian payloadnya berhasil berjalan, tapi sepertinya ini hanya self XSS jadi saya biarkan.

Setelah memverifikasikan akun, kita diarahkan ke-endpoint “*sub.target.go.id/profil".* Disana kita dapat mengedit/mengubah profil kita (*saya sudah mencoba payload XSS, HTMLi, CSSi tapi tidak ada yang berhasil*😪), dan ketika saya ingin menguji fungsi upload foto profile, saya menyadari bahwa eksitensi filenya akan berubah sesuai dengan file signaturenya, dan jika eksitensinya .php maka file akan disimpan tanpa eksistensi “sub.target.go.id/imaginary\_path/\[RANDOM\_FILE\_NAME\].”, saya sudah coba berbagai cara untuk mem-bypassnya, tapi tetap tidak bisa. Jika file php tidak bisa maka saya mencoba file html dan ternyata bisa!, begitupun ketika menjalankan javascript disana.

Tapi ketika mengambil cookie entah mengapa hanya ada XSRF Token saja.

Begitupun ketika mencoba SSRF (*via iframe/src=*) sepertinya itu dirender client side jadi tidak bisa. Walaupun masih memungkinkan untuk berbagai macam attack scenario seperti Open Redirect, dll. Saya tetap menginginkan bug yang fatal dan disitulah saya berfikir Account Takeover via CSRF. Akan tetapi, masih memiliki masalah, yaitu mereka juga menerapkan csrf token yang berbeda di tiap request dan itu tertera di halaman profil kita. Dan tentu saja saya tau cara bypassnya 😎

**PoC**

Sebelumnya saya jelaskan, main browser kita dan iframe didalamnya itu tidak bisa berkomunikasi satu sama lain, kecuali, Protokolnya sama, Domainnya sama, dan Portnya juga sama, barulah dapat berkomunikasi. Jadi gini kita ada csrf token di halaman profile dan kita dapat mengupload file html, kan filenya tersimpan di protokol, domain, dan port yang sama tuh, jadi saya berfikir untuk mengambil token via iframe dengan javascript, and it work again 😎.

langsung saja saya membuat script agar tiap kali membuka file htmlnya ia akan merequest untuk mengganti password yang kita inginkan, singkat cerita itu berhasil 😎.

# Timeline:

- 20/Nov/2022 : *reported*
- 29/Nov/2022 : *Accepted and valid*
- 1/Des/2022 : *Bounty Rp.500.000*

**Sekian Thaks for Reading ✨**
