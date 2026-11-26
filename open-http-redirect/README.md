# DVWA - Open HTTP Redirect

## Description

**Vulnerability:** Open Redirect (Unvalidated Redirect / Forward)
**Impact:** The app redirects to a user-supplied URL without validating the destination. Attackers abuse the trusted domain in phishing links (the victim sees the real site, then gets bounced to an attacker page).

Full vulnerable source for each level is in [`./source/`](./source/). *(Code-only writeup — no screenshots.)*

---

## LOW Security Level

The `redirect` parameter is passed straight to `Location:` ([`source/low.php`](./source/low.php)):

```php
if (array_key_exists ("redirect", $_GET) && $_GET['redirect'] != "") {
    header ("location: " . $_GET['redirect']);
    exit;
}
```

Any absolute URL works:

```
?redirect=https://evil.example/phish
```

---

## MEDIUM Security Level

A blacklist blocks absolute `http://` / `https://` prefixes ([`source/medium.php`](./source/medium.php)):

```php
if (preg_match ("/http:\/\/|https:\/\//i", $_GET['redirect'])) {
    http_response_code (500); /* Absolute URLs not allowed */ exit;
}
```

Bypass with a **scheme-relative** URL — browsers treat `//host` as an absolute redirect, and it contains no `http://`:

```
?redirect=//evil.example/phish
```

(`\evil.example` or whitespace/encoding tricks can also slip past the regex.)

---

## HIGH Security Level

The target must contain the substring `info.php` ([`source/high.php`](./source/high.php)):

```php
if (strpos($_GET['redirect'], "info.php") !== false) {
    header ("location: " . $_GET['redirect']);
    exit;
}
```

`strpos` only checks the substring appears *somewhere*. Put `info.php` in your own URL to satisfy it:

```
?redirect=https://evil.example/info.php
?redirect=//evil.example/info.php
```

---

## Mitigation

- Redirect only to an **allow-list** of known-good paths, or use indirection (map an id → internal URL).
- If external redirects are required, validate the full parsed host against an allow-list — never a substring/prefix check.
- Show an interstitial warning for off-site redirects.

## Resources

- https://owasp.org/www-community/attacks/Unvalidated_Redirects_and_Forwards_Cheat_Sheet
- https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html
- https://cwe.mitre.org/data/definitions/601.html
