# CSRF where token is not tied to user session

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Site Request Forgery (CSRF) / Missing session binding

## Lab Objective

Demonstrate that the email-change endpoint accepts a valid CSRF token issued to a different authenticated session. The lab’s success condition is an email change on the simulated viewer’s account.

## Vulnerability Overview

The application issues a CSRF token for the email-change form and verifies that the submitted token is valid and unused. However, token validation is separate from session handling. The server accepts a token issued to one account while processing an email update under another account’s session.

The session cookie determines which account is updated. The CSRF token is supposed to establish that the request carries proof issued for that same session. In this lab, the server validates the token without checking that it belongs to the session performing the update.

The tokens are single-use. That prevents a consumed token from being used again, but an unused token can still be accepted across sessions. Token reuse and token ownership are separate properties.

## Methodology

1. **Establish the normal flow.** Inspect a legitimate email update in **Burp Suite → Proxy → HTTP history**. Identify the session cookie, the submitted CSRF token, and the email value. Record the account state after a successful update.
2. **Keep the test sessions separate.** The lab provides two accounts. Use isolated browser sessions so that the session cookie and CSRF token in each observation can be attributed to the correct account.
3. **Evaluate token ownership and reuse independently.** A consumed token can be rejected because it has already been used. That result does not establish whether the server checks who owns it. The relevant comparison is how the server handles an unused token associated with the current session versus one issued to a different session.
4. **Verify the persisted email.** Read the account page after the request. The lab also requires unique email addresses, so record a duplicate-email rejection separately from a CSRF validation failure.

## Exploitation Steps

PortSwigger documents that the email-change handler accepts a token issued to a different account. The server recognizes an unused token as valid and uses the authenticated browser session to select the account to update. It does not verify that the two belong together.

The resulting email change is the security impact. The strongest evidence is a confirmed state change under the affected session, alongside evidence that the token was issued to a different session. Token values and session cookies should be redacted in published evidence.

## Payloads

The important relationship is between the submitted CSRF token and the session cookie. The table captures the behavior to document without including live token values.

| Request condition | Documented lab behavior | Expected secure behavior |
| --- | --- | --- |
| Unused token issued to the current session | The normal email update can succeed. | Accept the update if the other checks pass. |
| Unused token issued to a different session | The update can succeed under the session identified by the cookie. | Reject the request and preserve the stored email. |
| Previously consumed token | The lab treats tokens as single-use. | Reject reuse when the application uses single-use tokens. |

## Screenshots

<!-- Add a redacted Burp comparison showing the two sessions and the resulting account state. Include the Solved badge if available. -->

## Root Cause

The application checks whether the token was issued and whether it is still usable, but fails to check whether it was issued to the authenticated session making the request. The token’s validity is evaluated independently of the account context used for the write.

## Impact

The lab demonstrates an unauthorized change to an account email. In a production application, the consequences depend on what the replacement address is used for. If the application trusts it for password recovery or security notifications before verification, those messages could be redirected.

## Remediation

- **Bind tokens to authenticated sessions.** Store the expected token in server-side session state or use a correctly implemented signed token bound to the current session.
- **Validate before changing account state.** Reject missing, invalid, or session-mismatched tokens before persisting the email update.
- **Test ownership and reuse separately.** Verify that a valid token from another session is rejected even when it is unused. If tokens are single-use, verify that the issuing session cannot reuse a consumed token.
- **Verify replacement email addresses.** Confirm the new address before using it for recovery or security-sensitive notifications.

## Key Takeaways

- A valid CSRF token must also be valid for the session submitting it.
- Single-use enforcement limits reuse. Session binding limits who can use the token.
- Two isolated sessions are necessary to verify cross-session rejection, and the stored email is the evidence that an update took effect.

## References

- [PortSwigger Web Security Academy — CSRF where token is not tied to user session](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-not-tied-to-user-session)
- [PortSwigger Web Security Academy — Bypassing CSRF token validation](https://portswigger.net/web-security/csrf/bypassing-token-validation)