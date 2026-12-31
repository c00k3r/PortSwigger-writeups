# CORS vulnerability with trusted insecure protocols

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Cross-Origin Resource Sharing (CORS) / Insecure origin trust / Sensitive data exposure

## Lab Objective

Demonstrate that an HTTPS application can expose authenticated data through a CORS policy that trusts an HTTP sibling origin. The lab’s success condition is retrieving and submitting the simulated administrator’s API key.

## Vulnerability Overview

CORS lets a server tell the browser which origins may read its responses. An origin includes the scheme, hostname, and port. For example, `http://stock.example.com` and `https://stock.example.com` are distinct origins even though they share a hostname.

The lab’s HTTPS application trusts its subdomains regardless of scheme. It also permits credentialed cross-origin reads from the origins it trusts. If the browser attaches an authenticated session to a request and the response grants CORS access to the requesting origin, script on that origin can read the response.

The lab uses script execution in an insecure stock-check application to demonstrate the impact. The sensitive account response still travels over HTTPS. The disclosure happens when the browser gives script on the HTTP origin access to that response under the server’s CORS policy.

## Methodology

1. **Inspect a legitimate account response.** In **Burp Suite → Proxy → HTTP history**, locate the request that returns account details. Record which response contains the API key and how the browser authenticates the request. Redact the key and session cookie.
2. **Review origin matching.** Identify whether the server compares complete origins or trusts a hostname pattern without checking the scheme. In a defensive test, compare the policy applied to an approved HTTPS origin, its HTTP counterpart, and an unrelated origin.
3. **Separate credential delivery from response access.** Browser cookie rules determine whether the request carries credentials. CORS response headers determine whether the initiating script can read the response. Record both decisions when interpreting a browser capture.
4. **Trace the sibling application’s role.** The stock-check application provides the script execution context. The main application’s CORS policy determines whether that context may read account data. Document the two weaknesses separately.
5. **Verify the disclosed data.** A successful network request establishes that the browser reached the endpoint. A readable response containing account-specific data establishes disclosure. A **Solved** badge can record the final lab outcome.

## Exploitation Steps

PortSwigger’s scenario demonstrates that script running on an insecure sibling origin can read an authenticated response from the HTTPS application. The stock-check application supplies that script context. The account endpoint exposes the administrator’s API key because its CORS policy permits the sibling origin to read the credentialed response.

The evidence consists of the initiating origin, the account response’s CORS headers, and the data the browser made available to the script. These details explain why HTTPS on the account endpoint alone does not prevent the disclosure.

## Payloads

The relevant evidence is the origin accepted by the server and whether the browser is allowed to expose the account response. A defensive regression test can use a disposable account and a synthetic secret.

| Evidence | What it establishes |
| --- | --- |
| `Origin` request header | The scheme, hostname, and port of the requesting page. |
| `Access-Control-Allow-Origin` response header | Which origin the server permits to read the response. |
| `Access-Control-Allow-Credentials: true` | The server permits credentialed CORS reads when the other browser checks pass. |
| Account data visible to the requesting script | The browser exposed an authenticated response to that origin. |

Test that the synthetic secret remains unreadable from HTTP and unapproved sibling origins. If a specific HTTPS sibling needs access, verify that its approved workflow still works.

## Screenshots

<!-- Add a redacted capture showing the initiating origin and the account response's CORS headers. -->
<!-- Add the Solved badge if available. Redact API keys, cookies, and private account fields. -->

## Root Cause

The application grants CORS access based on a subdomain relationship without enforcing the complete origin. This extends access to insecure HTTP origins. The stock-check application’s script execution flaw makes that trust policy exploitable in the lab.

## Impact

The lab demonstrates administrator API key disclosure. In production, the impact depends on the data exposed by credentialed endpoints and the permissions attached to the key. A vulnerable sibling application can become a path to sensitive data on the main application even when the main endpoint uses HTTPS.

## Remediation

- **Allowlist complete origins.** Compare the scheme, hostname, and port against an explicit list of approved HTTPS origins. Avoid blanket trust for subdomains.
- **Limit credentialed CORS.** Enable it only on endpoints that require it. Keep sensitive account fields out of cross-origin responses whenever the feature does not need them.
- **Fix script execution on sibling applications.** Apply context-appropriate output encoding and serve trusted sibling applications over HTTPS.
- **Test browser-readable results.** Verify that unapproved origins cannot read authenticated responses and that approved integrations still work.
- **Revoke and rotate exposed keys.** Review relevant logs for use of the affected credentials.

## Key Takeaways

- An origin allowlist must account for the scheme as well as the hostname and port.
- The browser makes separate decisions about sending credentials and exposing the response to script.
- Validate the trust granted to each sibling origin and the sensitive endpoints it can read.

## References

- [PortSwigger Web Security Academy — CORS vulnerability with trusted insecure protocols](https://portswigger.net/web-security/cors/lab-breaking-https-attack)
- [PortSwigger Web Security Academy — Cross-origin resource sharing](https://portswigger.net/web-security/cors)