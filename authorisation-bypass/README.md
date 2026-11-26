# DVWA - Authorisation Bypass

## Description

**Vulnerability:** Broken Access Control / Insecure Direct Object Reference (IDOR)
**Impact:** Access-control checks are applied inconsistently. A page may guard its *view*, while the underlying data/action endpoints it calls are left unprotected — so a low-privileged user reaches admin-only data or actions directly.

Full vulnerable source for each level is in [`./source/`](./source/). *(Code-only writeup — no screenshots.)* The real logic is in the companion endpoints `get_user_data.php` and `change_user_details.php`.

---

## LOW Security Level

There is effectively no check on the data endpoint ([`source/low.php`](./source/low.php)):

```php
/* Nothing to see here ... have a look at the dvwaHtmlEcho function */
```

A non-admin user (e.g. `gordonb`) can request the admin-only user-data endpoint directly and it returns the data — classic missing authorisation / IDOR. Enumerate other users by changing the `id`.

---

## MEDIUM Security Level

The **main page** checks the role, but the **action endpoint does not** ([`source/medium.php`](./source/medium.php)):

```php
if (dvwaCurrentUser() != "admin") {
    print "Unauthorised"; http_response_code(403); exit;
}
```

This guards only the page you *see*. The sibling `change_user_details.php` performs the privileged update **without** repeating the check, so posting straight to it as a normal user still changes another user's details. Authorisation must be enforced on every endpoint, not just the UI page.

---

## HIGH Security Level

The guard remains on the view page, and the hint narrows the gap to `change_user_details.php` ([`source/high.php`](./source/high.php)):

```php
if (dvwaCurrentUser() != "admin") {
    print "Unauthorised"; http_response_code(403); exit;
}
```

The remaining weakness is the same shape: find the state-changing endpoint that trusts request parameters (the target user id / fields) rather than re-verifying the caller's identity and ownership server-side, and invoke it directly.

---

## Mitigation

- Enforce authorisation **on every request and every endpoint** (page *and* API), server-side.
- Check both authentication *and* object ownership (don't trust a client-supplied `id`).
- Default-deny; centralise access control rather than scattering per-page checks.

## Resources

- https://owasp.org/Top10/A01_2021-Broken_Access_Control/
- https://owasp.org/www-community/attacks/Insecure_Direct_Object_Reference
- https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
