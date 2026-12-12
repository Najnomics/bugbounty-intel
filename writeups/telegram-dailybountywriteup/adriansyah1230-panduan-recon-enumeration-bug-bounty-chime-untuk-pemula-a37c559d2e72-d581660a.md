# Panduan Recon & Enumeration Bug Bounty (Chime) untuk Pemula

- **Source URL:** https://medium.com/@adriansyah1230/panduan-recon-enumeration-bug-bounty-chime-untuk-pemula-a37c559d2e72?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260301204635/https://medium.com/@adriansyah1230/panduan-recon-enumeration-bug-bounty-chime-untuk-pemula-a37c559d2e72
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12824 (id 12824)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Panduan Recon & Enumeration Bug Bounty (Chime) untuk Pemula

Bug bounty itu seperti “lomba mencari celah keamanan” **secara legal** di website/aplikasi yang memang membuka program keamanan. Di halaman Trust & Safety, Chime menyebut mereka punya program bug bounty aktif melalui Bugcrowd, jadi pengujian harus mengikuti aturan dan scope yang ditentukan.

## 1) Persiapan Lab: Windows + VirtualBox + Kali

Agar aman, latihan sebaiknya dilakukan di mesin virtual (VM), jadi sistem utama Windows kita tidak “kotor” oleh tools pentest. kita bisa install VirtualBox di Windows, lalu jalankan Kali Linux sebagai VM.

Langkah ringkasnya:

- Install VirtualBox di Windows, lalu download Kali Linux (versi untuk VirtualBox).
- Import Kali ke VirtualBox, lalu atur jaringan (umumnya NAT sudah cukup untuk browsing dan riset).
- Setelah Kali menyala, lakukan update agar tool dan sistemnya terbaru:

```
sudo apt update && sudo apt -y full-upgrade
sudo reboot
```
## 2) Daftar Platform Bug Bounty

Untuk tugas ini, kita diminta daftar di beberapa platform tempat program bug bounty dipublikasikan:

- Bugcrowd ([program Chime ada di sini](https://bugcrowd.com/engagements/chime)).

- HackerOne (H1).

- YesWeHack.

Tips: isi profil dengan benar, karena dalam dunia bug bounty, laporan kita akan dinilai dan diverifikasi oleh tim triage/security.

## Berikut versi yang telah diperbaiki strukturnya — saya merapikan hierarki, konsistensi format kode, dan alur penjelasannya agar lebih mudah dibaca.

## 3. Pilih Target & Pastikan Legal (Scope)

Dalam bug bounty, kita tidak boleh sembarangan men-scan semua domain di internet. Kita harus memilih target yang memang **in scope** — artinya, target yang secara eksplisit diizinkan untuk diuji sesuai aturan program.

Salah satu contoh target web publik yang sering dipakai untuk latihan recon pasif adalah [www.chime.com](https://www.chime.com). Namun, selalu cek scope yang berlaku di program bug bounty-nya dan patuhi larangan seperti DoS, social engineering, atau mengakses data orang lain. Chime sendiri menekankan agar pengujian dilakukan secara bertanggung jawab dan mengarahkan security researcher ke program mereka di Bugcrowd.

## 4. Recon & Enumeration

Tahap ini intinya adalah **mengumpulkan informasi** sebelum mencari bug — seperti detektif yang mengumpulkan petunjuk sebelum menarik kesimpulan.

## Cek WHOIS

WHOIS adalah “data pendaftaran” sebuah domain, mirip seperti KTP-nya domain. Dari data WHOIS publik, `chime.com` tercatat dibuat pada 17 Juli 1997 dengan registrar CSC Corporate Domains, Inc.

`whois chime.co`
## Identifikasi Web Stack

Web stack mencakup CDN/WAF (pelindung server), library frontend, hingga layanan pihak ketiga. Sebagai contoh, analisis pihak ketiga terhadap `chime.com` mendeteksi Cloudflare, OneTrust, Segment, dan beberapa teknologi lain. Data ini bukan bukti mutlak, tapi cukup untuk membangun gambaran awal tentang infrastruktur target.

## DNS Enumeration

DNS bekerja seperti buku telepon: domain diterjemahkan menjadi alamat server. Record yang perlu diperhatikan antara lain NS (nameserver), MX (email), TXT (verifikasi/keamanan), dan A/AAAA (alamat IP).

```
dig chime.com NS +short
dig chime.com MX +short
```
**Kenapa zone transfer (AXFR) sering diblokir?**

AXFR ibarat meminta “salinan penuh buku telepon” suatu domain. Organisasi serius umumnya memblokir AXFR publik agar daftar host dan subdomain internal tidak bocor. Jika hasilnya `REFUSED`, `NOTAUTH`, atau timeout — itu hal yang normal dan justru bisa dicatat sebagai bukti kontrol keamanan yang baik dalam laporan kita.

## Subdomain Enumeration

Subdomain seperti `app.chime.com` atau `help.chime.com` bisa memiliki fungsi yang sangat berbeda — login, API, help center, staging, dan lain-lain. Bug sering muncul di area yang jarang diperhatikan, sehingga subdomain enumeration menjadi langkah yang penting.

## Directory Discovery

Tahap ini seperti mencari “ruangan-ruangan” di dalam sebuah website, misalnya `/login`, `/api`, atau `/admin`. Saat melakukannya di program bug bounty, lakukan dengan pelan dan terukur — hindari mengirim terlalu banyak request yang bisa mengganggu layanan.

## Wayback Machine URL Enumeration

Wayback Machine menyimpan arsip halaman lama yang kadang masih mengandung endpoint atau parameter yang sudah usang namun belum sepenuhnya dihapus. Fokuskan penelusuran pada URL yang memiliki parameter `?` atau ekstensi file sensitif seperti `.json` untuk ditinjau secara aman.

## Google Dorking

Dorking adalah teknik OSINT yang memanfaatkan operator pencarian untuk menemukan informasi publik yang “tersembunyi” di mesin pencari, seperti dokumen PDF, halaman login, atau halaman error yang terekspos.

```
textsite:chime.com inurl:login
site:chime.com filetype:pdf
site:chime.com "openapi" OR "swagger"
```
Ada bagian tertentu yang ingin dikembangkan lebih lanjut, misalnya menambahkan penjelasan tool otomatis seperti `subfinder` atau `amass` untuk subdomain enumeration?
