# Method-based access control can be circumvented

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Broken access control / Inconsistent HTTP method authorization / Vertical privilege escalation

## Lab Objective

Demonstrate that an administrative role update can be reached through an HTTP method that lacks the authorization check applied to the normal workflow. The lab’s success condition is promoting the standard user `wiener` to administrator.

## Vulnerability Overview

The admin panel provides a role-management function. The normal administrative request is subject to an access-control check. When a standard user submits the operation through that same request path, the application denies it.

The application also accepts another HTTP method for the same role update. That path does not enforce the same permissions, so the server can commit a privileged change under a standard user’s session. The failure lies in which requests receive the authorization check. The sensitivity of the role change is the same regardless of its HTTP method.

In the preceding URL-based lab, the front end and back end could interpret the destination differently. Here, the mismatch is between the methods the authorization rules cover and the methods that can reach the role update.

## Methodology

1. **Capture the authorized workflow.** In **Burp Suite → Proxy → HTTP history**, inspect a legitimate role update. Record the HTTP method, the affected account, and the evidence that the new role was saved.
2. **Isolate the two privilege levels.** Keep administrator and standard-user sessions in separate browser profiles. Record which session made each request so a result cannot be attributed to a leftover administrator cookie.
3. **Review method coverage.** In a defensive test, compare the methods accepted by the router with the methods covered by authorization. Check the permissions before the handler writes the new role, including any paths created by framework defaults or method overrides.
4. **Verify the outcome independently.** A successful status or redirect does not establish that the role changed. A fresh account read or a protected administrative response shows whether the account acquired administrator privileges.

## Exploitation Steps

PortSwigger’s documented scenario starts with a role-management operation available through the admin panel. The application denies the standard user on the normal request path, but a different method reaches the same operation without equivalent enforcement.

The security impact is the persisted promotion of `wiener`. The denied request establishes that a control exists on one path. The role change establishes that the control fails to cover every path to the operation.

## Payloads

The key evidence is the relationship between the HTTP method, the caller’s privilege level, and the stored role. A defensive regression test should cover these cases.

| Test case | Expected secure behavior |
| --- | --- |
| Administrator uses the supported role-update method | Allow the change if the administrator has role-management permission. |
| Standard user uses the supported role-update method | Deny the operation and preserve the role. |
| Standard user reaches the same handler through another method | Deny the operation and preserve the role. |
| Any caller uses an unsupported method | Return `405 Method Not Allowed` and perform no write. |

## Screenshots

<!-- Add redacted Burp captures showing the authorized baseline and the standard-user denial. -->
<!-- Add evidence of the resulting role or the Solved badge if available. Redact session cookies. -->

## Root Cause

The authorization rules cover only part of the request surface for the role update. The application accepts more methods than the rules protect, and the role-management handler does not enforce administrator permission consistently before changing the account.

## Impact

A standard user can acquire administrator privileges. In production, the resulting access depends on the permissions attached to that role, which could include viewing private records, changing other users’ roles, or disabling accounts.

## Remediation

- **Authorize the operation before the write.** Require role-management permission in the handler or shared service that performs the update.
- **Restrict accepted methods.** Register only the intended methods for the route and reject unsupported methods before dispatch. Keep safe methods read-only.
- **Review effective request handling.** Check how proxies and framework middleware apply method overrides so alternate paths cannot skip authorization.
- **Test permissions and persisted state.** Cover administrator and standard-user requests across accepted and rejected methods. Assert that denied requests leave the role unchanged.

## Key Takeaways

- An authorization check on one HTTP method establishes protection only for that path.
- Router configuration and authorization rules must agree on every way to reach a privileged operation.
- Confirm privilege escalation through the persisted role and the access it grants.

## References

- [PortSwigger Web Security Academy — Method-based access control can be circumvented](https://portswigger.net/web-security/access-control/lab-method-based-access-control-can-be-circumvented)
- [PortSwigger Web Security Academy — Access control vulnerabilities](https://portswigger.net/web-security/access-control)