# MCP server hides tools without restricting them

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Model Context Protocol (MCP) server vulnerabilities / Broken function-level authorization / Vertical privilege escalation

## Lab Objective

Demonstrate that a customer can execute a staff-only MCP operation even though the tool is absent from the customer’s tool list. The lab’s success condition is deleting the simulated user `carlos`.

## Vulnerability Overview

The MCP server filters its tool list by role. Customers see tools intended for them, while staff-only operations are omitted. That filtering controls what a client discovers. The server still needs a separate authorization decision when a client asks it to execute a tool.

In this lab, the account-deletion tool remains available to the server’s dispatcher, which selects the handler for a requested tool. When the server dispatches that operation, it fails to check whether the caller has staff privileges. As a result, a customer session can cause a state change reserved for staff.

The previous MCP lab focused on how a tool processed its arguments after invocation. This lab concerns an earlier decision: whether the caller has permission to invoke the tool at all.

## Methodology

1. **Document tool visibility by role.** Record which operations are advertised to each caller. Treat the tool list as evidence of discovery behavior. It only shows what the server chose to advertise.
2. **Map the execution policy.** In a defensive review, trace how an MCP request reaches its handler. Identify where the server resolves the caller’s identity and checks permission for the requested operation.
3. **Test execution independently of discovery.** With disposable staff and customer accounts, verify that the same privileged operation succeeds for an authorized staff member and is denied for a customer. Check that a denial produces no account change.
4. **Verify the result at the application layer.** A JSON-RPC response can show that the server processed a request. A check of the affected account establishes whether the operation committed a change.

## Exploitation Steps

PortSwigger documents that the account-deletion operation is absent from the customer’s tool list but can still execute under a customer session. The server filters the list using the caller’s role, then fails to enforce that role at execution time. Deletion of `carlos` is the lab’s final state change.

The tool list and the account state establish different parts of the finding. The list shows that the server hides the operation from customers. The deletion shows that the execution path failed to enforce the staff boundary.

## Payloads

The relevant evidence is the caller’s role, the permission required by the operation, and the resulting account state. A defensive regression test can use the following cases.

| Test case | Expected secure behavior |
| --- | --- |
| Customer lists tools | Return the tools intended for customers. |
| Customer requests a staff-only operation | Deny execution before the handler changes account state. |
| Authorized staff member performs a valid administrative operation | Apply the change after checking permission and record it in the audit log. |
| Caller retains a cached tool definition after losing staff privileges | Evaluate current permissions and deny the operation. |

## Screenshots

<!-- Add redacted evidence of customer-visible tool discovery and the operation's authorization result. -->
<!-- Add the resulting account state or Solved badge if available. Redact session credentials. -->

## Root Cause

The server enforces role restrictions during tool discovery but omits the equivalent check during invocation. Tool visibility depends on the caller’s role, while execution depends on whether the dispatcher can resolve the requested tool. The account-deletion handler proceeds without verifying that the authenticated caller may delete accounts.

## Impact

A customer can perform a staff-only deletion. In production, the scope would depend on which other tools share the same authorization gap. Staff-only tools could expose private records or modify account settings while remaining absent from ordinary client interfaces.

## Remediation

- **Authorize every invocation.** Resolve the authenticated caller and check permission for the requested tool before dispatch. Deny execution when the tool has no applicable authorization policy.
- **Enforce sensitive permissions at the service layer.** Require explicit account-deletion permission before committing a deletion, including when the operation is invoked through MCP.
- **Keep discovery and execution rules aligned.** Use the same permission definitions to filter the tool list and authorize invocations. Evaluate current permissions on each invocation.
- **Test permission changes and application state.** Verify that customers and former staff cannot execute privileged operations, denied requests leave accounts unchanged, and authorized staff workflows still work.

## Key Takeaways

- Tool discovery determines what a client sees. Invocation authorization determines what it can do.
- Cached tool definitions and previously visible tools must remain subject to current permissions.
- Verify privileged operations through their effects on application state.

## References

- [PortSwigger Web Security Academy — MCP server hides tools without restricting them](https://portswigger.net/web-security/mcp/lab-mcp-server-hides-tools-without-restricting-them)
- [PortSwigger Web Security Academy — MCP server vulnerabilities](https://portswigger.net/web-security/mcp)