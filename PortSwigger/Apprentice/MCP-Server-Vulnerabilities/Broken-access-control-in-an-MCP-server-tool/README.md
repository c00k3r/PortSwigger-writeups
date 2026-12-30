# Broken access control in an MCP server tool

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

MCP server vulnerabilities / Broken object-level authorization / Horizontal privilege escalation

## Lab Objective

Demonstrate that an authenticated MCP caller can change another user’s email address through a tool intended for account management. The lab’s success condition is changing the email address of the simulated user `carlos`.

## Vulnerability Overview

Users authenticate to the MCP server with an API key displayed on their account page. That key establishes the caller’s identity. The email-update tool also accepts a user identifier as input, which selects the account the operation affects.

The server trusts that identifier without checking whether it refers to the account associated with the API key. A legitimate caller can therefore invoke an operation they are allowed to use for their own account and cause it to update someone else’s record.

In the preceding MCP lab, the missing check concerned **which tool** a customer was allowed to execute. Here, it concerns **which account** an allowed tool can modify. Both decisions belong on the server.

## Methodology

1. **Review the tool’s input schema.** Identify the argument that selects the target account and the argument that supplies the replacement email. Record which values come from the client and which identity the API key establishes.
2. **Establish a self-service baseline.** Document a normal email update for a disposable account. Verify the resulting address through a fresh account read so the baseline confirms a persisted write.
3. **Review the object-level check.** In a defensive test with two disposable accounts, verify that the email-update tool binds the selected record to the authenticated caller. Review both the tool handler and the account service for consistent enforcement.
4. **Verify the outcome independently.** A tool result can report success without establishing which account changed. Check the affected account’s stored email and keep the API key and personal data out of published captures.

## Exploitation Steps

PortSwigger’s documented scenario shows that a valid API key can authenticate one user while the tool arguments select a different account for the update. The server accepts the caller’s identity and acts on the chosen account without verifying the relationship between them.

The resulting email change on Carlos’s account demonstrates horizontal privilege escalation. The caller retains their ordinary privileges while modifying an account outside their authorized scope.

## Payloads

The relevant evidence is the relationship between the authenticated identity, the selected account, and the stored email. These cases describe a defensive regression test.

| Caller and target | Expected secure behavior |
| --- | --- |
| Valid API key for account A, updating A | Save the replacement email when normal validation passes. |
| Valid API key for account A, updating B | Deny the request before writing. Preserve both accounts’ email addresses. |
| Missing or invalid API key | Reject the request before processing the update. |
| Revoked API key for account A | Deny access and preserve the stored email. |

## Screenshots

<!-- Add a redacted capture of the tool schema and the legitimate self-service update. -->
<!-- Add evidence of the affected account state or the Solved badge if available. Redact API keys and email addresses. -->

## Root Cause

The server authenticates the MCP caller but fails to authorize the selected account before writing the update. The handler treats a client-supplied identifier as sufficient authority to choose the record. Input validation can confirm that the identifier is well formed. The server still needs to check ownership or an explicit permission for cross-account access.

## Impact

The lab demonstrates an unauthorized change to another user’s contact information. In production, the consequences depend on how the application uses the new address. If it becomes trusted for recovery or security notifications before verification, those messages could be redirected.

## Remediation

- **Derive the account from the authenticated identity.** For a self-service email update, resolve the target from the API key’s server-side identity and remove the account selector from the tool schema.
- **Authorize explicit account selection.** If staff need to update other users, provide a separately authorized operation and record its use in the audit log.
- **Enforce ownership at the write boundary.** Apply the check in the account service so MCP and other interfaces follow the same policy.
- **Test stored state across accounts.** Verify that legitimate self-service updates succeed and that rejected cross-account calls leave both accounts unchanged.

## Key Takeaways

- An API key identifies the caller. Object-level authorization determines which account that caller may modify.
- Tool access and permission over the target record are separate checks.
- Confirm an unauthorized write by checking which record actually changed.

## References

- [PortSwigger Web Security Academy — Broken access control in an MCP server tool](https://portswigger.net/web-security/mcp/lab-broken-access-control-in-an-mcp-tool)
- [PortSwigger Web Security Academy — MCP server vulnerabilities](https://portswigger.net/web-security/mcp)