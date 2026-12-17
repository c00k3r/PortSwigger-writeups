# CSRF where token validation depends on request method

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Site Request Forgery (CSRF) / Inconsistent CSRF token validation

## Lab Objective

Demonstrate that the account email can be changed through a request path that skips CSRF token validation. The lab’s success condition is an email change on the simulated viewer’s account.

## Vulnerability Overview

The account page submits email changes through a normal form. The server validates the CSRF token on the standard POST flow, which can make the operation appear protected during a review of the browser’s normal traffic.

The same operation also accepts a request through an alternate HTTP method that does not run the token check. Both paths can reach the account update. The flaw is therefore in the coverage of the CSRF control. The server protects one way of reaching the state change while leaving another way exposed.

## Methodology

1. **Capture the legitimate update.** Submit a normal email change from the lab account and inspect the request in **Burp Suite → Proxy → HTTP history**. Identify the HTTP method, the new email field, the session cookie, and the CSRF token.
2. **Establish a negative control.** Verify that the normal flow rejects an invalid or missing token. This establishes that the application has an active CSRF defense on the path used by the account form.
3. **Review which methods reach the update handler.** Compare method handling with token enforcement. For each supported method, check whether the request is rejected, whether CSRF validation runs, and whether either outcome prevents the account write.
4. **Verify the persisted email.** Read the account page after each test. An HTTP response, a redirect, or a message in the browser can describe what happened. The stored email establishes whether the application committed the update.

## Exploitation Steps

The documented lab behavior shows that the standard account form and the alternate request path have different validation rules. The standard flow performs a CSRF check. The alternate path reaches the same account update without requiring the token.

When the application accepts a cross-site request carrying the viewer’s authenticated session, the server can commit the email change under that session. The supplied **Solved** screenshot confirms that PortSwigger accepted the lab outcome.

## Payloads

The relevant inputs are the HTTP method, the email value, the session cookie, and the CSRF token. The distinction to capture in Burp is whether changing the request method also changes the security checks applied before the write.

| Request case | Documented lab behavior | Secure behavior |
| --- | --- | --- |
| Standard submission with a valid token | The email update can succeed. | Allow the update for the signed-in account. |
| Standard submission with an invalid token | The CSRF check rejects the update. | Reject the request and preserve the stored email. |
| Alternate method without valid CSRF proof | The request can reach the same email update. | Reject unsupported methods before processing the update. |

## Screenshots

<!-- Save the supplied screenshot at the relative path below. -->
![PortSwigger lab marked Solved](screenshots/csrf-token-validation-depends-on-request-method-solved.webp)

## Root Cause

CSRF validation is conditional on the HTTP method, while the email-update handler accepts more methods than the validation layer covers. The application should enforce its method policy and CSRF requirements before any request can reach the account write.

## Impact

The demonstrated impact is an unauthorized email change on an authenticated account. In a production application, the consequences depend on how the replacement address is verified and used. If the application immediately trusts it for account recovery or security notifications, the change can redirect those messages.

## Remediation

- **Allow only the intended method.** Require POST for the email update and return `405 Method Not Allowed` for unsupported methods. Keep GET handlers read-only.
- **Apply CSRF validation before the write.** Require a valid session-bound token on every supported cookie-authenticated path that can change the email.
- **Check how request methods are resolved.** If the framework supports method overrides or multiple routes to the same handler, enforce the policy against the effective method and cover every route.
- **Add regression tests for both response and state.** Verify that a valid submission succeeds, that invalid or missing tokens are rejected, and that unsupported methods leave the stored email unchanged.

## Key Takeaways

- The presence of a CSRF token in a form tells you where the application sends it. Test where the server enforces it.
- Review method handling and token validation together for every route that can change account state.
- Use the persisted account value to distinguish a successful update from a response that only appears successful.

## References

- [PortSwigger Web Security Academy — CSRF where token validation depends on request method](https://portswigger.net/web-security/csrf/bypassing-token-validation/lab-token-validation-depends-on-request-method)
- [PortSwigger Web Security Academy — Bypassing CSRF token validation](https://portswigger.net/web-security/csrf/bypassing-token-validation)