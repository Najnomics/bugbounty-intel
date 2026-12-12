# Burp Suite Android Emulator

- **Source URL:** https://adamjsturge.medium.com/burp-suite-android-emulator-5c030d420394?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221221060459/https://adamjsturge.medium.com/burp-suite-android-emulator-5c030d420394
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1135 (id 1135)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Burp Suite Android Emulator

Guide to setup Burp Suite on your Android Emulator

Burp link a [great guide](https://blog.ropnop.com/configuring-burp-suite-with-android-nougat) for setting this up which I’ll be referencing but it’s not for emulator and I’ve found no complete guide online so I’ll make one here. If you like it follow my [Twitter](https://twitter.com/AdamJSturge) and medium for more guides and tips

Install [Android Studio](https://developer.android.com/studio)

Run this command in your terminal to allow you to make changes to your emulator’s system

`launchctl setenv studio.emu.params -writable-system`
Install [adb](https://developer.android.com/studio/command-line/adb): `adb devices` will let you know if it’s installed

In Burp go to ‘Proxy Tab’ click ‘options’. In the ‘Proxy listeners’ export your cert in der format. I called it `cacert.der`

Run these 3 commands to change the cert to a pem and it’s name to it’s `hash value` appended with `.0` (Replace \<hash> with the hash printed from the second command)

```
openssl x509 -inform DER -in cacert.der -out cacert.pem
openssl x509 -inform PEM -subject_hash_old -in cacert.pem |head -1
mv cacert.pem <hash>.0
```
We need to start the emulator on android studio, so open an empty project and hit the start button that’s highlighted in my photo

Once the emulator is up we are going to adb push the cert to the device

```
adb root
adb remount
adb push <cert>.0 /sdcard/
```
Now we are going to move the file and give it permissions

```
adb shell
mv /sdcard/<cert>.0 /system/etc/security/cacerts/
chmod 644 /system/etc/security/cacerts/<cert>.0
reboot
```
After a reboot your cert should show up in ‘Settings’ => ‘Security’ => ‘More security settings’ => ‘Encryptions and credentials’ => ‘Trusted credentials’

The last step is to go into Android Studio settings and enable proxy (whatever port you use works as long as it’s the same on burp)

For me it didn’t work until I used 127.0.0.1 and I used `Check connection` with google and saw it on my burp HTTP history

I did have the Play Store on the emulator so instead I used [https://apkpure.com/](https://apkpure.com/) to get APKs and just `abd push` to get them on the device and run them

Follow me on Twitter [https://twitter.com/AdamJSturge](https://twitter.com/AdamJSturge) and here on medium
