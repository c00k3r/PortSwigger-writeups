# Referer-based access control

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Broken access control / Trust in client-supplied request metadata / Vertical privilege escalation

## Lab Objective

Demonstrate that a standard user can perform an administrative role update because the application relies on the HTTP `Referer` header to authorize the operation. The lab’s success condition is promoting the standard user `wiener` to administrator.

## Vulnerability Overview

The application restricts access to the admin panel, where administrators can manage user roles. The role-update endpoint uses the `Referer` header to infer whether a request came from that panel. It treats that navigation context as sufficient authority to make the change.

`Referer` describes the referring page when the client supplies the header. It carries no proof of the authenticated user’s role. Even if a browser accurately reports an administrative page as the referrer, the handler still needs to check whether the session submitting the request has permission to manage roles.

This differs from the Referer-based CSRF labs in what the application is trying to establish. A CSRF source check evaluates where a browser request originated. An administrative access check evaluates whether the current user may perform the operation. The role-update endpoint needs the second check regardless of the request’s source.

## Methodology

1. **Capture the legitimate administrative action.** In **Burp Suite → Proxy → HTTP history**, inspect a role update issued through the admin panel. Identify the session, the requested role change, and the referrer metadata.
2. **Review the page and action independently.** Document the permission required to load the panel and the permission required to commit a role change. A restriction on the panel establishes only that the panel itself is protected.
3. **Check that authorization is independent of request metadata.** In a defensive test, verify that a standard user is denied for every referrer condition, including missing, unexpected, and apparently trusted values. Use isolated sessions to avoid carrying administrator authentication into the standard-user test.
4. **Verify the stored role.** Confirm whether the response corresponds to a persisted change. Access to a protected administrative resource after a fresh request establishes whether the role grants effective privileges.

## Exploitation Steps

The documented scenario shows that the role-update handler accepts a request under a standard-user session when the request appears to come from the administrative interface. The handler relies on the referrer instead of checking the caller’s permission to manage roles.

The security impact is the promotion of `wiener` to administrator. The important evidence is the standard-user identity before the action and the administrative privileges afterward.

## Payloads

The relevant evidence is the relationship between the current session, the referrer, and the persisted role. Use the following cases to document the expected behavior of a fixed implementation.

| Test case | Expected secure behavior |
| --- | --- |
| Authorized administrator submits a valid role change | Apply the change after all required checks pass. |
| Standard user submits a role change with an apparently trusted referrer | Deny the operation and preserve the role. |
| Standard user submits a role change without a referrer | Deny the operation and preserve the role. |
| Standard user tries to load the admin panel | Deny access independently of the role-update endpoint’s checks. |

## Screenshots

<!-- Add redacted Burp evidence of an ordinary administrative request. -->
<!-- Add evidence of the persisted role or the Solved badge if available. Redact session cookies. -->

## Root Cause

The role-update handler uses client-supplied navigation metadata as a substitute for server-side authorization. Its decision is based on where the request appears to have come from instead of whether the authenticated identity may assign roles.

## Impact

A standard user can gain administrator privileges. In a production application, the resulting access depends on the permissions granted to that role, which could include viewing private records, changing account settings, or promoting additional users.

## Remediation

- **Authorize role changes at the handler.** Resolve the authenticated identity from server-side session state and require explicit permission to manage roles before writing the update.
- **Protect the page and the operation separately.** Enforce the permission policy on every endpoint that can change a role, including alternate interfaces and background handlers.
- **Apply CSRF protection independently.** Protect cookie-authenticated administrative writes with the application’s CSRF controls while retaining the role check.
- **Test requests across roles and header values.** Verify that a legitimate administrative update succeeds and that every denied request leaves the stored role unchanged.

## Key Takeaways

- A referrer can describe navigation context. Authorization must come from the caller’s verified permissions.
- Protecting the admin panel does not automatically protect the endpoints it calls.
- Verify privilege escalation through a persisted role change and access to a protected resource.

## References

- [PortSwigger Web Security Academy — Referer-based access control](https://portswigger.net/web-security/access-control/lab-referer-based-access-control)
- [PortSwigger Web Security Academy — Access control vulnerabilities](https://portswigger.net/web-security/access-control)