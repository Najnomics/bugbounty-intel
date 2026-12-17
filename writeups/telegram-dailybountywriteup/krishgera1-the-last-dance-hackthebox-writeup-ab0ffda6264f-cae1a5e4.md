# The Last Dance (HackTheBox Writeup)

- **Source URL:** https://medium.com/@krishgera1/the-last-dance-hackthebox-writeup-ab0ffda6264f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240928094025/https://medium.com/@krishgera1/the-last-dance-hackthebox-writeup-ab0ffda6264f
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5988 (id 5988)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The Last Dance (HackTheBox Writeup)

In this writeup, I will be providing a comprehensive walkthrough on solving the challenge “The Last Dance” on HackTheBox. At the time of the publishing of this article, the challenge is “Active”.

*Please note, I will NOT be providing the flag here, but I will provide the script I wrote to get the flag.*

On downloading both the files, extract them anywhere you’d like, make sure both files are in the same folder.

In this challenge, we are given a Python script (source.py) and an output file containing a nonce, an encrypted message, and an encrypted flag. The challenge uses the “***ChaCha20***” cipher, which is a symmetric stream cipher that combines speed with security.

Upon inspection of the “out.txt” file, this is what we get:

And the code of “source.py” file:

Upon analysis of the source.py file, the script encrypts a known plaintext and the flag using the ChaCha20 cipher with a randomly generated key and nonce. The critical takeway is that both the known message and the flag are encrypted using the same key and nonce, a practice generally avoided in cryptographic protocols due to vulnerabilities it introduces.

**Lets exploit it!**

The reuse of the key and nonce for encrypting multiple pieces of data is the main vulnerability exploited in this challenge. ChaCha20, like other stream ciphers, generates a keystream based on the key and nonce provided. The encryption is performed by XORing the plaintext with this keystream. If the key and nonce are reused, the same keystream is generated, which can lead to security breaches.

Our first step on exploiting the vulnerability to get the flag, is to understand what we are dealing with here. Cryptography is Mathematical, we have gone from Caesar Cipher used by Julius Caesar in around 58 BC to AES 256-bit encryption in 2024 (at the time of this article, the strongest encryption out there).

**Solution Approach**

1. Extract the KeyStream:
Since the known plaintext and ciphertext are available, we can derive the keystream used during encryption by XORing them together. The equation for this step is:***Keystream*** = ***Known Plaintext*** ⊕ ***Ciphertext***
2. Decrypt the flag:
With the keystream known, decrypting the flag is straightforward. We apply the XOR operation between the encrypted flag and the derived keystream:***Decrypted Flag*** = ***Encrypted Flag*** ⊕ ***Keystream***

My script for decrypting the flag:

Use either nano or vim, copy paste the below code, paste it in your text editor, and save the file with any name, just make sure to add the “***.py***” extension

```
def hex_xor(hex1, hex2):
    min_length = min(len(hex1), len(hex2))
    bytes1 = bytes.fromhex(hex1[:min_length])
    bytes2 = bytes.fromhex(hex2[:min_length])
    xor_result = ''.join(f"{b1 ^ b2:02x}" for b1, b2 in zip(bytes1, bytes2))
    return xor_result
known_plaintext = b"Our counter agencies have intercepted your messages and a lot of your agent's identities have been exposed. In a matter of days all of them will be captured"
known_hex = known_plaintext.hex()
encrypted_message = "7aa34395a258f5893e3db1822139b8c1f04cfab9d757b9b9cca57e1df33d093f07c7f06e06bb6293676f9060a838ea138b6bc9f20b08afeb73120506e2ce7b9b9dcd9e4a421584cfaba2481132dfbdf4216e98e3facec9ba199ca3a97641e9ca9782868d0222a1d7c0d3119b867edaf2e72e2a6f7d344df39a14edc39cb6f960944ddac2aaef324827c36cba67dcb76b22119b43881a3f1262752990"
encrypted_message_part = encrypted_message[:len(known_hex)]
keystream = hex_xor(known_hex, encrypted_message_part)
print("Keystream:", keystream)
encrypted_flag = "7d8273ceb459e4d4386df4e32e1aecc1aa7aaafda50cb982f6c62623cf6b29693d86b15457aa76ac7e2eef6cf814ae3a8d39c7"
decrypted_flag_hex = hex_xor(keystream, encrypted_flag)
try:
    
    decrypted_flag = bytes.fromhex(decrypted_flag_hex).decode('utf-8')
    print("Decrypted Flag:", decrypted_flag)
except Exception as e:
    print("Error decoding the flag:", str(e))
    print("Decrypted Flag Hex:", decrypted_flag_hex)
```
It doesn’t matter if this file is in the same directory as the “out.txt” and “source.py” file. Those files were just there to make us understand the challenge, the real challenge was coding our own script to decrypt the flag.

On running the python script, you will get the flag

**Conclusion and My Thoughts**

This challenge highlights the importance of not reusing a nonce and key pair in cryptographic protocols. By understanding and exploiting this vulnerability, we decrypted the flag successfully. To fix such vulnerabilities, one should use strong, random keys (CSPRNG’s) and the keys should be regularly rotated to limit the amount of encrypted data under a single key.

All in all, a decent challenge and very fun to solve.

*Contact me:*

*Personal Website*

Email: krishgera@outlook.com*GithubLinkedIn*
