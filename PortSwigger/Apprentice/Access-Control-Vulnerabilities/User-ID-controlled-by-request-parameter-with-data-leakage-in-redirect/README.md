# User ID controlled by request parameter with data leakage in redirect

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Broken access control / Insecure direct object reference (IDOR) / Sensitive data exposure in a redirect response

## Lab Objective

Demonstrate that an application can disclose private account data in a response that appears to deny access. The lab’s success condition is submitting the API key for the simulated user `carlos`.

## Vulnerability Overview

The account page uses a request parameter to identify the requested user. In the previous lab, the application returned another user’s account page directly. This lab adds an apparent access-control decision: when the request targets another account, the application tells the browser to navigate to the home page.

The redirect still carries a response body containing private data from the requested account. The browser may follow the `Location` header without displaying that body, so the user ends up on an innocuous page even though the server has already transmitted the API key.

The distinction is between **navigation** and **disclosure**. A redirect controls where the client goes next. It cannot retract information sent in the original response.

## Methodology

1. **Capture the normal account view.** In **Burp Suite → Proxy → HTTP history**, inspect a legitimate account response. Identify how the request selects the account and which fields the page returns.
2. **Inspect the original response and the follow-up separately.** Record the redirect status, `Location` header, and body from the original exchange. The home page returned after the redirect is a separate response and cannot establish what the first response contained.
3. **Verify which record the body describes.** In a defensive review using two disposable accounts, confirm that a request denied on ownership grounds contains no fields belonging to the other account. Distinguish private data from a harmless identifier echoed from the request.
4. **Preserve the evidence.** Retain the redirect destination and the location of the sensitive field in the response. Redact the key and session cookie before publishing any capture.

## Exploitation Steps

PortSwigger documents that an account lookup outside the caller’s permitted scope produces a redirect to the home page. The same response includes Carlos’s API key in its body. The cross-account disclosure occurs in that first response, regardless of whether the client follows the redirect.

A redacted copy of the redirect response establishes the leak. The **Solved** badge would establish that PortSwigger accepted the submitted key.

## Payloads

The relevant input is the account identifier. The decisive evidence is the content of the response generated when the caller lacks access.

| Evidence | What it establishes |
| --- | --- |
| Redirect status and `Location` header | The server directed the browser away from the requested account page. |
| Another account’s API key in the original response body | The response disclosed private data despite the redirect. |
| Home page returned after the redirect | The browser followed the navigation instruction. |

## Screenshots

<!-- Add a redacted Burp capture showing the redirect headers and the sensitive field in the same response. -->
<!-- Add the Solved badge if available. -->

## Root Cause

The authorization failure does not prevent the application from emitting protected account data. One implementation pattern that can produce this behavior is setting a redirect and then continuing into account rendering. The lab confirms the resulting disclosure. The exact server-side control flow is unverified.

## Impact

A standard user can obtain an API key belonging to another account. In a production system, the resulting access depends on the key’s scope and validity. Reviews that check only the browser’s final page or the response status can miss this exposure.

## Remediation

- **Authorize access before returning account data.** Derive self-service account views from the authenticated session. For explicit record lookups, verify that the caller may read the requested record.
- **Terminate processing on denial.** Return an empty or generic denial response and prevent protected data from reaching rendering or serialization.
- **Test the full denial response.** Verify the status, headers, and body without following redirects. Assert that no private fields are emitted and that authorized account views still work.
- **Revoke and rotate exposed API keys.** Review access logs for use of the affected credentials where records are available.

## Key Takeaways

- A redirect response can contain a body, even when the browser never displays it.
- Authorization tests should inspect what the server transmitted as well as where the browser landed.
- A denial is effective only when the response withholds the protected data.

## References

- [PortSwigger Web Security Academy — User ID controlled by request parameter with data leakage in redirect](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect)
- [PortSwigger Web Security Academy — Access control vulnerabilities](https://portswigger.net/web-security/access-control)