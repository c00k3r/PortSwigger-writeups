# Password reset poisoning via middleware

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Authentication vulnerabilities / Password reset poisoning / Improper trust in forwarded host headers

## Lab Objective

Demonstrate that untrusted request metadata can change the destination of a password reset link. The lab’s success condition is to reset the simulated user `carlos`’s password, sign in, and access his **My account** page.

## Vulnerability Overview

When a user requests a password reset, the application generates a temporary token and emails an absolute URL containing that token. The browser uses the URL’s hostname to decide which server receives the request when the recipient opens the link.

PortSwigger documents that the lab uses `X-Forwarded-Host` when building this URL. A reverse proxy can use that header to tell an upstream application which public hostname received the original request. The header is trustworthy only when the deployment controls who can supply it and what values are permitted.

In the lab, an untrusted forwarded host can influence the destination of the emailed URL. If the recipient opens a poisoned link, the browser can deliver the reset token to a server outside the application’s trust boundary. Unlike the preceding password reset lab, the central failure occurs during **link generation**. The token can still pass validation when presented to the legitimate application.

## Methodology

1. **Capture the normal recovery flow.** In **Burp Suite → Proxy → HTTP history**, identify the request that initiates recovery. Compare it with the email delivered to a disposable account. Record which origin appears in the generated link and redact the token.
2. **Trace where the link’s origin comes from.** Review the reverse proxy’s handling of forwarded headers, the middleware’s trusted-proxy settings, and the application’s URL builder. Determine whether the email uses a configured public origin or request-derived metadata.
3. **Check the generated email directly.** A successful recovery response only confirms that the application accepted the request. The URL in the email establishes which destination the application selected.
4. **Treat completion as separate evidence.** A wrong-origin reset link demonstrates poisoning. Access to the protected account page under the affected identity establishes the lab’s final outcome.

## Exploitation Steps

The documented chain starts when untrusted host metadata influences the URL in a genuine password reset email. If the recipient opens that link, the request goes to the origin named in the email and can disclose the token there. Anyone who obtains a still-valid token may then be able to complete recovery for the account it authorizes.

The evidence for each stage is different. The generated email establishes that the destination changed. Token exposure establishes the confidentiality failure. A successful sign-in after the reset establishes account takeover.

## Payloads

A defensive regression test can verify link generation with a disposable account and a captured test email. Assert the origin of the generated link rather than relying on the HTTP response from the recovery endpoint.

| Test case | Expected secure behavior |
| --- | --- |
| Ordinary recovery request | The email links to the configured public HTTPS origin. |
| Request carries unapproved host metadata | The application rejects the request or generates a link on the configured origin. |
| Request arrives through an approved reverse proxy | Forwarding metadata cannot select an unapproved reset-link origin. |
| Reset token is expired or already used | The reset handler rejects it and leaves the password unchanged. |

## Screenshots

<!-- Add a redacted capture of the reset email showing the generated origin. -->
<!-- Add the protected account page or Solved badge if available. Redact tokens, passwords, and session cookies. -->

## Root Cause

The application uses request-derived host metadata to construct a URL that carries a bearer credential. The middleware or proxy configuration fails to ensure that the hostname comes from a trusted source and belongs to an approved public origin. This lets a request influence where a valid credential is delivered.

## Impact

A leaked reset token can allow unauthorized password replacement and account takeover. It can also lock the legitimate owner out by invalidating their existing password. In production, the extent of the impact depends on token expiration, MFA requirements, and session revocation behavior.

## Remediation

- **Use a configured public origin.** Build reset links from a known HTTPS base URL. For multi-tenant applications, select the origin from verified tenant configuration.
- **Enforce the proxy trust boundary.** Strip client-supplied forwarding headers at the edge, set them explicitly where needed, and configure the application to trust only designated proxies.
- **Test the actual email output.** Assert that unsupported host values cannot change the origin of the reset link.
- **Limit token exposure and lifetime.** Issue short-lived, single-use tokens bound to the intended account. Keep raw tokens out of logs and invalidate any token known to have been disclosed.

## Key Takeaways

- A password reset link carries both a credential and a destination. Both need protection.
- `X-Forwarded-Host` is trustworthy only within a correctly configured proxy boundary.
- Inspect the email itself when verifying reset-link generation.

## References

- [PortSwigger Web Security Academy — Password reset poisoning via middleware](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-poisoning-via-middleware)
- [PortSwigger Web Security Academy — Password reset poisoning](https://portswigger.net/web-security/host-header/exploiting/password-reset-poisoning)