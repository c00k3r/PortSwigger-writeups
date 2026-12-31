# Information Disclosure: Source Code Disclosure via Backup Files

## Platform
PortSwigger Web Security Academy

## Difficulty
Apprentice

## Vulnerability Category
Information Disclosure (CWE-530)

## Lab Objective
Find a backup file left accessible in production and extract the hard-coded database password from the leaked source code.

## Vulnerability Overview
Editors and deploy scripts often leave `.bak`/`~` copies of source files behind. If the webroot isn't cleaned before deployment, these backup files are served as plain text (since the server doesn't recognize their extension as executable), handing an attacker the exact same source code a developer sees — including any hard-coded secrets.

## Exploitation

**Step 1:** Check `robots.txt` — it discloses a disallowed `/backup/` path.

```
GET /robots.txt
```

**Step 2:** Browse to `/backup/` — directory listing is enabled, revealing `ProductTemplate.java.bak`.

**Step 3:** Request the file directly:

```
GET /backup/ProductTemplate.java.bak
```

Since `.bak` isn't a recognized executable extension, the server returns the raw Java source as plain text instead of running it.

**Step 4:** Read the source — it contains a hard-coded Postgres connection string with a plaintext password.

**Step 5:** Submit the extracted password to solve the lab.

**Why it works:** The server only executes files it recognizes by extension (`.java` wouldn't even apply here — `.bak` never executes at all); anything else in a web-accessible directory is served verbatim. Combined with directory listing being enabled and a secret hard-coded instead of pulled from a vault/env var, three separate small mistakes stack into full credential disclosure.

## Impact
- Direct credential leakage (DB password here; API keys/tokens equally common in the wild)
- Full source code exposure aids further attacks (logic flaws, other hard-coded secrets, internal endpoints)

## Remediation
- Never deploy backup/editor artifacts (`.bak`, `~`, `.swp`, `.old`) to production — exclude via build pipeline, not manual discipline
- Disable directory listing
- Never hard-code secrets — use environment variables or a secrets manager
- Check `robots.txt` entries for anything that shouldn't be guessable — it's a roadmap, not a lock

## Key Takeaways
- `robots.txt` is reconnaissance gold, not a security control
- A server refusing to execute a file (unknown extension) means it serves it raw — "won't execute" ≠ "safe"

## Tools Used
- Burp Suite, Web browser

## Disclaimer
Educational lab writeup — only test systems you own or have permission to assess.