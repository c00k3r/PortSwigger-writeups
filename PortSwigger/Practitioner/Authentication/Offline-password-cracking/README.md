# Offline password cracking

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Authentication vulnerabilities / Insecure persistent login / Stored cross-site scripting (XSS)

## Lab Objective

Demonstrate that exposing a password-derived value in a persistent login cookie can compromise the underlying password. The lab’s success condition is to sign in as the simulated user `carlos` and delete the account from **My account**.

## Vulnerability Overview

The **Stay logged in** feature issues a cookie containing the username and an MD5 digest derived from the account password. Base64 wraps those fields for transport. It provides no confidentiality, and the password-derived value remains available to anyone who obtains the cookie.

The blog comment feature also contains stored XSS. A comment persists on the server and is rendered when another user visits the post. In this lab, script running in the blog’s origin can access the persistent cookie because the cookie is readable by browser scripts.

Together, these weaknesses expose password-verification material outside the application. Login throttling limits requests that reach the server. It has no visibility into offline checks against a value that has already left the application.

## Methodology

1. **Identify the persistent credential.** Capture an ordinary sign-in for the supplied test account in **Burp Suite → Proxy → HTTP history**. Identify which cookie belongs to the stay-logged-in feature and review its attributes separately from those of the ordinary session cookie.
2. **Document what the cookie exposes.** Record that the persistent credential contains account information and password-derived material. Keep the actual cookie and digest out of published captures.
3. **Review the comment-rendering boundary.** Trace how stored comment text reaches the rendered page. The application should display comments as data and prevent them from gaining script execution in the application’s origin.
4. **Separate the stages of impact.** Script execution establishes the XSS finding. Access to credential material establishes exposure. A successful sign-in and account deletion establish the lab’s final outcome.

## Exploitation Steps

PortSwigger’s scenario links a stored comment to credential exposure in another user’s browser. When the comment executes as script, it can access the persistent cookie. Because the cookie contains a password-derived digest, the exposure extends beyond the browser’s persistent login state. It puts the underlying password at risk.

The preceding lab focused on whether a predictable cookie could restore an authenticated session. This lab demonstrates a separate consequence of the same token design. Disclosure of the cookie can compromise a credential that the user also submits through the normal sign-in flow.

## Payloads

The relevant evidence is the path from stored content to password-derived material. A defensive regression test can check both boundaries independently.

| Boundary | What the lab exposes | Expected secure behavior |
| --- | --- | --- |
| Stored comment → rendered page | User-supplied comment content can execute as script. | Render comments as text or sanitize explicitly supported markup. |
| Page script → persistent cookie | Script can read the persistent credential. | Set the credential cookie as `HttpOnly`. |
| Persistent cookie → password material | The credential contains a digest derived from the password. | Issue an opaque token generated independently of the password. |

## Screenshots

<!-- Add a redacted login response showing the persistent cookie's attributes. -->
<!-- Add evidence of the comment-rendering issue and the Solved badge if available. -->
<!-- Redact cookie values, password digests, and recovered credentials. -->

## Root Cause

Two controls fail independently. The comment-rendering code allows stored user input to execute in another user’s browser. The persistent-login feature exposes a password-derived value in a script-readable cookie. Fixing the rendering flaw blocks that exposure path. Replacing the cookie design removes password-derived material from the browser even if a token is disclosed elsewhere.

## Impact

The lab demonstrates account takeover followed by account deletion. In a production application, a recovered password could remain usable after the persistent cookie is revoked. Password reuse could also expose accounts on other services.

## Remediation

- **Fix stored XSS at the rendering boundary.** Encode comments for the output context. If rich text is required, use a maintained HTML sanitizer with a restrictive allowlist.
- **Use opaque persistent tokens.** Generate high-entropy tokens independently of passwords. Keep a server-side record with an expiration and support revocation.
- **Set appropriate cookie attributes.** Use `HttpOnly` to prevent script from reading the token and `Secure` to limit its transmission to HTTPS. Fix XSS separately because injected script can still make same-origin requests.
- **Keep password verification material server-side.** Store passwords using a salted, purpose-built password hashing function such as Argon2id. Never include password digests in browser credentials.
- **Respond to confirmed exposure.** Revoke affected persistent tokens and sessions. Require a password reset when password-derived material may have been disclosed.

## Key Takeaways

- A persistent login token should have its own lifecycle and contain no password-derived material.
- Login throttling protects the online endpoint. It cannot protect a password-verification value after disclosure.
- Test stored-content rendering, cookie access, and token construction as separate controls.

## References

- [PortSwigger Web Security Academy — Offline password cracking](https://portswigger.net/web-security/authentication/other-mechanisms/lab-offline-password-cracking)
- [PortSwigger Web Security Academy — Vulnerabilities in other authentication mechanisms](https://portswigger.net/web-security/authentication/other-mechanisms)