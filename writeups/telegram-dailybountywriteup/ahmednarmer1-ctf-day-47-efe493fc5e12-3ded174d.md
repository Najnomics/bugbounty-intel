# CTF Day(47)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-47-efe493fc5e12?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821200433/https://medium.com/@ahmednarmer1/ctf-day-47-efe493fc5e12
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10448 (id 10448)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(47)

# picoCTF Web Exploitation: Client-side-again

# Introduction

Just like CTF Day(16) =>[https://medium.com/@ahmednarmer1/ctf-day-16-ebb36a6cb1ee](/@ahmednarmer1/ctf-day-16-ebb36a6cb1ee)

# Challenge Walkthrough

**After reading the lab title “Client-side-again”**, it’s clear that our main target is to inspect client-side components — specifically HTML, JavaScript, and CSS. In web security, valuable information such as hidden fields, developer comments, or insecure logic can often be discovered just by analyzing these client-side files.

While inspecting we found this code

```
<script type="text/javascript">
  var _0x5a46=['f49bf}','_again_e','this','Password\x20Verified','Incorrect\x20password','getElementById','value','substring','picoCTF{','not_this'];(function(_0x4bd822,_0x2bd6f7){var _0xb4bdb3=function(_0x1d68f6){while(--_0x1d68f6){_0x4bd822['push'](_0x4bd822['shift']());}};_0xb4bdb3(++_0x2bd6f7);}(_0x5a46,0x1b3));var _0x4b5b=function(_0x2d8f05,_0x4b81bb){_0x2d8f05=_0x2d8f05-0x0;var _0x4d74cb=_0x5a46[_0x2d8f05];return _0x4d74cb;};function verify(){checkpass=document[_0x4b5b('0x0')]('pass')[_0x4b5b('0x1')];split=0x4;if(checkpass[_0x4b5b('0x2')](0x0,split*0x2)==_0x4b5b('0x3')){if(checkpass[_0x4b5b('0x2')](0x7,0x9)=='{n'){if(checkpass[_0x4b5b('0x2')](split*0x2,split*0x2*0x2)==_0x4b5b('0x4')){if(checkpass[_0x4b5b('0x2')](0x3,0x6)=='oCT'){if(checkpass[_0x4b5b('0x2')](split*0x3*0x2,split*0x4*0x2)==_0x4b5b('0x5')){if(checkpass['substring'](0x6,0xb)=='F{not'){if(checkpass[_0x4b5b('0x2')](split*0x2*0x2,split*0x3*0x2)==_0x4b5b('0x6')){if(checkpass[_0x4b5b('0x2')](0xc,0x10)==_0x4b5b('0x7')){alert(_0x4b5b('0x8'));}}}}}}}}else{alert(_0x4b5b('0x9'));}}
</script>
```
To make the JavaScript code easier to read, we can use a deobfuscator like [de4js](https://lelinhtinh.github.io/de4js/). After unpacking the code, locate and arrange the `checkpass.substring` parts you’ll get the valid password:

**picoCTF{n0t\_this\_again\_e\_\*\*9bf}**

```
function verify() {
    checkpass = document.getElementById('pass').value;
    split = 0x4;
    if (checkpass.substring(0x0, split * 0x2) == 'picoCTF{') {
        if (checkpass.substring(0x7, 0x9) == '{n') {
            if (checkpass.substring(split * 0x2, split * 0x2 * 0x2) == 'not_this') {
                if (checkpass.substring(0x3, 0x6) == 'oCT') {
                    if (checkpass.substring(split * 0x3 * 0x2, split * 0x4 * 0x2) == 'f49bf}') {
                        if (checkpass.substring(0x6, 0xb) == 'F{not') {
                            if (checkpass.substring(split * 0x2 * 0x2, split * 0x3 * 0x2) == '_again_e') {
                                if (checkpass.substring(0xc, 0x10) == 'this') {
                                    alert('Password Verified');
                                }
                            }
                        }
                    }
                }
            }
        }
    } else {
        alert('Incorrect password');
    }
}
```
Challenge Solved !

# The Point of This Lab

It provides useful insight into tools that help deobfuscate JavaScript files.
