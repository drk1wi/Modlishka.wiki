# FAQ

### 1. What does "Modlishka" mean?

It's the English pronunciation of the Polish word "modliszka", which means mantis.

### 2. Is 2FA broken? How can I protect myself?

2FA isn't broken. This is ultimately about social engineering awareness. Attacks can come via email, phone, mail, or face-to-face contact.

If you don't want to constantly verify domain names or worry about URL spoofing vulnerabilities, consider using FIDO2/WebAuthn security keys which are resistant to phishing attacks.

### 3. Some websites don't work properly. What should I do?

You may need to configure the proxy to handle:
- Non-trivial FQDNs
- Obfuscated JavaScript
- Dynamic HTML security attributes (like `integrity`)

Useful parameters:

| Parameter | Purpose |
|-----------|---------|
| `-rules` | String pattern replacements |
| `-targetRes` | Additional subdomains to proxy |
| `-ignoreTranslateDomains` | Domains to never translate |
| `-pathHostRules` | Path-based domain routing |

See [How to Use](https://github.com/drk1wi/Modlishka/wiki/How-to-use) for details.

### 4. I get "x509: serial number must be positive" error

This was a bug in older versions. Update to the latest version:

```bash
go install github.com/drk1wi/Modlishka@latest
```

### 5. I get "address already in use" error

Another service is using port 80 or 443. Either:
- Stop the conflicting service
- Use different ports with `-listeningPortHTTP` and `-listeningPortHTTPS`
