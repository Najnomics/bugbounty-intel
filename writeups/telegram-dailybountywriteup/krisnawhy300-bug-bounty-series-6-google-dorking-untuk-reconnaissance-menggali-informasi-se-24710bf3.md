# BUG-BOUNTY SERIES 6

- **Source URL:** https://medium.com/@krisnawhy300/bug-bounty-series-6-google-dorking-untuk-reconnaissance-menggali-informasi-sensitif-secara-611d1f390449?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260426183813/https://medium.com/@krisnawhy300/bug-bounty-series-6-google-dorking-untuk-reconnaissance-menggali-informasi-sensitif-secara-611d1f390449
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13394 (id 13394)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# BUG-BOUNTY SERIES 6: Google Dorking untuk Reconnaissance — Menggali Informasi Sensitif Secara Efektif

Dalam proses Bug Bounty, tidak semua celah ditemukan melalui scanning atau eksploitasi langsung. Banyak kerentanan justru berasal dari informasi yang terekspos secara publik, tanpa disadari oleh pemilik sistem.

Salah satu teknik paling powerful dalam tahap reconnaissance adalah **Google Dorking**.

Teknik ini memungkinkan seorang bug hunter menemukan:

- File sensitif
- Endpoint tersembunyi
- Kredensial yang bocor
- Hingga misconfiguration yang tidak terlihat secara langsung di aplikasi

Jika digunakan dengan benar, Google Dorking dapat membuka akses ke attack surface yang tidak terdeteksi oleh tools scanning biasa.

## Apa Itu Google Dorking?

Google Dorking adalah teknik pencarian lanjutan menggunakan query khusus di mesin pencari untuk menemukan informasi spesifik yang tidak muncul dalam pencarian biasa.

Teknik ini memanfaatkan bagaimana mesin pencari mengindeks data dari internet, termasuk:

- File yang tidak sengaja dipublikasikan
- Halaman admin yang tidak dilindungi
- Endpoint API yang terekspos
- Data sensitif dalam berbagai format

## Cara Kerja Google Dorking

Mesin pencari seperti Google melakukan crawling dan indexing terhadap halaman web. Dalam proses ini, banyak data yang sebenarnya tidak intended untuk publik tetap ikut terindeks.

Dengan menggunakan operator khusus (dorks), kita bisa memfilter hasil pencarian menjadi sangat spesifik.

## Contoh Teknik dan Query Google Dorking

Berikut beberapa kategori dork yang sering digunakan dalam Bug Bounty:

## 1. Mencari File Sensitif

File seperti PDF, Excel, atau TXT sering kali mengandung informasi internal.

**Contoh:**

```
site:target.com filetype:pdf
site:target.com filetype:xls
site:target.com filetype:csv
```
**Tujuan:**

- Menemukan dokumen internal
- Mengidentifikasi struktur organisasi
- Mendapatkan data yang bisa digunakan untuk social engineering

## 2. Mencari Halaman Login atau Admin

Halaman admin yang tidak dilindungi dengan baik sering menjadi entry point.

**Contoh:**

```
site:target.com inurl:admin
site:target.com intitle:"login
```
**Tujuan:**

- Menemukan panel admin tersembunyi
- Mengidentifikasi endpoint autentikasi

## 3. Mencari File Database atau Backup

Beberapa developer tidak sengaja mengekspos file backup.

**Contoh:**

```
site:target.com filetype:sql
site:target.com filetype:bak
site:target.com filetype:env
```
**Tujuan:**

- Mengakses struktur database
- Mendapatkan kredensial atau konfigurasi sistem

## 4. Mencari Kredensial yang Bocor

Kesalahan konfigurasi dapat menyebabkan kredensial muncul di file publik.

**Contoh:**

```
site:target.com filetype:txt intext:username
site:target.com intext:"password"
```
**Tujuan:**

- Menemukan username/password
- Mengidentifikasi potensi account takeover

## 5. Mencari Endpoint atau Service Tersembunyi

Google juga bisa membantu menemukan endpoint yang tidak ter-link secara langsung.

**Contoh:**

```
site:target.com inurl:api
site:target.com inurl:dev
site:target.com inurl:staging
```
**Tujuan:**

- Menemukan environment development
- Mengidentifikasi API yang belum diamankan

## Teknik Lanjutan dalam Google Dorking

Untuk hasil yang lebih maksimal, kombinasi beberapa operator sangat disarankan.

**Contoh kombinasi:**

```
site:target.com filetype:log "error"
site:target.com inurl:backup ext:zip
```
Pendekatan ini membantu mempersempit hasil dan meningkatkan akurasi temuan.

## Etika dan Batasan dalam Penggunaan Google Dorking

Meskipun data yang ditemukan bersifat publik, penggunaannya tetap harus mengikuti prinsip etika dalam Bug Bounty:

- Gunakan hanya pada target yang **terdaftar dalam program resmi**
- Jangan menyalahgunakan data sensitif yang ditemukan
- Hindari akses atau eksploitasi yang melanggar scope program
- Laporkan temuan sesuai prosedur responsible disclosure

## Tips Efektif Menggunakan Google Dorking

## 1. Kombinasikan dengan Recon Lain

Gunakan bersama:

- Subdomain enumeration
- DNS enumeration
- HTTP probing

## 2. Simpan dan Klasifikasikan Hasil

Pisahkan berdasarkan kategori:

- Kredensial
- Endpoint
- File sensitif

## 3. Gunakan Tools Pendukung

Selain manual query, Anda bisa menggunakan:

- Automasi dorking script
- Integrasi dengan tools seperti Shodan (untuk exposure service)

## 4. Fokus pada Pola, Bukan Hanya Data

Hunter profesional tidak hanya mengumpulkan data, tetapi:

- Menganalisis pola exposure
- Mengidentifikasi potensi vulnerability lanjutan

## Kesimpulan Series 6

Google Dorking adalah teknik reconnaissance yang sangat efektif untuk menemukan informasi tersembunyi yang sering diabaikan oleh banyak bug hunter.

Dengan pendekatan yang tepat, teknik ini dapat membuka jalan menuju vulnerability dengan effort yang relatif kecil namun berdampak besar.

🔐 **“Informasi yang terekspos adalah pintu masuk pertama menuju eksploitasi.”**
