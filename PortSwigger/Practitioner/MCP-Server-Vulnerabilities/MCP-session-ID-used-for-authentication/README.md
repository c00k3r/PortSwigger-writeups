# MCP session ID used for authentication

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Model Context Protocol (MCP) server vulnerabilities / Broken authentication / Session impersonation

## Lab Objective

Demonstrate that an MCP server can execute a privileged tool call under another user’s identity when it relies on the session ID to authenticate follow-up requests. The lab’s success condition is deleting the simulated user `carlos` through the MCP server.

## Vulnerability Overview

The shop exposes an MCP server at `/mcp` over Streamable HTTP. The client supplies an API key during initialization, and the server returns an `Mcp-Session-Id`. The server uses that identifier to associate later requests with the corresponding MCP session.

The flaw is that the server uses the identity stored in the session without independently authenticating the caller on follow-up requests. A matching session ID tells the server which session to load. Without a verified caller, the server cannot establish that the requester owns that session. The lab has an administrator already connected, so an existing session carries the permissions needed for a privileged operation.

In the preceding MCP lab, credential validation failed open when the server received an unrecognized token. Here, the application authenticates initialization but fails to preserve that requirement through the rest of the session lifecycle.

## Methodology

1. **Capture the authenticated baseline.** In **Burp Suite → Proxy → HTTP history**, inspect session initialization and a normal follow-up request for a disposable account. Identify the bearer credential and the separate `Mcp-Session-Id` header. Redact both values in published evidence.
2. **Trace how the server resolves identity.** Determine which component validates the API key, which loads the session, and whether the server checks that the two resolve to the same principal before dispatching a protected tool.
3. **Test session binding in isolation.** In a defensive regression test with two disposable accounts, check how the server handles a valid session identifier alongside missing credentials or credentials belonging to the other account. Assert that the request is rejected before any privileged handler runs.
4. **Verify the application effect.** An accepted MCP response establishes that the server processed a request. A persisted account change or an authoritative audit record establishes whether the privileged operation took effect.

## Exploitation Steps

PortSwigger’s scenario demonstrates that a follow-up request can inherit an existing administrator session’s authority without independently proving the caller’s identity. The protected operation then runs with that session’s permissions. The resulting deletion of `carlos` is the lab’s success condition.

The two pieces of evidence answer different questions. Follow-up request handling establishes the authentication gap. The account state establishes the effect of executing a privileged operation through that gap.

## Payloads

The relevant inputs are the authentication credential and the MCP session identifier. These cases describe the expected behavior of a fixed implementation.

| Request context | Expected secure behavior |
| --- | --- |
| Valid credential and active session owned by the caller | Continue to the tool’s authorization check. |
| Active session ID with missing or invalid credentials | Reject authentication before tool execution. |
| Valid credential with a session owned by another principal | Reject the session mismatch and preserve application state. |
| Valid credential with an expired or revoked session | Reject the stale session and require a new initialization. |

## Screenshots

<!-- Add redacted captures showing session issuance and the authentication result on a follow-up request. -->
<!-- Add the resulting account state or Solved badge if available. Redact API keys and MCP session IDs. -->

## Root Cause

The server conflates session lookup with authentication. It trusts the principal stored in the session without verifying that the current request comes from that principal. As a result, permissions follow the session reference even when the caller has not proved ownership of it.

## Impact

The lab demonstrates administrator impersonation and unauthorized account deletion. In production, the effect would depend on the tools available to the impersonated session. The same weakness could expose private records or permit administrative changes until the affected session expires or is revoked.

## Remediation

- **Authenticate every protected request.** Verify the caller before using session state to resolve permissions or dispatch a protected tool.
- **Bind sessions to the authenticated principal.** Check session ownership on each request and reject mismatches before dispatch.
- **Use unpredictable session IDs and manage their lifecycle.** Set expiration, support revocation, and exclude raw IDs from logs. Unpredictability helps protect session references, while caller authentication and ownership checks enforce access.
- **Authorize privileged tools independently.** Check current permissions before committing a sensitive action. Add regression coverage for missing credentials, mismatched identities, and revoked sessions. Verify that denied calls produce no state change.

## Key Takeaways

- The API key establishes who is calling. The MCP session ID identifies which protocol session the request belongs to.
- Review authentication on follow-up requests as well as during initialization.
- Verify that a rejected request reaches neither the privileged handler nor the underlying write.

## References

- [PortSwigger Web Security Academy — MCP session ID used for authentication](https://portswigger.net/web-security/mcp/lab-mcp-session-id-used-for-authentication)
- [PortSwigger Web Security Academy — MCP server vulnerabilities](https://portswigger.net/web-security/mcp)