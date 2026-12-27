# Brute-forcing a stay-logged-in cookie

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Authentication vulnerabilities / Predictable persistent authentication token

## Lab Objective

Demonstrate that a cookie issued by the **Stay logged in** feature can grant account access when its value is derived from predictable account data. The lab’s success condition is reaching the protected **My account** page for the simulated user `carlos`.

## Vulnerability Overview

The application issues a `stay-logged-in` cookie when the user selects the persistent login option. The cookie lets a returning browser authenticate after the ordinary browser session ends.

PortSwigger documents that the cookie contains a username and a password-derived MD5 digest wrapped in Base64 encoding. Base64 makes the value suitable for transport as text. It adds no secrecy or randomness. The deeper problem is that the authentication credential is derived from the user’s password instead of being generated independently for each persistent login.

The earlier brute-force labs focused on the password submission endpoint. Here, the application has a second authentication entry point. Its cookie-validation path can grant the same account access without going through the interactive login form.

## Methodology

1. **Identify where the persistent credential is issued.** In **Burp Suite → Proxy → HTTP history**, review a normal sign-in using the supplied test account. Compare the login responses with the **Stay logged in** option enabled and disabled. Record which cookie is issued specifically for persistent login.
2. **Distinguish the two credentials.** Document the roles and lifetimes of the ordinary session cookie and the persistent cookie. A browser request carrying both cookies cannot establish which one the server relied on.
3. **Review the token design.** PortSwigger identifies a Base64-encoded value containing account information and a password-derived digest. Record those observations about the format separately from the finding that the server accepts the cookie as authentication proof.
4. **Verify the resulting identity.** Inspect the protected account content to establish whose identity the server restored. A redirect or `200 OK` alone does not identify the account or prove that the persistent cookie was responsible.

## Exploitation Steps

The documented lab demonstrates that the persistent cookie’s value is predictable when the account password is guessable. A cookie accepted by the persistent authentication handler can restore the corresponding account identity without a successful submission to the login form.

Two observations support the finding. The cookie structure explains why its value is predictable. The protected account response establishes the consequence of accepting it as a credential. The lab’s completion criterion is access to Carlos’s account page.

## Payloads

The relevant input is the `stay-logged-in` cookie. The table describes the evidence to preserve in a redacted capture.

| Evidence | What it establishes |
| --- | --- |
| Login response issuing the persistent cookie | The credential was created by the **Stay logged in** feature. |
| Redacted description of the decoded fields | The value contains account information and a password-derived digest. |
| Returning request without an ordinary authenticated session | The persistent-login path is being evaluated independently of an existing session. |
| Protected response showing the account identity | The server accepted the persistent credential and restored access to that account. |

## Screenshots

<!-- Add redacted Burp captures showing cookie issuance and the protected account response. -->
<!-- Add the Solved badge if available. Redact session identifiers, persistent cookie values, and password-derived data. -->

## Root Cause

The application uses deterministic, password-derived data as a reusable authentication credential. A persistent token should be unpredictable even when an account’s username and password are predictable. Replacing MD5 with a stronger hash alone would leave the credential tied to password guesses and would still produce the same value from the same inputs.

## Impact

A predictable persistent credential can allow account impersonation through a path separate from ordinary sign-in. In production, the impact depends on what a restored session can access, how long the credential remains valid, and whether the application revokes it after logout, password reset, or account recovery.

## Remediation

- **Generate persistent credentials independently of passwords.** Use a cryptographically secure random generator to issue opaque tokens for each persistent login. Associate them with an account and expiration in server-side state.
- **Support rotation and revocation.** Rotate persistent credentials when consumed and invalidate them after account recovery, password changes, and explicit revocation. Ensure logout clears the cookie and invalidates the corresponding token where applicable.
- **Apply the normal session policy on restoration.** Create a fresh session after validating the persistent credential. Require reauthentication for sensitive actions where appropriate.
- **Protect the cookie in transit and in the browser.** Set `Secure` and `HttpOnly`, choose an explicit `SameSite` policy, and scope the cookie to the required host and path.
- **Test the full lifecycle.** Confirm that a valid token can restore the intended account and that expired, revoked, or altered tokens cannot grant access.

## Key Takeaways

- A stay-logged-in cookie is an authentication credential and needs its own security review.
- Base64 changes how a value is represented. It does not make the credential unpredictable.
- Use an independently generated token so persistent access can be expired, rotated, and revoked separately from the password.

## References

- [PortSwigger Web Security Academy — Brute-forcing a stay-logged-in cookie](https://portswigger.net/web-security/authentication/other-mechanisms/lab-brute-forcing-a-stay-logged-in-cookie)
- [PortSwigger Web Security Academy — Vulnerabilities in other authentication mechanisms](https://portswigger.net/web-security/authentication/other-mechanisms)