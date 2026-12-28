# Authentication Vulnerabilities — Security Overview

**Platform** · PortSwigger Web Security Academy  
**Coverage** · 12 lab writeups covering password-based login, multi-factor authentication, persistent login, and password recovery

Authentication is a workflow that spans several requests. The application establishes an identity, verifies the required factors, and issues a session. Features such as password reset and **Stay logged in** can also restore access. Each path needs to establish which account is in scope, what proof the caller supplied, and when that proof is sufficient to grant access.

## Authentication, Authorization, and Session State

| Control | Question it answers | Example |
| --- | --- | --- |
| Authentication | Who has proved their identity? | The server verifies a password and the required second factor. |
| Session management | What authentication state carries forward? | A session awaiting MFA can access the verification flow. A fully verified session can access protected pages. |
| Authorization | What can this identity do? | The server checks that the signed-in user can access or modify the requested account. |

These distinctions matter when reading Burp captures. A cookie can represent a signed-out, partially authenticated, or fully authenticated session. A redirect shows where the browser was sent. The protected response shows which account the server actually allowed the session to access.

## What the Labs Demonstrated

| Area | Failure demonstrated | Security property to verify |
| --- | --- | --- |
| **Username enumeration** | Error wording, trailing punctuation or whitespace, response latency, and lockout messages reveal whether an account exists. | Equivalent failures should provide no reliable signal about account existence, including after throttling begins. |
| **Brute-force protection** | An IP-wide counter can lose failure history across accounts. An account-specific lockout response can disclose which identifiers are registered. | Review what the limiter counts, when it resets, and what it reveals to unauthenticated callers. |
| **Multi-factor authentication** | A protected route accepts a session awaiting 2FA, or the second factor verifies a different account from the one that passed the first. | Both factors must pass for the same account and login attempt before the session gains full access. |
| **Persistent login** | A reusable browser cookie contains predictable, password-derived material. Stored XSS can expose that material when the cookie is script-readable. | Issue opaque credentials independently of passwords, protect them from script access, and support expiration and revocation. |
| **Password recovery** | The final password write lacks valid recovery proof, or untrusted host metadata changes the destination of an emailed reset link. | Bind reset proof to the intended account. Protect both token validation and delivery to the configured origin. |
| **Password change** | A rejected change reveals the result of the current-password check, and weak account binding exposes that signal across accounts. | Derive the account from the authenticated session and apply attempt limits to every path that verifies passwords. |

## Reading the Evidence

**Account existence and credential validity are separate findings.** The enumeration labs disclose whether an identifier belongs to a registered account. The password-change lab discloses whether a password check passed. Evidence of either leak is different from evidence of successful authentication. Record the protected page and returned account identity separately.

**Some flaws only appear after a state transition.** One failed response can look identical across accounts while a later lockout response reveals a difference. Similarly, viewing the MFA prompt establishes that the browser entered the verification flow. Checking what a pending session can access establishes whether the server enforces that flow.

**Recovery and persistent login are authentication paths.** The reset handler can replace a password, and a persistent cookie can restore a session. Review both with the same care as the login endpoint. For reset poisoning, the email itself is evidence of the generated destination. For a persistent cookie, distinguish evidence of issuance, evidence of what the token contains, and evidence that the server accepted it.

## Assessment Methodology

1. **Capture a legitimate baseline.** Use **Burp Suite → Proxy → HTTP history** to record a normal login, MFA completion, password reset, or password change for a test account. Identify the requests that create or promote the session.
2. **Compare equivalent failures.** With controlled test accounts, record the status, body, redirects, and elapsed time. Compare raw text when punctuation or whitespace matters. For timing, look for a repeatable difference across samples and separate ordinary failures from throttle responses.
3. **Trace account identity across requests.** Record which account started the operation, which account the verification or recovery proof belongs to, and which account the server eventually accesses or changes.
4. **Verify the resulting state.** Confirm access using account-specific content on a protected page. For credential changes, confirm whether the new credential took effect on the intended test account.
5. **Preserve publishable evidence.** Redact passwords, verification codes, reset links, and cookie values. Keep the parts that explain the finding, such as the differing error text, cookie attributes, redirect destination, or session state.

## Remediation Priorities

- **Standardize observable login failures.** Use consistent error responses for unknown accounts and incorrect passwords. Review timing and throttle behavior separately because identical wording can still conceal different server-side behavior.
- **Apply attempt limits wherever passwords are checked.** Protect login, password change, and reauthentication. Keep failure state for one account independent of successful activity on another.
- **Enforce MFA at protected resources.** Restrict pending sessions, bind challenges to the account and login attempt, and grant full access only after both factors pass.
- **Generate persistent credentials independently of passwords.** Use cryptographically random tokens with expiration, rotation, and revocation. Fix unsafe content rendering separately from cookie protections.
- **Protect password recovery from issuance through redemption.** Generate links from a configured HTTPS origin, validate account-bound tokens at the final write, and consume each token atomically when the password changes.

## Lab Writeups

| Lab | Difficulty | Main takeaway |
| --- | --- | --- |
| [01 · Username enumeration via different responses](lab-01-username-enumeration-via-different-responses.md) | Apprentice | Distinct login errors reveal which accounts exist. |
| [02 · Username enumeration via subtly different responses](lab-02-username-enumeration-via-subtly-different-responses.md) | Practitioner | A single character can disclose account existence. |
| [03 · Username enumeration via response timing](lab-03-username-enumeration-via-response-timing.md) | Practitioner | Similar responses can take measurably different amounts of time. |
| [04 · Broken brute-force protection, IP block](lab-04-broken-brute-force-protection-ip-block.md) | Practitioner | A successful login should not clear unrelated accounts’ failure history. |
| [05 · Username enumeration via account lock](lab-05-username-enumeration-via-account-lock.md) | Practitioner | A lockout warning can disclose account existence after repeated failures. |
| [06 · 2FA simple bypass](lab-06-2fa-simple-bypass.md) | Apprentice | Protected routes must check whether the session completed 2FA. |
| [07 · 2FA broken logic](lab-07-2fa-broken-logic.md) | Practitioner | Both factors must verify the same identity in the same login attempt. |
| [08 · Brute-forcing a stay-logged-in cookie](lab-08-brute-forcing-a-stay-logged-in-cookie.md) | Practitioner | Persistent login tokens should be unpredictable and independent of passwords. |
| [09 · Offline password cracking](lab-09-offline-password-cracking.md) | Practitioner | Exposing password-derived material puts the underlying password at risk beyond the login endpoint. |
| [10 · Password reset broken logic](lab-10-password-reset-broken-logic.md) | Apprentice | The final password write must validate recovery proof for the account it modifies. |
| [11 · Password reset poisoning via middleware](lab-11-password-reset-poisoning-via-middleware.md) | Practitioner | A valid reset token can leak if the application generates a link to an untrusted origin. |
| [12 · Password brute-force via password change](lab-12-password-brute-force-via-password-change.md) | Practitioner | A rejected password change can still disclose whether the current password was correct. |

## References

- [PortSwigger Web Security Academy — Authentication vulnerabilities](https://portswigger.net/web-security/authentication)
- [PortSwigger Web Security Academy — Vulnerabilities in password-based login](https://portswigger.net/web-security/authentication/password-based)
- [PortSwigger Web Security Academy — Vulnerabilities in multi-factor authentication](https://portswigger.net/web-security/authentication/multi-factor)
- [PortSwigger Web Security Academy — Vulnerabilities in other authentication mechanisms](https://portswigger.net/web-security/authentication/other-mechanisms)