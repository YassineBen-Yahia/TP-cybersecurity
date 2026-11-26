# DVWA - Command Injection

## Description

**Vulnerability:** OS Command Injection
**Impact:** User input is concatenated into a shell command, allowing an attacker to run arbitrary operating-system commands as the web-server user.

Full vulnerable source for each level is in [`./source/`](./source/).

---

## LOW Security Level

The `ip` field is passed straight into `shell_exec()` with no filtering ([`source/low.php`](./source/low.php)):

```php
$target = $_REQUEST[ 'ip' ];
$cmd = shell_exec( 'ping  -c 4 ' . $target );
```

Any shell metacharacter chains extra commands. `;` terminates the `ping` and starts a new command:

```
127.0.0.1; whoami; uname -a
```

Result — the output of `whoami` and `uname -a` is returned after the ping:

![Chained commands executed via the ip field](./screenshots/low.png)

---

## MEDIUM Security Level

A blacklist strips `&&` and `;` ([`source/medium.php`](./source/medium.php)):

```php
$substitutions = array( '&&' => '', ';' => '' );
$target = str_replace( array_keys( $substitutions ), $substitutions, $target );
```

The blacklist is incomplete — the pipe `|` is not filtered, so we pipe the ping output into our command:

```
127.0.0.1 | whoami
```

Result:

![Pipe-based command injection bypassing the blacklist](./screenshots/medium.png)

---

## HIGH Security Level

A larger blacklist is applied ([`source/high.php`](./source/high.php)):

```php
$substitutions = array(
    '||' => '', '&' => '', ';' => '', '| ' => '', '-' => '',
    '$'  => '', '(' => '', ')' => '', '`' => '',
);
```

Look closely: it blacklists `'| '` — a pipe **followed by a space** — but not a bare `|`. Removing the space slips straight through:

```
127.0.0.1|whoami
```

Result:

![Bare-pipe payload bypassing the high-level blacklist](./screenshots/high.png)

---

## Mitigation

- Never build shell commands from user input. Use language-native APIs instead of shelling out.
- If a command must be called, use `escapeshellarg()`/`escapeshellcmd()` and a strict **allow-list** (e.g. validate the input is a valid IP address).
- Blacklisting characters is fragile — the high level proves why.

## Resources

- https://owasp.org/www-community/attacks/Command_Injection
- https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html
- https://portswigger.net/web-security/os-command-injection
