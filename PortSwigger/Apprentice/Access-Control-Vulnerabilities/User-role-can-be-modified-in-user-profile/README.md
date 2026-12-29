# User role can be modified in user profile

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Broken access control / Mass assignment / Vertical privilege escalation

## Lab Objective

Demonstrate that a standard user can gain administrator privileges through a profile update. The lab’s success condition is accessing the admin panel and deleting the simulated user `carlos`.

## Vulnerability Overview

The account page lets users update their email address. The update returns a JSON response that includes `roleid`, the account’s role identifier. The presence of this field in the response shows that the server exposes role information. Whether a standard user can write the field is a separate question.

In the lab, the profile handler also accepts changes to the role. This is a mass-assignment flaw. The handler allows incoming JSON to update a security-sensitive property through an operation intended for a routine profile edit. Permission to edit one’s own email does not grant permission to change one’s role.

The result is **vertical privilege escalation**. The same user account moves from standard privileges to administrative privileges.

## Methodology

1. **Capture a legitimate profile update.** In **Burp Suite → Proxy → HTTP history**, inspect the email-change request and its JSON response. Identify the field the interface submits and the additional account fields the server returns.
2. **Distinguish readable properties from writable properties.** Document which fields the account owner is authorized to change. Treat role, account status, and ownership as separate authorization decisions from ordinary profile edits.
3. **Verify persistence and effective privileges separately.** A role value in a response could be echoed from input. A fresh account read or an authoritative server-side record establishes whether the role persisted. The response from a protected administrative resource establishes whether the server acted on that role.
4. **Record the lab outcome.** The supplied screenshot shows the lab marked **Solved**, confirming that PortSwigger accepted the administrative deletion outcome.

## Exploitation Steps

PortSwigger documents that the email-update handler can write the account’s role as well as its email. Once the unauthorized role change takes effect, the account gains access to the administration panel. The lab is completed when the administrative action deletes `carlos`.

The profile response, admin panel access, and deletion establish different parts of the finding. The profile response records the reported role change. Admin panel access confirms the privilege change. Deletion demonstrates the effect on another account.

## Payloads

The security-relevant fields are `email`, which the user is allowed to edit, and `roleid`, which controls privileges. A defensive regression test should compare the following cases using disposable accounts.

| Test case | Expected secure behavior |
| --- | --- |
| Standard user updates their own email | Save the email and preserve the current role. |
| A profile update includes a role change | Reject the protected field or the entire request. Preserve the stored role. |
| Standard user requests an administrative resource | Deny access even if a navigation link is visible. |
| Authorized administrator changes a role through the designated operation | Apply the change after checking permission and record it in the audit log. |

## Screenshots

<!-- Save the supplied screenshot at the relative path below. -->
![PortSwigger lab marked Solved](screenshots/user-role-can-be-modified-in-user-profile-solved.webp)

## Root Cause

The profile handler enforces access at the account level while failing to restrict writes at the property level. A user may edit their own profile, but the update path also permits writing the role that determines what the user can do. PortSwigger documents the resulting behavior. The exact server-side binding implementation is unverified.

## Impact

The lab demonstrates that a standard user can gain administrative access and delete another account. In a production system, the scope would depend on the permissions attached to the escalated role. Those permissions could include reading private records, changing account settings, or disabling other users.

## Remediation

- **Allowlist editable profile fields.** Use a dedicated input schema for profile updates and explicitly copy permitted fields to the account record.
- **Separate role management from profile editing.** Require explicit role-management permission in a dedicated server-side operation and audit every role change.
- **Limit response fields to what the interface needs.** Return a purpose-built profile response. Enforce write restrictions independently.
- **Test stored state and effective privileges.** Verify that a normal email update succeeds, an unauthorized role change leaves the stored role intact, and the standard account remains unable to access administrative functions.

## Key Takeaways

- Permission to edit a record does not automatically extend to every property on it.
- A field visible in JSON and a field writable through JSON represent separate findings.
- Confirm privilege escalation through an administrative access check and evidence of the resulting action.

## References

- [PortSwigger Web Security Academy — User role can be modified in user profile](https://portswigger.net/web-security/access-control/lab-user-role-can-be-modified-in-user-profile)
- [PortSwigger Web Security Academy — Access control vulnerabilities](https://portswigger.net/web-security/access-control)