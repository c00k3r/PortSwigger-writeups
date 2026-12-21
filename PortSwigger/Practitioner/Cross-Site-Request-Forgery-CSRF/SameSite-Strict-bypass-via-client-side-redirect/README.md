# SameSite Strict bypass via client-side redirect

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Site Request Forgery (CSRF) / Client-side redirect / SameSite cookie restrictions

## Lab Objective

Demonstrate that a navigation initiated by JavaScript on the application’s own site can carry a `SameSite=Strict` session cookie even when the initial visit came from another site. The lab’s success condition is an unauthorized email change on the simulated viewer’s account.

## Vulnerability Overview

The ordinary email-change form sends a POST request without an unpredictable CSRF token. The application sets its session cookie with `SameSite=Strict`, which prevents the browser from attaching that cookie to the initial cross-site request.

The application also contains a page that performs a client-side redirect. Once the browser loads that page, the redirect runs from a document on the application’s site. The browser evaluates the resulting navigation in that context and can attach the Strict session cookie to a same-site destination.

The security failure occurs when the authenticated follow-up request reaches the email-update handler and the server writes the new address without checking for valid CSRF proof. The browser applies the cookie policy to each request. It cannot determine whether the account holder intended the resulting update.

## Methodology

1. **Establish the account-update baseline.** Submit a normal email change from the lab account and inspect the request in **Burp Suite → Proxy → HTTP history**. Record the method and the absence of an unpredictable CSRF token.
2. **Confirm the cookie policy.** Inspect the login response’s `Set-Cookie` header and record the `SameSite=Strict` attribute. Redact the cookie value when saving a capture.
3. **Distinguish the two navigations.** Review the browser’s network history to identify the initial page load and the follow-up navigation initiated by JavaScript. Record the initiator and whether a session cookie was attached to each request. This explains how the first request can arrive without a session while the second arrives authenticated.
4. **Verify the stored email.** Compare the account page before and after the test. Record duplicate-email rejections separately because the lab enforces address uniqueness. A redirect or successful status code alone does not establish that the write occurred.

## Exploitation Steps

The documented scenario begins with a cross-site visit to the application. The landing page runs JavaScript that starts a new navigation from within the application’s site. That follow-up request can carry the viewer’s authenticated session under the browser’s Strict cookie policy.

The account email changes when the server accepts the resulting request without independently verifying CSRF proof. A before-and-after account view documents the state change. A **Solved** badge records whether PortSwigger accepted the result.

## Payloads

The relevant evidence spans the login response, the navigation sequence, and the resulting account state.

| Evidence | What it establishes |
| --- | --- |
| `Set-Cookie` with `SameSite=Strict` | The browser received an explicit Strict policy for the session cookie. |
| Initial cross-site request without the session cookie | Strict blocked the cookie on the first navigation. |
| Script-initiated same-site request with the session cookie | The browser evaluated the new navigation from the application’s site. |
| Persisted replacement email | The server accepted the authenticated request and committed the update. |

For a defensive regression test, use a disposable account and confirm that the email-change handler rejects requests without a valid session-bound token, including requests that arrive after a same-site navigation.

## Screenshots

<!-- Add a redacted login response showing SameSite=Strict and a browser network capture showing both navigations. -->
<!-- Add a before-and-after account view or the Solved badge if available. -->

## Root Cause

The email-change handler relies on the session cookie without enforcing a separate CSRF check. A client-side redirect starts a new navigation from the application’s site, so the request reaching the handler can meet the browser’s cookie rules even though the original visit was cross-site.

In the preceding Lax lab, the mismatch was between the method the browser sent and the method the server used for dispatch. In this lab, the key distinction is between the initial navigation and the new navigation initiated by the application’s JavaScript.

## Impact

The lab demonstrates an unauthorized change to an authenticated account’s email address. In production, the impact depends on when the replacement address becomes trusted. If the application uses it for password recovery or security notifications before verification, those messages could be redirected.

## Remediation

- **Require a session-bound CSRF token.** Validate it on every cookie-authenticated email change before updating the account, including requests that appear same-site.
- **Constrain client-side redirects.** Map redirect inputs to fixed, approved destinations. Keep account-management routes outside the destinations reachable from public landing pages.
- **Keep safe methods read-only.** Ensure GET and HEAD cannot reach account state changes, including through method overrides or alternate dispatch paths.
- **Test redirects and account state together.** Verify that legitimate updates still work and that an authenticated request without CSRF proof leaves the stored email unchanged.

## Key Takeaways

- `SameSite=Strict` is evaluated per request. A script-initiated navigation can have a different site context from the initial visit.
- Inspect the initiator and cookie behavior for each request in the sequence.
- Enforce CSRF validation at the handler that changes account state.

## References

- [PortSwigger Web Security Academy — SameSite Strict bypass via client-side redirect](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions/lab-samesite-strict-bypass-via-client-side-redirect)
- [PortSwigger Web Security Academy — Bypassing SameSite cookie restrictions](https://portswigger.net/web-security/csrf/bypassing-samesite-restrictions)