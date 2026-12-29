# URL-based access control can be circumvented

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Broken access control / Inconsistent URL routing / Vertical privilege escalation

## Lab Objective

Demonstrate that a front-end URL restriction can fail when the back end interprets the request as targeting a different route. The lab’s success condition is accessing the admin panel and deleting the simulated user `carlos`.

## Vulnerability Overview

The front-end system blocks external requests to `/admin`. Behind it, the application framework supports `X-Original-URL`, a header that can influence which route the back end handles. The front-end rule evaluates the path in the HTTP request line. The back end can dispatch the request using a different path.

This creates a gap between the route checked by the front end and the route that actually runs. The admin panel lacks its own authentication requirement in the lab, so the front-end rule is the only control standing between an external caller and administrative functionality.

The earlier IDOR labs focused on **which object** a caller could read. This lab focuses on **which handler** the request reaches and whether that handler checks the caller’s authority.

## Methodology

1. **Establish the front-end baseline.** Inspect the ordinary admin-path denial in **Burp Suite → Proxy → HTTP history**. Record the status and response body. A plain denial page can suggest an intermediary generated it. Proxy and application logs can confirm where the response originated when those logs are available.
2. **Trace the effective route.** In a defensive review, compare the path the edge evaluated with the route the framework dispatched. Identify which component can supply URL rewrite metadata and whether the edge strips values supplied by external clients.
3. **Verify authorization at the handler.** Use a staging account without administrative privileges to confirm that the application denies access whenever a request reaches an administrative handler.
4. **Separate routing evidence from application impact.** A framework-generated response can establish that the request reached the back end. Restricted content or a confirmed administrative state change establishes the impact.

## Exploitation Steps

PortSwigger documents a request that passes the front-end path restriction and is then interpreted by the back end as targeting an administrative route. The routing mismatch matters because the receiving handler does not independently require an administrator.

The front-end denial establishes that a path restriction exists. Access to the administration panel demonstrates that the restriction does not protect every route to the handler. The deletion of `carlos` is the lab’s final state change.

## Payloads

The relevant evidence is the relationship between the incoming request path, URL rewrite metadata, and the final application route.

| Evidence | What it establishes |
| --- | --- |
| Path in the HTTP request line | The request target visible to the front-end filter. |
| Presence of `X-Original-URL` | The request carries metadata the framework supports for routing. |
| Effective route in application logs | Which handler the back end actually selected. |
| Administrative authorization result | Whether the receiving handler enforced the caller’s permissions. |

A defensive regression test should verify that externally supplied rewrite metadata cannot change the effective route and that a non-administrator is denied access to administrative handlers even when a request reaches them through a trusted proxy.

## Screenshots

<!-- Add the ordinary front-end denial and a redacted capture showing the routing discrepancy. -->
<!-- Add administrative state evidence or the Solved badge if available. Redact session cookies and private account data. -->

## Root Cause

The front end enforces policy on one representation of the URL, while the back end can route using client-influenced metadata. The application then treats the front-end restriction as sufficient protection for administrative functionality. There is no independent authorization decision at the handler that serves the admin panel or performs the account action.

## Impact

The lab demonstrates unauthorized access to administrative functionality and deletion of another account. In production, the scope would depend on which handlers the routing discrepancy makes reachable and what those handlers allow.

## Remediation

- **Authorize administrative operations at the application layer.** Require an authenticated identity with the appropriate permission before rendering admin pages or changing account state.
- **Strip client-supplied rewrite headers at the edge.** Disable URL override support where unused. If an internal proxy requires it, have that proxy supply the metadata after removing any external copy.
- **Align routing and access checks.** Verify that the edge and application apply policy to the effective destination.
- **Test the controls independently.** Confirm that untrusted routing metadata cannot redirect dispatch and that protected handlers deny unauthorized callers regardless of how requests reach them.

## Key Takeaways

- A blocked URL shows that one path was blocked. It does not establish authorization on the handler behind it.
- Compare the path checked by the proxy with the route actually dispatched by the application.
- Verify administrative permissions before the application returns private data or commits a state change.

## References

- [PortSwigger Web Security Academy — URL-based access control can be circumvented](https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented)
- [PortSwigger Web Security Academy — Access control vulnerabilities](https://portswigger.net/web-security/access-control)