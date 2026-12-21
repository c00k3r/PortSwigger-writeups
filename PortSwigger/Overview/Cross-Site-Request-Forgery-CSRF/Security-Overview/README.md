# Cross-Site Request Forgery (CSRF) — Security Overview

**Platform** · PortSwigger Web Security Academy  
**Learning path** · Practitioner  
**Progress** · Completed, 46 of 46 items

<!-- Save the completion screenshot at the relative path below. -->
![PortSwigger CSRF learning path completed, 46 of 46 items](screenshots/csrf-learning-path-completed.webp)

## What Is CSRF?

Cross-site request forgery occurs when a browser sends a request that an authenticated user did not intend to make, and the server processes it under that user’s session. The browser can attach eligible credentials automatically. The server needs a separate way to verify that the request came through an approved application flow.

Most labs in this series use an email change to demonstrate the impact. The session cookie determines which account receives the change. The CSRF defense determines whether the server should accept the request in the first place. A persisted email change proves that the write occurred. The sibling-domain lab extends the same trust-boundary problem to an authenticated WebSocket that exposes private chat history.

## What the Labs Demonstrated

| Area | Failure demonstrated | What to verify |
| --- | --- | --- |
| No CSRF defense | The server accepts an authenticated update without independent CSRF proof. | An update without valid proof leaves the stored email unchanged. |
| Conditional token validation | The check runs for one request method or only when a token field is present. | Every route to the write enforces validation, including missing-token cases. |
| Weak session binding | The validator accepts a token issued to another session, an independent cookie-and-token pair, or matching client-supplied values. | The proof belongs to the authenticated session making the request. |
| SameSite and request handling | Browser cookie rules and server routing can make different decisions about the same action. | Safe methods remain read-only, and the handler checks CSRF proof before writing. |
| SameSite and browser context | Client-side navigation, sibling origins, and recent cookie issuance affect whether a browser sends a session cookie. | Application controls hold across navigation types, origins, and session ages. |
| Referer validation | The server skips the check when the header is absent or trusts a substring in the raw URL. | Source checks compare a parsed origin and apply an explicit missing-header policy. |

## Token Validation and Session Binding

A token defense needs to answer three questions. Did the request include proof? Is the proof valid? Was it issued for this authenticated session? Rejecting a random token establishes that a validator runs on that path. A missing-token test exercises the fallback, and a two-session test checks whether the validator enforces ownership.

Single-use tokens add replay protection. The session-binding lab shows why that protection cannot substitute for ownership checks. A token can still be unused and belong to the wrong session. Likewise, an unsigned double-submit check can establish that a form value matches a cookie without proving that either value belongs to the authenticated session.

## SameSite, Origin, and Referer

**SameSite** governs when the browser attaches a cookie. **Origin validation** governs which initiating origins the application trusts. Sites and origins use different boundaries. For example, `https://shop.example.com` and `https://chat.example.com` share a site but have different origins. A browser can consider a cookie eligible on a same-site request while the receiving service still needs to reject the originating page.

Method overrides, client-side redirects, and recent cookie issuance affect different parts of that decision. One lab compares the method sent by the browser with the method used by the server. Another follows the document that initiates a new navigation. The cookie-refresh lab illustrates why an omitted `SameSite` attribute can behave differently from explicit `SameSite=Lax` for a recently issued cookie in Chromium.

`Origin` supplies the request’s origin when available. `Referer` can include more URL data or be absent, depending on browser policy. If an application uses `Referer` as a fallback, it should parse the URL and compare its scheme, hostname, and port against an explicit allowlist.

## Assessment Methodology

1. **Capture a legitimate baseline.** In Burp Suite Proxy, record the method, session cookie attributes, CSRF proof, and source headers for a normal account update. Redact cookies and tokens before publishing.
2. **Identify every path to the write.** Review supported methods, method overrides, alternate routes, and request formats. Confirm that they reach the same server-side protection before modifying data.
3. **Test one security property at a time.** Keep separate cases for missing, empty, invalid, and wrong-session tokens. Record source-header tests separately from token tests.
4. **Use browser evidence for browser decisions.** Repeater shows how the server handles a submitted request. Browser traffic shows what cookies and source headers the browser actually attached.
5. **Verify the application effect.** Check the stored email after each test. For WebSockets, distinguish an accepted handshake from private frames returned afterward.

## Remediation

- Require a valid, session-bound CSRF token before cookie-authenticated state changes. Use a server-side synchronizer token or a signed double-submit token explicitly bound to the session.
- Keep GET and HEAD read-only. Apply request-method restrictions before dispatch and ensure overrides cannot bypass them.
- Set an explicit `SameSite` policy appropriate to the application and test it with real login flows. Keep server-side CSRF validation in place.
- Enforce an explicit origin allowlist for browser WebSocket handshakes and authorize conversation access before returning private messages.
- Add regression tests that assert both the response and the persisted state. A valid update should still work, and rejected requests should leave account data unchanged.

## Lab Writeups

| Lab | Main takeaway |
| --- | --- |
| [01 · CSRF vulnerability with no defenses](lab-01-csrf-vulnerability-with-no-defenses.md) | A session cookie authenticates the account. The update still needs CSRF proof. |
| [02 · Token validation depends on request method](lab-02-csrf-token-validation-depends-on-request-method.md) | Enforce validation on every path to the write. |
| [03 · Token validation depends on token being present](lab-03-csrf-token-validation-depends-on-token-being-present.md) | Reject missing tokens as well as invalid ones. |
| [04 · Token is not tied to user session](lab-04-csrf-token-not-tied-to-user-session.md) | Single-use enforcement and session binding protect different properties. |
| [05 · Token is tied to a non-session cookie](lab-05-csrf-token-tied-to-non-session-cookie.md) | A valid cookie-and-token pair still needs to belong to the authenticated session. |
| [06 · Token is duplicated in a cookie](lab-06-csrf-token-duplicated-in-cookie.md) | Equality between client-supplied values does not establish session ownership. |
| [07 · SameSite Lax bypass via method override](lab-07-samesite-lax-bypass-via-method-override.md) | Check that the effective method cannot turn a safe navigation into a write. |
| [08 · SameSite Strict bypass via client-side redirect](lab-08-samesite-strict-bypass-via-client-side-redirect.md) | A follow-up navigation can have a different site context from the initial visit. |
| [09 · SameSite Strict bypass via sibling domain](lab-09-samesite-strict-bypass-via-sibling-domain.md) | Same-site sibling origins still need independent WebSocket origin checks. |
| [10 · SameSite Lax bypass via cookie refresh](lab-10-samesite-lax-bypass-via-cookie-refresh.md) | Cookie age can affect how browsers apply default Lax behavior. |
| [11 · Referer validation depends on header being present](lab-11-csrf-referer-validation-depends-on-header-being-present.md) | Missing source evidence needs an explicit fallback policy. |
| [12 · Broken Referer validation](lab-12-csrf-with-broken-referer-validation.md) | Compare parsed origins instead of searching a raw URL for trusted text. |

## References

- [PortSwigger Web Security Academy — Cross-site request forgery](https://portswigger.net/web-security/csrf)
- [PortSwigger Web Security Academy — Preventing CSRF vulnerabilities](https://portswigger.net/web-security/csrf/preventing)
- [OWASP — Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)