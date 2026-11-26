# DVWA - Brute Force

## Description

**Vulnerability:** Brute-Force / Credential Guessing on the login form
**Impact:** The login endpoint has no rate-limiting or lockout, so an attacker can automate password guessing until the admin credentials are found.

Full vulnerable source for each level is in [`./source/`](./source/).

The capture script loops a small wordlist (`letmein, admin, 123456, root, password`) against `admin` and stops on the success string *"Welcome to the password protected area"*.

---

## LOW Security Level

Credentials are checked with no throttling, no lockout, no token ([`source/low.php`](./source/low.php)):

```php
$user = $_GET[ 'username' ];
$pass = md5( $_GET[ 'password' ] );
$query = "SELECT * FROM `users` WHERE user = '$user' AND password = '$pass';";
```

Requests can be fired as fast as the network allows (GET parameters):

```
/vulnerabilities/brute/?username=admin&password=FUZZ&Login=Login
```

Result — `admin:password` found:

![Admin password cracked at low level](./screenshots/low.png)

---

## MEDIUM Security Level

Input is escaped and a `sleep(2)` is added on failure ([`source/medium.php`](./source/medium.php)):

```php
else { sleep( 2 ); $html .= "Username and/or password incorrect."; }
```

This only *slows* an attack; it does not stop it. The same loop still succeeds, just more slowly:

![Admin password cracked at medium level despite the delay](./screenshots/medium.png)

---

## HIGH Security Level

An Anti-CSRF `user_token` is required on every attempt and the failure delay is randomised ([`source/high.php`](./source/high.php)):

```php
checkToken( $_REQUEST[ 'user_token' ], $_SESSION[ 'session_token' ], 'index.php' );
...
else { sleep( rand( 0, 3 ) ); ... }
generateSessionToken();
```

The token changes each response, so a naive replay fails. The bypass: scrape the fresh `user_token` from the page **before each attempt**, then submit it with the guess (the script does exactly this). The token adds friction but provides no real brute-force protection:

![Token-aware brute force still cracks the password at high level](./screenshots/high.png)

---

## Mitigation

- Enforce **account lockout / exponential backoff** and IP-based rate limiting.
- Require **MFA** and monitor for credential-stuffing patterns.
- Use strong, slow password hashing (bcrypt/argon2) — not `md5()`.
- CAPTCHA on repeated failures. (Anti-CSRF tokens protect against CSRF, *not* brute force — as shown.)

## Resources

- https://owasp.org/www-community/attacks/Brute_force_attack
- https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html
