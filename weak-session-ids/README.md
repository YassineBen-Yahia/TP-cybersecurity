# DVWA - Weak Session IDs

## Description

**Vulnerability:** Predictable / Weak Session Identifiers
**Impact:** The `dvwaSession` cookie is generated with predictable logic. If an attacker can predict or guess a valid value, they can hijack another user's session.

Full vulnerable source for each level is in [`./source/`](./source/). *(Code-only writeup — no screenshots.)*

---

## LOW Security Level

The session ID is a simple **incrementing integer** ([`source/low.php`](./source/low.php)):

```php
$_SESSION['last_session_id']++;
$cookie_value = $_SESSION['last_session_id'];
setcookie("dvwaSession", $cookie_value);
```

Values are `1, 2, 3, ...` — trivially predictable. An attacker who sees one cookie knows every other valid session ID.

---

## MEDIUM Security Level

The ID is the **Unix timestamp** at generation time ([`source/medium.php`](./source/medium.php)):

```php
$cookie_value = time();
setcookie("dvwaSession", $cookie_value);
```

`time()` is low-entropy and guessable: an attacker who knows roughly *when* a session was created can brute-force the small window of possible timestamps.

---

## HIGH Security Level

The ID is `md5()` of the incrementing counter ([`source/high.php`](./source/high.php)):

```php
$_SESSION['last_session_id_high']++;
$cookie_value = md5($_SESSION['last_session_id_high']);
setcookie("dvwaSession", $cookie_value, time()+3600, "/vulnerabilities/weak_id/", ...);
```

Hashing *looks* stronger, but the input is still the predictable sequence `1, 2, 3, ...`. So the valid IDs are just `md5("1"), md5("2"), ...` — an attacker precomputes them all. Hashing a predictable value adds no real entropy.

---

## Mitigation

- Generate session IDs from a **CSPRNG** with ≥128 bits of entropy (PHP's native session handler, `random_bytes()`).
- Set cookies `HttpOnly; Secure; SameSite`, rotate IDs on privilege change, and expire them server-side.

## Resources

- https://owasp.org/www-community/attacks/Session_hijacking_attack
- https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
