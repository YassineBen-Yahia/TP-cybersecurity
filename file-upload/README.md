# DVWA - File Upload

## Description

**Vulnerability:** Unrestricted File Upload → Remote Code Execution
**Impact:** The application saves attacker-uploaded files into the web root without properly validating type or content. Uploading a `.php` file and browsing to it executes attacker code on the server.

Full vulnerable source for each level is in [`./source/`](./source/).

> **Safe proof payload.** These demos upload a *harmless* PHP file that only prints `PHP-EXEC-PROOF-42` (a computed value). That is enough to prove the server executes attacker-supplied PHP — the actual vulnerability — without being a usable web shell. A real attacker would upload `<?php system($_GET['c']); ?>`; do not do that outside an isolated lab.

---

## LOW Security Level

No validation at all — the file is moved into `hackable/uploads/` as-is ([`source/low.php`](./source/low.php)):

```php
$target_path  = DVWA_WEB_PAGE_TO_ROOT . "hackable/uploads/";
$target_path .= basename( $_FILES[ 'uploaded' ][ 'name' ] );
move_uploaded_file( $_FILES['uploaded']['tmp_name'], $target_path );
```

Upload `proof.php` directly:

![proof.php accepted at low level](./screenshots/low.png)

Then browse to the uploaded file — the PHP executes server-side (code execution achieved):

![Uploaded PHP runs on the server](./screenshots/low-rce.png)

---

## MEDIUM Security Level

The code checks the client-supplied MIME type ([`source/medium.php`](./source/medium.php)):

```php
if( ( $uploaded_type == "image/jpeg" || $uploaded_type == "image/png" ) &&
    ( $uploaded_size < 100000 ) ) { ... }
```

`$_FILES[...]['type']` comes from the request and is fully attacker-controlled. Send the PHP file but set the `Content-Type` header to `image/jpeg`:

![PHP upload accepted by spoofing the MIME type](./screenshots/medium.png)

---

## HIGH Security Level

Now the **extension** is checked and `getimagesize()` must succeed ([`source/high.php`](./source/high.php)):

```php
$uploaded_ext = substr( $uploaded_name, strrpos( $uploaded_name, '.' ) + 1);
if( ( strtolower($uploaded_ext) == "jpg" || ... == "png" ) &&
    ( $uploaded_size < 100000 ) && getimagesize( $uploaded_tmp ) ) { ... }
```

A file must end in `.jpg/.jpeg/.png` **and** contain a valid image header. We build a polyglot: a real `GIF`/image header followed by PHP code, named `proof.php.jpg`:

![Image-polyglot upload at high level](./screenshots/high.png)

Pure file-upload at high level stops here — the saved `.jpg` is not executed as PHP by Apache. To gain execution it must be **chained** with another flaw (e.g. the Local File Inclusion module, which can `include()` the uploaded image and run its embedded PHP). That chaining is out of scope for this single-module writeup but is the standard real-world technique.

---

## Mitigation

- Validate file content server-side (magic bytes), not the client-supplied MIME or extension.
- Store uploads **outside the web root** or on storage that never executes code; rename to a random server-generated name.
- Disable script execution in the upload directory (`php_admin_flag engine off`).

## Resources

- https://owasp.org/www-community/vulnerabilities/Unrestricted_File_Upload
- https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
- https://portswigger.net/web-security/file-upload
