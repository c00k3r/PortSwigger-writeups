# MCP server authentication fails open

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Model Context Protocol (MCP) server vulnerabilities / Broken authentication / Fail-open credential handling

## Lab Objective

Demonstrate that an MCP server can allow a privileged operation without establishing a valid caller identity. The lab’s success condition is deleting the simulated user `carlos` through the MCP server.

## Vulnerability Overview

The shop’s MCP endpoint at `/mcp` expects a bearer token. PortSwigger documents that a request without an `Authorization` header receives `401 Unauthorized`. This shows that the server checks for credentials, but it does not establish that the server rejects credentials it cannot verify.

The failure occurs when the server receives an unrecognized token. Its fallback allows processing to continue without a verified identity. A privileged tool can then execute under a request that should have failed at the authentication boundary.

The preceding MCP lab involved a valid API key and a missing ownership check on the target account. Here, the flaw occurs earlier. The server needs to verify the caller’s identity before it can decide which tools or records that caller may access.

## Methodology

1. **Establish the authentication baseline.** Review a normal MCP request made with a valid key for a disposable customer account. Record which identity and permissions the application assigns to the request. Redact the key from any published capture.
2. **Review negative credential cases separately.** Missing, malformed, unknown, and revoked tokens can travel through different branches. In a defensive test, verify that every branch without valid credentials rejects the request before tool dispatch.
3. **Check discovery and execution independently.** Compare the authentication checks for tool listing and invocation. A response listing tools can establish what the server disclosed. It provides no evidence that a privileged action executed.
4. **Verify application state.** A successful HTTP or JSON-RPC response alone does not establish that an account was deleted. Check the affected record or audit log for the state change. A **Solved** badge records the lab outcome.

## Exploitation Steps

The documented scenario shows that an unverified request can reach a privileged MCP operation because authentication fails open. The account-deletion operation then changes server-side state without a verified caller entitled to delete the account.

The missing-token rejection and the deletion establish different points. The rejection shows that an authentication gate exists. The unauthorized deletion shows that the gate does not enforce successful verification on every path.

## Payloads

The security-relevant input is the bearer credential. The following matrix describes defensive regression cases using disposable identities and records.

| Credential condition | Expected secure behavior |
| --- | --- |
| No bearer credential | Return `401 Unauthorized` before dispatching a protected request. |
| Unknown, malformed, expired, or revoked credential | Reject authentication. Run no protected tool and leave account records unchanged. |
| Valid customer credential | Establish the customer’s identity and deny staff-only operations. |
| Valid staff credential with deletion permission | Allow the operation only after checking permission for the target account. Record the action in the audit log. |

## Screenshots

<!-- Add redacted captures of the missing-credential rejection and the normal customer baseline. -->
<!-- Add account-state evidence or the Solved badge if available. Redact bearer tokens and session identifiers. -->

## Root Cause

The authentication layer handles absent credentials differently from failed verification. The absent-credential path denies access, while the failed-verification path can continue into privileged processing. The server fails to make a verified identity a prerequisite for dispatching protected tools.

## Impact

The lab demonstrates unauthorized account deletion. In production, the scope would depend on which tools share the same authentication fallback and what those tools can read or modify. Operations that rely on the same caller context could expose private records or allow further unauthorized changes.

## Remediation

- **Fail closed on credential verification.** Reject a protected request whenever the server cannot resolve a verified identity. Apply this rule to lookup failures and verification errors.
- **Create caller context only after authentication succeeds.** Populate roles and scopes from trusted server-side records or validated credentials. Keep the request unauthenticated when verification fails.
- **Authorize sensitive tools before execution.** Require explicit deletion permission and check the target account before committing the write.
- **Test the absence of side effects.** Verify that invalid credentials never reach the privileged handler, customer credentials cannot delete accounts, and authorized staff requests still work.

## Key Takeaways

- A `401` for a missing token exercises only one authentication failure path.
- Verify credential handling and tool authorization as separate controls.
- Confirm the impact of a privileged invocation through application state.

## References

- [PortSwigger Web Security Academy — MCP server authentication fails open](https://portswigger.net/web-security/mcp/lab-mcp-server-authentication-fails-open)
- [PortSwigger Web Security Academy — MCP server vulnerabilities](https://portswigger.net/web-security/mcp)