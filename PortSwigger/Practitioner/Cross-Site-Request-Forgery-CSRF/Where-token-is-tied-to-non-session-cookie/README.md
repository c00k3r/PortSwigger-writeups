# CSRF where token is tied to non-session cookie

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Site Request Forgery (CSRF) / Weak token-to-session binding

## Lab Objective

Demonstrate that the application’s CSRF token is bound to a separate cookie called `csrfKey`. The lab’s success condition is an unauthorized email change on the simulated viewer’s account.

## Vulnerability Overview

The email-change form submits a CSRF token, and the browser sends two cookies with different roles. The `session` cookie identifies the authenticated account. The `csrfKey` cookie supplies the context in which the server validates the form token.

The server checks whether the form token matches `csrfKey`, but it does not verify that the pair belongs to the authenticated session. This creates a gap between the credentials used to approve the request and the session used to select the account that gets updated.

The previous lab accepted a token independently of the user’s session. This lab adds a pairing requirement. A token paired with the wrong `csrfKey` fails validation, yet a matching token and `csrfKey` can still be accepted independently of the session that receives the update.

## Methodology

1. **Capture a legitimate email update.** Inspect the request in **Burp Suite → Proxy → HTTP history**. Identify the email field, the form token, and the two cookies. Use the original request as a baseline for interpreting later responses.
2. **Distinguish the two failure modes.** PortSwigger documents that changing the `session` cookie causes loss of authentication, while changing `csrfKey` causes CSRF validation to fail. Those outcomes show that the server uses the cookies for separate decisions.
3. **Determine what the token is bound to.** In a regression test, use two isolated sessions and label each token and cookie by its issuing session. The important security property is whether the server rejects a valid token-and-cookie pair issued outside the session that is making the update.
4. **Verify the stored account state.** Compare the email before and after the request. An authentication failure and a CSRF rejection should both leave the email unchanged. A persisted change establishes that the update handler committed the write.

## Exploitation Steps

The lab combines weak token binding with a separate cookie-setting weakness. PortSwigger’s documented scenario shows that the browser can hold a `csrfKey` associated with a token pair issued outside the viewer’s session. The server can then accept the pair while using the viewer’s original session cookie to select the account.

The security impact occurs when the email update is committed under that viewer’s identity. A response showing that the token check passed is intermediate evidence. The persisted email change establishes the impact.

## Payloads

The relevant evidence is the relationship between three values in the request. The labels below are placeholders for documenting a redacted Burp capture.

| Value | Role | Security question |
| --- | --- | --- |
| `session` cookie | Authenticates the account used for the update. | Which account will the server modify? |
| `csrfKey` cookie | Supplies the context checked by the CSRF validator. | Does the server verify that this context belongs to the authenticated session? |
| Form CSRF token | Must match the validation context associated with `csrfKey`. | Can a matching pair issued elsewhere satisfy the check? |

A defensive test should verify that a matching pair issued to a second session is rejected and that the first session’s email remains unchanged.

## Screenshots

<!-- Save the supplied title screenshot at the relative path below. -->
![PortSwigger lab title](screenshots/csrf-token-tied-to-non-session-cookie.webp)

<!-- Add redacted Burp evidence showing the separate authentication and CSRF failure modes, if available. -->

## Root Cause

The application validates a relationship between two client-supplied values without binding that relationship to the authenticated session. Authentication and CSRF validation can therefore succeed using values from different contexts. The separate cookie-setting weakness makes it possible for the browser’s CSRF context to differ from the one the application originally issued for the viewer.

## Impact

The lab demonstrates an unauthorized account email change. In a production application, the consequences depend on when the new address becomes trusted. If it is used for account recovery before verification, a successful update could redirect recovery messages.

## Remediation

- **Bind CSRF proof to the authenticated session.** Use a server-side synchronizer token or a signed double-submit design that explicitly binds the proof to the current session.
- **Fix unintended cookie-setting behavior.** Review how untrusted input reaches HTTP response headers. Use framework-managed cookie APIs and reject input that can alter response header structure.
- **Use cookie scope as an additional safeguard.** Prefer host-only cookies and consider the `__Host-` prefix where compatible. Keep server-side session binding in place.
- **Test the complete account update.** Verify that a legitimate same-session request succeeds, a pair issued to another session fails, and every rejected request leaves the stored email unchanged.

## Key Takeaways

- A token can be bound to a cookie while remaining independent of the authenticated session.
- A mismatched-pair rejection confirms that the validator checks the pair. A cross-session test establishes whether it checks session ownership.
- Review how cookies can be set as well as how the server validates them.

## References

- [PortSwigger Web Security Academy — CSRF where token is tied to non-session cookie](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-tied-to-non-session-cookie)
- [PortSwigger Web Security Academy — Bypassing CSRF token validation](https://portswigger.net/web-security/csrf/bypassing-token-validation)