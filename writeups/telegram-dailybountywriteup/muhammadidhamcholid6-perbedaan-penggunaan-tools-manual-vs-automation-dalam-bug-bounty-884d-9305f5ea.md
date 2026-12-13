# Perbedaan Penggunaan Tools Manual vs Automation dalam Bug Bounty

- **Source URL:** https://medium.com/@muhammadidhamcholid6/perbedaan-penggunaan-tools-manual-vs-automation-dalam-bug-bounty-884d2c638ab4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250716010022/https://medium.com/@muhammadidhamcholid6/perbedaan-penggunaan-tools-manual-vs-automation-dalam-bug-bounty-884d2c638ab4
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10202 (id 10202)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Perbedaan Penggunaan Tools Manual vs Automation dalam Bug Bounty

# Introduction

Dalam dunia bug bounty, seorang ethical hacker dapat memilih antara menggunakan pendekatan manual atau otomatisasi (automation) saat melakukan eksplorasi dan pengujian keamanan aplikasi. Keduanya memiliki kelebihan dan kekurangan masing-masing, serta penggunaannya tergantung pada tujuan, konteks, dan pengalaman hunter itu sendiri.

# Tools Manual

Tools manual adalah alat atau teknik yang memerlukan interaksi langsung dari pengguna dalam proses pengujian dan analisis. Contohnya seperti menggunakan Burp Suite untuk mengubah request, atau mengecek parameter secara manual di browser.

## Kelebihan

- Memberikan **kontrol penuh** terhadap setiap langkah testing.
- Lebih akurat dalam **mengidentifikasi bug kompleks** seperti IDOR, logika bisnis, dan authorization bypass.
- Cocok untuk **analisis mendalam** dan pengujian lanjutan.
- Minim risiko false positive karena dianalisis secara langsung oleh manusia.

## Kekurangan

- Memakan waktu dan tenaga lebih banyak.
- Kurang efisien untuk skala target yang besar (ratusan subdomain, banyak parameter).
- Membutuhkan pemahaman teknis yang lebih baik.

## Tools Manual

- Burp Suite (intercept & repeater)
- Browser DevTools
- curl / HTTPie (untuk uji endpoint)
- Postman (testing API)
- Man-in-the-middle proxy (ZAP, Fiddler)

# Tools Automation

**Tools automation** menjalankan berbagai tugas secara otomatis tanpa perlu banyak intervensi manual. Cocok untuk tahap awal seperti **recon**, **scanning**, dan **crawling**, terutama saat kamu ingin menganalisis target dalam jumlah besar.

## Kelebihan

- Cepat dan efisien dalam mengumpulkan informasi atau melakukan scanning.
- Bisa digunakan untuk menemukan bug umum secara massal, seperti subdomain takeover, misconfigured headers, exposed endpoints, dll.
- Membantu memetakan permukaan serangan (attack surface) lebih luas dalam waktu singkat.

## Kekurangan

- Potensi false positive tinggi, karena tidak semua output bisa diandalkan langsung.
- Tidak efektif dalam menangani bug yang membutuhkan interaksi logika atau pemahaman konteks.
- Bisa dianggap sebagai spam oleh platform bug bounty jika digunakan berlebihan tanpa kontrol.

## Tools Automation:

- Subfinder (enumerasi subdomain)
- httpx (cek host aktif)
- Nuclei (template-based vulnerability scanner)
- ParamSpider (parameter discovery)
- Dirsearch (directory brute force)
- Xray / Dalfox / XSStrike (XSS automation)

# Kapan Menggunakan Manual dan Automation

Situasi Gunakan Ingin eksplorasi endpoint spesifik

Manual Testing bug logika bisnis (misalnya validasi harga)

Manual Scan subdomain dalam jumlah besar

Deteksi cepat header security, direktori,

Ingin pastikan bug valid sebelum report

Menganalisis aplikasi berbasis API atau mobile


# Kesimpulan

Tools automation dan manual bukan untuk dibandingkan, tapi untuk dikombinasikan.

Automation sangat efektif untuk mempercepat proses dan mendeteksi bug permukaan, sementara manual diperlukan untuk menguji dan memahami bug yang lebih kompleks dan berdampak tinggi.

Seorang bug hunter yang baik tahu kapan harus mengotomasi dan kapan harus menyelami manual. Gunakan automation sebagai peta, dan gunakan pendekatan manual untuk menavigasi jalan menuju bug valid dan berkualitas tinggi.

#IDNBootCampCyber #CyberSecurity
