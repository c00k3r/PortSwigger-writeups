# SSRF with whitelist-based input filter

## Platform

PortSwigger Web Security Academy

## Difficulty

Expert

## Vulnerability Category

Server-side request forgery (SSRF) / Inconsistent URL interpretation / Allowlist validation failure

## Lab Objective

Demonstrate that a stock-check feature can contact an internal administrative service despite a hostname allowlist. The lab’s success condition is accessing the internal admin interface through the stock checker and deleting the simulated user `carlos`.

## Vulnerability Overview

The stock checker accepts a URL in the `stockApi` parameter and fetches it from the server. The application extracts a hostname from the supplied URL and checks it against an allowlist of stock-service destinations. PortSwigger’s walkthrough shows that a direct request to an unapproved host is rejected, confirming that the filter is active.

The flaw is that validation and fetching can interpret the same URL differently. The hostname approved by the filter can differ from the host contacted by the HTTP client. The allowlist therefore protects the interpretation used during validation while leaving a gap at the point where the server opens the connection.

Unlike blind SSRF, this lab can return content from the downstream service in the stock-check response. That content can help establish that the server reached an unintended backend.

## Methodology

1. **Capture an ordinary stock check.** In **Burp Suite → Proxy → HTTP history**, inspect a legitimate stock lookup. Identify where the destination is supplied and which part of the response contains data fetched by the server.
2. **Establish that the filter runs.** Record the documented rejection of an unapproved destination. This establishes that the application checks a hostname. It does not establish that the HTTP client connects to the same hostname.
3. **Compare validation with connection behavior.** In a defensive review, trace the destination from input parsing through the allowlist decision, DNS resolution, and the actual connection. Use proxy logs or telemetry from a controlled upstream to confirm which service received the request.
4. **Verify the application effect.** Administrative content in the stock-check response establishes downstream reachability. The affected account’s state or the **Solved** badge establishes whether the lab’s final action took effect.

## Exploitation Steps

PortSwigger documents a URL interpretation discrepancy in the stock checker. The input passes the hostname check, but the subsequent server-side fetch reaches an internal administrative service outside the intended stock-check scope. The resulting deletion of `carlos` is the lab’s final state change.

The evidence supports two distinct findings. The unexpected backend response shows that the fetch reached an unintended destination. The account deletion shows that the internal service allowed a privileged action through that path.

## Payloads

The security-relevant input is the destination URL supplied to the stock checker. These defensive regression cases verify that destination approval and connection behavior agree.

| Test case | Expected secure behavior |
| --- | --- |
| Approved stock-service URL | Fetch from the approved service and return the expected stock data. |
| URL with an unapproved host | Reject it before opening a connection. |
| Ambiguous or unsupported URL syntax | Reject it before fetching. |
| Approved hostname resolves to an address outside its permitted network scope | Block the connection. |
| Approved destination redirects to an unapproved service | Block the redirect before following it. |

## Screenshots

<!-- Add redacted captures of a normal stock check, the filter rejection, and evidence identifying the downstream service. -->
<!-- Add the Solved badge if available. Redact session cookies and sensitive internal addresses. -->

## Root Cause

The server authorizes an intermediate interpretation of the URL and then passes the input to a fetch path that can interpret it differently. The application fails to enforce the allowlist against the destination it actually contacts. This is a gap between the validation decision and its use.

## Impact

The lab demonstrates unauthorized access to an internal admin interface and deletion of another user. In production, the scope depends on what the fetcher can reach and what those services permit. Internal services that rely on network location for trust can expose private data or privileged functions through the same boundary.

## Remediation

- **Keep upstream destinations in server configuration.** Accept a product or store identifier and map it to a fixed stock service instead of accepting a complete destination URL.
- **Enforce policy at connection time.** Use a consistent URL interpretation for validation and fetching. Check the approved scheme, hostname, port, and resolved address before connecting. Reapply those checks to redirects.
- **Restrict network egress.** Allow the stock checker to contact only the services it needs. Keep administrative interfaces outside that network scope.
- **Authorize internal administrative actions.** Require explicit caller permissions before serving privileged content or committing a write.
- **Test the actual destination.** Confirm that approved stock lookups still work and that rejected inputs produce no outbound connection to an unapproved service.

## Key Takeaways

- A hostname allowlist protects only the destination it actually evaluates.
- The outbound connection provides stronger evidence of where a request went than the validator’s decision alone.
- Network restrictions and internal authorization limit the impact if URL validation fails.

## References

- [PortSwigger Web Security Academy — SSRF with whitelist-based input filter](https://portswigger.net/web-security/ssrf/lab-ssrf-with-whitelist-filter)
- [PortSwigger Web Security Academy — Server-side request forgery](https://portswigger.net/web-security/ssrf)