# DVWA - Cross-Site Request Forgery (CSRF)

## Description

**Vulnerability:** Cross-Site Request Forgery
**Impact:** A state-changing action (here, *change password*) can be triggered by a forged cross-site request. If a logged-in victim loads an attacker's page, their password is silently changed to one the attacker knows — full account takeover.

Full vulnerable source for each level is in [`./source/`](./source/).

> The capture script sets the new password back to `password` so the lab stays usable.

---

## LOW Security Level

The password change is a simple GET with **no anti-CSRF token** and no origin check ([`source/low.php`](./source/low.php)):

```php
$pass_new  = $_GET[ 'password_new' ];
$pass_conf = $_GET[ 'password_conf' ];
if( $pass_new == $pass_conf ) { /* UPDATE users SET password ... */ }
```

The entire action fits in a single URL, so any page can fire it (an `<img>` tag, an auto-submitting form, a link):

```
/vulnerabilities/csrf/?password_new=hacked&password_conf=hacked&Change=Change
```

A malicious page a victim visits could simply contain:

```html
<img src="http://TARGET/vulnerabilities/csrf/?password_new=hacked&password_conf=hacked&Change=Change">
```

Result — the password change is accepted with no token:

![Password changed via a tokenless GET at low level](./screenshots/low.png)

---

## MEDIUM Security Level

A weak origin check compares the `Referer` header against the server name ([`source/medium.php`](./source/medium.php)):

```php
if( stripos( $_SERVER[ 'HTTP_REFERER' ], $_SERVER[ 'SERVER_NAME' ] ) !== false ) { ... }
```

`stripos` only checks that the server name appears **somewhere** in the Referer. An attacker page hosted at a URL/path containing the target's hostname (e.g. `http://evil/127.0.0.1.html`), or any situation where the Referer can be influenced, satisfies the check. It is also absent entirely in some clients. Same-site here, the change still goes through:

![Password change accepted under the weak Referer check](./screenshots/medium.png)

---

## HIGH Security Level

The action now requires a valid Anti-CSRF `user_token` tied to the session ([`source/high.php`](./source/high.php)):

```php
checkToken( $token, $_SESSION[ 'session_token' ], 'index.php' );
```

A cross-site attacker cannot read this token (same-origin policy), so a blind forged request fails — this is the correct fix. It can only be driven when the token is known, e.g. by first chaining an **XSS** on the same origin to read the token, then submitting the change. On its own, high-level CSRF is properly mitigated:

![High level requires a valid anti-CSRF token](./screenshots/high.png)

---

## Mitigation

- Use a **per-session (or per-request) anti-CSRF token** on every state-changing request — the high level is the model.
- Set cookies `SameSite=Strict/Lax`.
- Require re-authentication for sensitive actions (e.g. ask for the current password before changing it).
- Do not rely on `Referer` checks (medium level shows why).

## Resources

- https://owasp.org/www-community/attacks/csrf
- https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html
- https://portswigger.net/web-security/csrf
