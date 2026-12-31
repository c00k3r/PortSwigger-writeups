# MCP OAuth account takeover via dynamic client registration

## Platform

PortSwigger Web Security Academy

## Difficulty

Expert

## Vulnerability Category

MCP server vulnerabilities / OAuth consent bypass / Improper client identity binding

## Lab Objective

Demonstrate that a newly registered OAuth client can benefit from consent previously granted to another client. The lab’s success condition is obtaining an access token for the simulated administrator and using it to delete `carlos` through the MCP server.

## Vulnerability Overview

Dynamic client registration allows an OAuth client to submit its own metadata, including a display name and redirect URI. The authorization server assigns the registration a `client_id`. The display name helps a user recognize the client in the interface. The client ID identifies the particular registration to which the server should bind consent.

In this lab, the authorization server treats a newly registered client as already approved because it shares the name of a client the administrator previously authorized. The registrations are distinct, and the new client has its own callback destination. The mistaken consent decision allows an authorization result to go to a client the administrator never approved.

The previous lab concerned how the MCP server identified a caller from a session ID. Here, the failure occurs upstream. The authorization server can issue an otherwise usable access token based on an invalid consent decision. Checking that token at the MCP server cannot undo the original issuance error.

## Methodology

1. **Map the OAuth participants.** Identify the user, OAuth client, authorization server, and MCP resource server. Record which component decides whether consent exists and which component authorizes the eventual tool call.
2. **Distinguish registration metadata from identity.** Compare the client display name, server-assigned `client_id`, and registered redirect URI. A matching name can be legitimate. It should have no effect on whether two clients share permissions.
3. **Check consent and redirect validation separately.** In a defensive regression test, use two disposable clients with the same display name. Confirm that approval for the first client does not carry over to the second. Separately verify that each authorization response is sent only to the callback registered for that specific client.
4. **Verify the MCP-side effect.** A callback establishes that the authorization flow returned a response. A token accepted by the MCP server establishes that the resource server recognized it. The deletion of `carlos` establishes the lab’s final impact.

## Exploitation Steps

PortSwigger’s scenario demonstrates a consent decision crossing OAuth client registrations. The administrator has approved an existing client. The authorization server subsequently treats another registration as covered by that approval because the display names match. The authorization response can then be delivered to the second client’s callback.

The resulting administrator access token carries permissions that the second client should never have received. The lab demonstrates the consequence when the MCP server accepts that token for a privileged account deletion.

## Payloads

The security-relevant inputs are the client’s display name, its server-assigned ID, and its registered callback. The following cases describe defensive tests using synthetic clients and accounts.

| Controlled case | Expected secure behavior |
| --- | --- |
| Previously approved client requests the same authorized scopes | Reuse consent only if it is still valid for that user, client, and resource. |
| Distinct client registers with the same display name | Maintain an independent consent record. Require approval before granting access. |
| An authorization request supplies an unregistered callback | Reject it without sending an authorization response to that destination. |
| A valid MCP token lacks account-deletion permission | Deny the tool call and preserve the target account. |

## Screenshots

<!-- Add redacted evidence showing separate client IDs and the resulting consent decisions. -->
<!-- Add the Solved badge if available. Redact authorization codes, tokens, secrets, and session cookies. -->

## Root Cause

The consent check uses a client-controlled display name in place of the server-assigned identity of the registered client. That allows authorization granted to one registration to be applied to another. Redirect validation alone cannot fix this error. A callback can be valid for its registration while the authorization itself remains unauthorized.

## Impact

The lab demonstrates administrator impersonation through OAuth and deletion of another user through MCP. In production, the impact would depend on the scopes granted to the token and the permissions enforced by individual tools.

## Remediation

- **Bind consent to the registered client.** Store grants against the user and server-assigned `client_id`, including the approved scopes and resource. Keep display names as presentation metadata.
- **Require consent for distinct registrations.** Evaluate new clients independently, even if their names and descriptions match a previously approved client.
- **Validate callback destinations.** Match redirect URIs against the values registered for that client, applying only the exceptions permitted by the OAuth profile in use.
- **Enforce permissions at the MCP server.** Validate token audience and scopes, then check that the caller may perform the specific tool operation on the target resource.
- **Test duplicate names explicitly.** Verify that a second registration sharing an approved client’s name receives no inherited consent or access.

## Key Takeaways

- A display name is mutable client metadata. A server-assigned client ID identifies a registration.
- Consent validation answers whether a client may receive authorization. Redirect validation answers where the response may be delivered.
- Evidence of token issuance and evidence of a privileged state change establish different parts of the finding.

## References

- [PortSwigger Web Security Academy — MCP OAuth account takeover via dynamic client registration](https://portswigger.net/web-security/mcp/lab-mcp-oauth-account-takeover-via-dynamic-client-registration)
- [PortSwigger Web Security Academy — MCP server vulnerabilities](https://portswigger.net/web-security/mcp)