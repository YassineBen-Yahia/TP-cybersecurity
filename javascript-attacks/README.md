# DVWA - JavaScript Attacks

## Description

**Vulnerability:** Trusting Client-Side Logic
**Impact:** Security logic enforced only in the browser (token generation, obfuscated validators) can be read, reverse-engineered and replicated by the attacker, because the client fully controls its own runtime.

Full vulnerable source for each level is in [`./source/`](./source/) (the actual logic lives in the companion `.js` files). *(Code-only writeup — no screenshots.)*

The challenge: submit the phrase `success` with the correct `token` the page computes client-side.

---

## LOW Security Level

The token algorithm is right there in the page ([`source/low.php`](./source/low.php)):

```js
function generate_token() {
    var phrase = document.getElementById("phrase").value;
    document.getElementById("token").value = md5(rot13(phrase));
}
```

The token is `md5(rot13(phrase))`. Just compute it yourself for the required phrase. In the browser console:

```js
document.getElementById('phrase').value='success';
generate_token();
// then submit
```

---

## MEDIUM Security Level

The logic is moved to an external `medium.js` ([`source/medium.php`](./source/medium.php) loads it). It builds the token by string-reversing `"XX" + phrase + "XX"` style logic. Being external changes nothing — open `medium.js`, read it, and reproduce. You can also call the page's own function from the console or craft the field directly.

---

## HIGH Security Level

`high.js` is **heavily obfuscated** (packed), but the repo even ships `high_unobfuscated.js` ([`source/high.php`](./source/high.php) loads `high.js`). Obfuscation is not security: deobfuscate (or set a breakpoint and read the value the script writes into the `token` field at runtime), then submit the captured token. The browser always sees the plaintext eventually.

---

## Mitigation

- Treat **all** client-side values as untrusted; enforce every security decision **server-side**.
- Obfuscation/minification is an anti-reverse-engineering speed bump, never an access control.

## Resources

- https://owasp.org/www-project-top-ten/
- https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
