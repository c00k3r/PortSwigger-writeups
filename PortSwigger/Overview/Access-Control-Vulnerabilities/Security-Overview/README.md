# Access Control Vulnerabilities — Security Overview

**Platform** · PortSwigger Web Security Academy  
**Coverage** · Eight lab writeups on object access, role assignment, request routing, and multi-step workflows

Access control determines whether a caller may perform a specific action on a specific resource. Authentication establishes the caller’s identity. Authorization applies that identity to the requested action, object, and properties. In these labs, the server knew who was signed in or could identify the requested route, but it failed to enforce the full permission check before returning data or changing state.

## Horizontal and Vertical Privilege Escalation

| Type | What changes | Example from the labs |
| --- | --- | --- |
| **Horizontal privilege escalation** | A user accesses another user’s resources while retaining the same role. | An account page returns another user’s API key, or a transcript download reveals another user’s conversation. |
| **Vertical privilege escalation** | A user performs an operation reserved for a higher privilege level or gains that privilege level. | A standard user changes their own role or reaches an administrative operation. |

An **insecure direct object reference (IDOR)** occurs when a request directly identifies an object and the server fails to check whether the caller may access it. The reference can be an account identifier, a filename, or another value that selects a resource. Predictable identifiers make objects easier to discover. Every lookup still needs object-level authorization.

## What the Labs Demonstrated

| Boundary | Failure demonstrated | Security property to verify |
| --- | --- | --- |
| **Object selection** | A request parameter or filename selects another user’s private data. | Check the caller’s permission to access the selected object before returning it. |
| **Property updates** | A routine profile edit can modify a role field. | Limit writes to properties the caller may change through that operation. |
| **Denial responses** | A redirect points away from a protected page while its body still contains sensitive data. | Verify the complete response withholds private data after a denial. |
| **URL routing** | The front end checks the original path, while the back end can dispatch using different routing metadata. | Enforce authorization at the handler that actually receives the request. |
| **HTTP methods** | The application denies a privileged action through one method but accepts another method that reaches the same write. | Verify authorization across every supported route and method. |
| **Workflow stages** | The application protects the opening steps but omits the permission check at confirmation. | Recheck the caller’s authority and validate pending workflow state before committing. |
| **Request metadata** | The application treats `Referer` as evidence of administrative privileges. | Derive the caller’s authority from authenticated server-side state. |

## How to Read the Evidence

**Compare the caller with the returned object.** For a horizontal access-control finding, identify who made the request and who owns the data in the response. A successful status alone does not establish disclosure. The relevant evidence is account-specific data or transcript content that belongs to another user.

**Inspect the original response before following redirects.** The browser’s final page can hide what the first response transmitted. Record the redirect status, destination, and body separately. An API key in the first response is a disclosure even if the browser lands on the home page.

**Verify the effect of a privileged request.** A profile response might repeat a submitted role value without saving it. A fresh account read can establish that the role persisted. A subsequent request to a protected administrative resource can establish what privileges the session gained.

## Assessment Methodology

1. **Capture an authorized baseline.** In **Burp Suite → Proxy → HTTP history**, record how a legitimate profile edit, download, or administrative action works. Identify the caller, target resource, and operation.
2. **Isolate accounts and roles.** Use separate sessions for two standard users and an administrator where applicable. This helps attribute each response to the correct identity and distinguish ownership checks from role checks.
3. **Trace the request to the final handler.** Identify the incoming path and method, the route the application actually dispatches, and the workflow step that reads data or commits a change.
4. **Check denials for data and side effects.** Inspect the full response body and verify that rejected writes leave stored state unchanged. Confirm that authorized operations still work.
5. **Keep publishable evidence.** Retain the response details that demonstrate the authorization decision. Redact session cookies, API keys, passwords, and private transcript content.

## Remediation Priorities

- **Authorize at the point of access.** Check the caller’s permission before returning an object, serving a file, or committing a privileged change.
- **Restrict writable properties.** Use an explicit input schema for self-service updates. Keep role management behind a separately authorized operation.
- **Align routing and enforcement.** Restrict accepted methods, strip untrusted routing headers, and verify permissions at the handler. Apply the same policy across alternate paths.
- **Bind multi-step operations to server-side state.** Associate pending changes with the initiating identity and intended target. Recheck authorization when the final request commits the change.
- **Test the complete outcome.** A denied read should return no protected data. A denied write should leave the record unchanged. Cover both properties with regression tests using separate identities.

## Lab Writeups

| Lab | Difficulty | Main takeaway |
| --- | --- | --- |
| [User role can be modified in user profile](user-role-can-be-modified-in-user-profile.md) | Apprentice | Permission to edit a profile does not include permission to assign a role. |
| [User ID controlled by request parameter](user-id-controlled-by-request-parameter.md) | Apprentice | Check ownership before returning account data selected by a request parameter. |
| [User ID controlled by request parameter with data leakage in redirect](user-id-controlled-by-request-parameter-with-data-leakage-in-redirect.md) | Apprentice | A redirect can still disclose private data in its body. |
| [Insecure direct object references](insecure-direct-object-references.md) | Apprentice | Enforce conversation access at the transcript download handler. |
| [URL-based access control can be circumvented](url-based-access-control-can-be-circumvented.md) | Practitioner | Check the route the application actually executes. |
| [Method-based access control can be circumvented](method-based-access-control-can-be-circumvented.md) | Practitioner | Authorize the operation across every supported HTTP method. |
| [Multi-step process with no access control on one step](multi-step-process-with-no-access-control-on-one-step.md) | Practitioner | Recheck permissions when the final step commits the change. |
| [Referer-based access control](referer-based-access-control.md) | Practitioner | Navigation metadata provides no proof of the caller’s role. |

## References

- [PortSwigger Web Security Academy — Access control vulnerabilities](https://portswigger.net/web-security/access-control)
- [PortSwigger Web Security Academy — Insecure direct object references](https://portswigger.net/web-security/access-control/idor)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)