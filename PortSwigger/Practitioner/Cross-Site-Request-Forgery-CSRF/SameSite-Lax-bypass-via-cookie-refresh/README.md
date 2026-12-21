# SameSite Lax bypass via cookie refresh

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Site Request Forgery (CSRF) / Default SameSite cookie behavior

## Lab Objective

Demonstrate how a freshly issued session cookie can make a cross-site email update possible when the application relies on the browser’s default SameSite behavior. The lab’s success condition is an unauthorized email change on the simulated viewer’s account.

## Vulnerability Overview

The application supports OAuth sign-in and issues a new session cookie when the login flow completes, even if the user already has an application session. The cookie is issued without an explicit `SameSite` attribute, so the browser applies its default policy.

In Chromium’s behavior documented for this lab, default Lax enforcement has a short exception for newly issued cookies. For roughly two minutes after issuance, the browser can include an otherwise eligible cookie on a cross-site, top-level POST. An explicit `SameSite=Lax` attribute does not receive this exception.

The email-change handler relies on the session cookie and lacks an effective CSRF token check. The cookie’s age can therefore affect whether the browser sends an authenticated request, even though the email handler’s validation stays the same.

## Methodology

1. **Establish the account-update baseline.** Inspect a legitimate email change in **Burp Suite → Proxy → HTTP history**. Record the request method, which cookie authenticates the session, and whether the application requires independent CSRF proof.
2. **Inspect cookie issuance.** Review the OAuth callback response and record the session cookie’s `Set-Cookie` attributes. An omitted `SameSite` attribute and an explicit `SameSite=Lax` attribute have different implications for recently issued cookies.
3. **Separate cookie delivery from server acceptance.** Use browser network evidence to establish whether the request carried the session cookie. Then check the response and the stored email to determine whether the application processed the update. These observations answer different questions.
4. **Record timing and browser context.** Capture the browser version, the cookie issuance time, and whether the request was a top-level navigation. Cookie age and navigation type are relevant to interpreting the lab’s behavior.
5. **Verify the persisted state.** Compare the account email before and after testing. A redirect back to sign-in can indicate that the request lacked an authenticated session. The stored email establishes whether a write occurred.

## Exploitation Steps

The documented lab combines session reissuance during OAuth sign-in with a browser compatibility exception for recent cookies that use default Lax behavior. This allows a cross-site POST to reach the application with an authenticated session under conditions where an older cookie would be withheld.

The email-change handler accepts the session as sufficient to process the write. The security impact is a persisted email change that the account holder did not authorize. Unlike the earlier method-override lab, this case turns on cookie issuance and age. The server can receive the request as POST throughout.

## Payloads

The evidence relevant to this lab is spread across the login response, the browser request, and the resulting account state.

| Evidence | What it establishes |
| --- | --- |
| OAuth callback with a session `Set-Cookie` header | The application issued a session cookie during sign-in. |
| Omitted `SameSite` attribute | The browser applies its default policy to that cookie. |
| Cookie present on a cross-site, top-level POST | The request carried authenticated session context under the browser’s policy. |
| Persisted replacement email | The application accepted the request and committed the account change. |

A defensive regression test should assert that a cookie-authenticated email update without valid CSRF proof is rejected immediately after sign-in and later in the same session. In both cases, the stored email should remain unchanged.

## Screenshots

<!-- Add a redacted callback response showing the session cookie attributes. -->
<!-- Add a browser network capture and the Solved badge if available. Redact session cookies and OAuth codes. -->

## Root Cause

The email-change handler depends on browser cookie policy to prevent unauthorized cross-site writes. The application leaves `SameSite` unspecified and reissues the cookie through its OAuth flow, so browser defaults and cookie age influence whether the request arrives authenticated. The handler needs a server-side CSRF check before committing the update.

## Impact

The lab demonstrates an unauthorized email change. In production, the consequences depend on how the new address is verified and used. An application that trusts it immediately for recovery or security notifications could redirect those messages to an address the account holder did not choose.

## Remediation

- **Require session-bound CSRF proof.** Validate a token before processing every cookie-authenticated email update, including requests made immediately after sign-in.
- **Set an explicit SameSite policy.** Choose `Lax` or `Strict` where compatible with the login flow, and test the OAuth callback with that policy. Use the cookie setting alongside server-side validation.
- **Protect the email change as a sensitive action.** Verify the replacement address before using it for recovery. Require recent reauthentication where appropriate.
- **Test freshly issued and established sessions.** Verify that legitimate email changes succeed and that requests without valid CSRF proof leave the email unchanged at either session age.

## Key Takeaways

- An omitted `SameSite` attribute can behave differently from explicit `SameSite=Lax` for a newly issued cookie.
- Browser cookie delivery and application authorization are separate decisions.
- A reliable regression test checks the stored email across both fresh and established sessions.

## References

- [PortSwigger Web Security Academy — SameSite Lax bypass via cookie refresh](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-cookie-refresh)
- [MDN — Set-Cookie](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)