# DVWA - Cryptography

## Description

**Vulnerability:** Weak / Misused Cryptography
**Impact:** The application protects secrets (messages, session tokens) with broken primitives or poor key handling — XOR with a reused key, AES in **ECB** mode, and forgeable tokens — all of which an attacker can defeat without the key.

Full vulnerable source for each level is in [`./source/`](./source/). *(Code-only writeup — no screenshots.)*

---

## LOW Security Level — XOR with a repeating key

Messages are "encrypted" by XOR against a fixed, short, reused key, then base64-encoded ([`source/low.php`](./source/low.php)):

```php
function xor_this($cleartext, $key) { /* XOR each byte, key repeats */ }
$key = "wachtwoord";
$encoded = base64_encode(xor_this($message, $key));
```

A repeating-key XOR is trivially broken: with any known/guessable plaintext you recover the key by `plaintext XOR ciphertext`, then decrypt everything. The intercepted token on the page decodes to the login password (`Olifant`). XOR is **encoding, not encryption**.

---

## MEDIUM Security Level — AES-128-ECB token forgery

Session tokens are JSON encrypted with **AES-128-ECB** ([`source/medium.php`](./source/medium.php)):

```php
openssl_decrypt($ciphertext, 'aes-128-ecb', $key, OPENSSL_PKCS1_PADDING);
// token = {"user":"...","ex":...,"level":"user","bio":"..."}
// goal: log in as user "sweep" with level "admin"
```

ECB encrypts each 16-byte block independently and deterministically — **identical plaintext blocks → identical ciphertext blocks**. Given several captured tokens whose JSON differs only in parts, you can **cut and paste ciphertext blocks** between tokens (a block-shuffling / copy-paste attack) to assemble a token that decrypts to `user=sweep, level=admin` with a valid expiry — no key needed. (DVWA ships `ecb_attack.php` / `download_ecb_attack.php` as helpers.)

---

## HIGH Security Level — forgeable custom token scheme

The token is produced and checked by a custom library and validated via a `fetch()` to `check_token_high.php` ([`source/high.php`](./source/high.php), `token_library_high.php`):

```php
require ("token_library_high.php");
$token_data = create_token();      // client receives a token to tamper with
// posts JSON body to source/check_token_high.php for validation
```

The challenge is to decrypt the stolen token, understand the (weak) construction, and **mint a new token that elevates you to administrator**. As with medium, the flaw is a cryptographic token that is malleable / forgeable because it lacks authenticated encryption.

---

## Mitigation

- Use **authenticated encryption** (AES-GCM or libsodium `crypto_secretbox`), never ECB, never home-grown XOR.
- Sign tokens (HMAC / JWT with a strong secret) so they cannot be tampered with; bind them to the session and an expiry that is checked.
- Manage keys properly (random, secret, rotated); don't hard-code them in source.

## Resources

- https://owasp.org/Top10/A02_2021-Cryptographic_Failures/
- https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
- https://en.wikipedia.org/wiki/Block_cipher_mode_of_operation#Electronic_codebook_(ECB)
