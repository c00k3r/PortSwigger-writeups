# Multi-step process with no access control on one step

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Broken access control / Missing authorization in a multi-step workflow / Vertical privilege escalation

## Lab Objective

Demonstrate that a standard user can complete a privileged role change because the application fails to authorize the final confirmation step. The lab’s success condition is promoting the standard user `wiener` to administrator.

## Vulnerability Overview

The admin panel implements role changes as a multi-step workflow. An administrator selects a user and a desired role, then confirms the change. The application protects the earlier stages, but the confirmation handler commits the update without enforcing the same administrator requirement.

The confirmation request crosses a new authorization boundary. A request that looks like a normal confirmation does not establish that the current session is privileged or that it initiated the operation. The server must establish both when it processes the final request.

In the preceding method-based lab, authorization coverage changed with the HTTP method. Here, it changes with the workflow stage. Both expose a path to the same privileged write.

## Methodology

1. **Record the legitimate administrative flow.** In **Burp Suite → Proxy → HTTP history**, trace a role update from selection through confirmation. Identify the request that actually changes the stored role.
2. **Separate session identity from workflow data.** Keep administrator and standard-user sessions isolated. Identify which values describe the requested action and which server-side checks establish who may perform it.
3. **Review the final handler independently.** In a defensive test, verify that confirmation requires both current administrative permission and a pending operation that belongs to the current caller. Check that missing, invalid, or mismatched workflow state prevents the write.
4. **Verify the resulting privilege level.** Check the stored role or use a protected administrative resource to confirm the session’s effective permissions. A redirect or success message alone does not establish that the role changed.

## Exploitation Steps

The documented scenario shows that the standard-user session cannot complete the normal administrative flow from the beginning, yet the confirmation handler can accept a role change under that session. The handler treats the confirmation request as sufficient to update the account.

Two pieces of evidence support the finding. The protected opening stages establish that the application has an administrator boundary. The persisted promotion establishes that the final write can cross that boundary.

## Payloads

The relevant inputs are the current session, the target account, the requested role, and any state that associates confirmation with an approved operation. A defensive regression test should exercise these cases.

| Controlled condition | Expected secure behavior |
| --- | --- |
| Authorized administrator confirms their own pending role change | Apply the approved change once and record the action. |
| Standard user submits a confirmation | Deny the request and preserve the stored role. |
| Administrator submits a confirmation with no matching pending action | Reject the request and preserve the stored role. |
| Confirmation conflicts with the approved target account or role | Reject the mismatch and preserve the stored role. |

## Screenshots

<!-- Add redacted Burp captures identifying the selection and confirmation stages. -->
<!-- Add evidence of the resulting role or the Solved badge if available. Redact session cookies. -->

## Root Cause

Authorization is enforced on entry to the workflow but omitted at the handler that saves the new role. The application assumes that reaching confirmation proves the caller passed the earlier checks. Each request can reach the server independently, so the final handler must verify the caller’s permissions and the pending operation before committing it.

## Impact

The lab demonstrates vertical privilege escalation from a standard account to administrator. In production, the resulting access would depend on the administrator role’s permissions. The same design flaw can affect other multi-step operations where the last request commits a payment, deletes a record, or changes an account setting.

## Remediation

- **Authorize the final write.** Recheck the caller’s role-management permission immediately before saving the new role.
- **Bind confirmation to server-side workflow state.** Associate the pending action with the initiating identity, target account, and requested role. Reject missing, expired, or mismatched state.
- **Prevent duplicate commits.** Where a confirmation is single-use, consume it atomically with the update.
- **Test each stage directly.** Verify that standard users cannot initiate or confirm role changes, denied requests preserve account state, and a legitimate administrator can still complete the workflow.

## Key Takeaways

- Entering a protected workflow and committing its final action are separate authorization decisions.
- A confirmation screen provides a user interaction. The server must verify the authority behind the resulting request.
- Regression tests should cover the handler that changes state, including requests that arrive without a valid preceding step.

## References

- [PortSwigger Web Security Academy — Multi-step process with no access control on one step](https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step)
- [PortSwigger Web Security Academy — Access control vulnerabilities](https://portswigger.net/web-security/access-control)