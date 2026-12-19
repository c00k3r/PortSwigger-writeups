# CSRF where token is duplicated in cookie

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Site Request Forgery (CSRF) / Insecure double-submit cookie validation

## Lab Objective

Demonstrate that comparing a form token with a cookie of the same value fails to protect an account update when the cookie can be set independently of the authenticated session. The lab’s success condition is an unauthorized email change on the simulated viewer’s account.

## Vulnerability Overview

The account form submits a CSRF token, and the browser sends a `csrf` cookie containing the same value. The server compares the two values before processing the email change. The session cookie separately identifies which account receives the update.

This is a naive double-submit design. The comparison establishes that the two values agree, but neither value is independently verified as proof issued for the current session. The lab also has a separate cookie-setting weakness. If the browser can be made to hold a value chosen outside the authenticated session, matching form and cookie values can satisfy the check.

In the preceding lab, the server validated an issued token against a separate `csrfKey` cookie. Here, the server checks whether the form field and cookie contain the same value.

## Methodology

1. **Capture a legitimate email update.** In Burp Suite’s **Proxy → HTTP history**, inspect the normal account update. Locate the submitted token, its duplicate in the cookie header, and the separate cookie that authenticates the session.
2. **Determine what the comparison proves.** A mismatched form and cookie value tests whether the equality check runs. A matching pair tests session ownership only if the test establishes where the values originated. Record those as separate properties.
3. **Review how the cookie is set.** Check which responses can issue or overwrite the `csrf` cookie and whether user-controlled data can influence those responses. The security of the comparison depends on the cookie’s integrity.
4. **Verify the persisted result.** Compare the account email before and after the test. A server response can indicate whether validation passed, while the stored value confirms whether the update was committed.

## Exploitation Steps

The documented lab combines a weak validation rule with a separate weakness in how the application sets cookies. When the token cookie can be influenced independently of the authenticated session, the server’s equality check can accept the submitted proof. The email-change handler then uses the viewer’s session cookie to select the account and persists the update.

The supplied screenshot shows the lab marked **Solved**. A redacted Burp capture and a before-and-after account view would document the validation behavior and state change during the run.

## Payloads

The relevant evidence is the relationship between the form token, the token cookie, and the authenticated session.

| Validation case | Documented lab behavior | Expected secure behavior |
| --- | --- | --- |
| Matching values issued for the current session | The normal update can succeed. | Allow the update after verifying session-bound proof. |
| Form token and cookie differ | The equality check fails. | Reject the request and preserve the email. |
| Matching values lack proof of session ownership | The equality check can pass. | Reject the request and preserve the email. |

## Screenshots

<!-- Save the supplied screenshot at the relative path below. -->
![PortSwigger lab marked Solved](screenshots/csrf-token-duplicated-in-cookie-solved.webp)

<!-- Add redacted Burp evidence of token validation and the resulting account state if available. -->

## Root Cause

The application treats equality between two client-supplied values as sufficient CSRF proof. It does not verify a server-issued token associated with the authenticated session or a signature that binds the token to that session. The cookie-setting weakness undermines the assumption that an external origin cannot influence the cookie used for validation.

## Impact

The lab demonstrates an unauthorized change to a signed-in user’s email address. In production, consequences depend on when the replacement address becomes trusted. If password recovery or security notifications use it before verification, those messages may be redirected.

## Remediation

- **Use a synchronizer token.** Store the expected token in server-side session state and verify it before processing the email update.
- **Sign and bind double-submit tokens if using that design.** Authenticate the token with a server-side secret and bind it to the current authenticated session.
- **Fix the cookie-setting weakness.** Keep untrusted input out of response header construction. Use framework cookie APIs and consider a `__Host-` cookie where compatible.
- **Add regression coverage.** Verify that matching values from outside the current session are rejected, that legitimate updates still work, and that rejected requests leave account state unchanged.

## Key Takeaways

- Token equality establishes consistency between the submitted values. Session binding establishes that the proof belongs to the current session.
- Review how a security cookie can be set or replaced as well as how the server validates it.
- Verify the stored email when documenting the impact of a request.

## References

- [PortSwigger Web Security Academy — CSRF where token is duplicated in cookie](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-duplicated-in-cookie)
- [PortSwigger Web Security Academy — Bypassing CSRF token validation](https://portswigger.net/web-security/csrf/bypassing-token-validation)