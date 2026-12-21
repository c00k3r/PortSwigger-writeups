# SameSite Lax bypass via method override

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Site Request Forgery (CSRF) / HTTP method override / SameSite cookie restrictions

## Lab Objective

Demonstrate that an authenticated browser navigation can trigger an email change when the server’s effective HTTP method differs from the method the browser sent. The lab’s success condition is changing the simulated viewer’s account email.

## Vulnerability Overview

The ordinary **Update email** form sends a POST request. PortSwigger documents that this request carries no unpredictable CSRF token. The application’s protection therefore depends on whether the browser includes the authenticated session cookie.

Under `SameSite=Lax`, a browser can attach an eligible session cookie to a cross-site, top-level GET navigation. The browser makes that decision using the method it sends. The application can subsequently interpret the request as a different method through its method-override feature.

The vulnerability exists because the browser treats the incoming request as a navigation while the server can dispatch it to a handler that changes account state. The server then uses the session cookie to select the account and processes the write without independent CSRF proof.

## Methodology

1. **Capture the normal email update.** Inspect a legitimate submission in **Burp Suite → Proxy → HTTP history**. Record the original HTTP method, the email field, and whether the request carries a CSRF token.
2. **Identify the browser’s cookie policy.** Inspect the response that sets the session cookie and record whether it contains an explicit `SameSite` attribute. When the attribute is absent, the browser’s default behavior applies. PortSwigger recommends Chromium for this lab because the simulated viewer uses Chrome.
3. **Distinguish the original method from the effective method.** The original method is visible in the HTTP request. The effective method is the one the application uses to route the request after method processing. In a defensive review, compare incoming request logs with application routing logs to verify which handler runs.
4. **Verify the persisted account state.** A redirect or success response is useful context. The stored email establishes whether the write occurred. The lab also enforces email uniqueness, so a duplicate-address rejection should be recorded separately from a CSRF or routing rejection.

## Exploitation Steps

The lab demonstrates a disagreement between browser cookie handling and server-side dispatch. A top-level navigation can carry the viewer’s session cookie under the browser’s Lax policy. The server’s method-override feature can then route the request to the email-update handler.

The security impact occurs when that handler writes a new email address under the viewer’s authenticated session without checking for valid CSRF proof. The supplied **Solved** screenshot records that the lab accepted the outcome.

## Payloads

The security-relevant evidence is the relationship between the method sent by the browser, the method used by the router, and the resulting account state.

| Evidence | What it establishes |
| --- | --- |
| Original HTTP method | Which method the browser used when evaluating cookie eligibility. |
| Effective application method | Which method the server used to select a handler after method processing. |
| Session cookie | Whether the request carried the viewer’s authenticated context. |
| CSRF proof | Whether the server required an independent check before committing the write. |
| Persisted email | Whether the account-update handler actually changed the account. |

For a defensive regression test, use a disposable account and verify that incoming GET requests remain read-only even when method-override processing is enabled. Assert that the stored email stays unchanged.

## Screenshots

<!-- Save the supplied screenshot at the relative path below. -->
![PortSwigger lab marked Solved](screenshots/samesite-lax-bypass-via-method-override-solved.webp)

## Root Cause

The application allows method-override processing to route an incoming safe-method request to a state-changing handler. That handler relies on cookie-based authentication and lacks an effective CSRF check. The browser applies its cookie policy before the request reaches the server, so a server-side method change cannot alter the browser’s earlier cookie decision.

## Impact

The lab demonstrates an unauthorized account email change. If a production application uses the replacement address for password recovery or security notifications before verifying it, those messages could be redirected.

## Remediation

- **Keep GET and HEAD read-only.** Reject attempts to route incoming safe-method requests to account-update handlers.
- **Restrict method override.** Disable it where unused. Where compatibility requires it, allow it only on explicitly approved routes and methods.
- **Validate CSRF proof before writing.** Require a valid session-bound token for cookie-authenticated account changes. Treat SameSite cookies as an additional safeguard.
- **Verify replacement addresses.** Confirm the new email before using it for recovery or security-sensitive messages.
- **Test routing and state together.** Verify that legitimate updates succeed, unsupported method combinations are rejected, and rejected requests leave the stored email unchanged.

## Key Takeaways

- The browser evaluates the original HTTP method when applying SameSite cookie rules. The server may route on an effective method after override processing.
- A state-changing handler needs its own CSRF validation wherever cookie authentication is used.
- Checking the persisted account value distinguishes an actual write from a response that only appears successful.

## References

- [PortSwigger Web Security Academy — SameSite Lax bypass via method override](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-lax-bypass-via-method-override)
- [PortSwigger Web Security Academy — Bypassing SameSite cookie restrictions](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions)