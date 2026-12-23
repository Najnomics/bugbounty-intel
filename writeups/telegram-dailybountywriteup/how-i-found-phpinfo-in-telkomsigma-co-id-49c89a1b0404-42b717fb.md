# How I Found phpinfo Exposure In telkomsigma.co.id

- **Source URL:** https://firdausmuhammadismail.medium.com/how-i-found-phpinfo-in-telkomsigma-co-id-49c89a1b0404?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250425225032/https://firdausmuhammadismail.medium.com/how-i-found-phpinfo-in-telkomsigma-co-id-49c89a1b0404
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9452 (id 9452)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found phpinfo Exposure In telkomsigma.co.id

hi semua, kembali lagi. pada artikel ini saya akan membagikan kepada kalian bagaimana saya mendapatkan informasi sensitif dari situs telkomsigma.co.id yang berujung kepada pengungkapan informasi phpfile.php

**Summary:**

ketika saya memeriksa bahwa server tidak menyembunyikan origin ip, maka saya beransumsi bahwa kemungkinan ip tersebut merupakan ip server dari situs target saya.

Step to Reproduce:

dikarenakan saya melaporkan ini tidak disertai gambar PoC, hanya phpinfo yang terekspos, maka saya hanya akan menulis dalam berbentuk tulisan yang mudah dipahami

- saya memeriksa host dari target saya, biasanya di viewdns.info atau dari fofa.info
- tapi seingat saya, saya menggunakan viewdns.info untuk menemukan origin ip dari case ini

**PoC:**

- poc tidak panjang panjang, sesudah saya memeriksa origin ip dari viewdns.info maka saya memeriksa apakah alamat IP tersebut memang berasal dari alamat host yang benar
- menggunakan shodan.io, anda bisa memperhatikan dibagian host dan domain. jika value nya merujuk ke domain target anda, maka bisa dipastikan bahwa itu adalah alamat IP asli yang tidak memakai dan dilindungi oleh waf (web application firewall)
- sesudah itu, saya menambahkan path di IP tersebut /phpinfo.php, maka IP yang rentan terhadap phpinfo exposure adalah seperti ini: http://\<origin\_ip>/phpinfo.php
- dan saya mendapatkan ini

**Timeline:**

- 11 September 2024 report
- bad ending. bug diperbaiki dan report tidak dibalas

semoga bermanfaat…
