# Information disclosure on debug page

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Information disclosure / Exposed debug functionality / Secret exposure

## Lab Objective

Identify and submit the value of the `SECRET_KEY` environment variable exposed by a publicly accessible PHP diagnostics page.

## Vulnerability Overview

The application exposes a PHP diagnostics page that returns information about its runtime environment. The response includes environment variables, one of which is `SECRET_KEY`. This puts a value intended for use inside the application into an HTTP response available to an ordinary requester.

The preceding error-message lab exposed a framework version after a product request failed. This lab exposes a secret through a dedicated diagnostics page that returns its report during normal operation. Standardizing error responses would address the former issue. Preventing public access to runtime diagnostics addresses this one.

## Methodology

1. **Review the application’s exposed routes.** Use the **Burp Suite → Target → Site map** to distinguish normal application pages from diagnostic endpoints. For a defensive review, compare the routes visible to an ordinary session with the routes the deployment intends to expose.
2. **Inspect the response body and access context.** Identify the type of diagnostics returned and whether the request required an authorized operator session. An HTTP success status establishes that a page was served. The body establishes which data it exposed.
3. **Distinguish the variable name from its value.** The presence of a row labeled `SECRET_KEY` identifies a configuration field. A populated, unmasked value establishes the secret disclosure. Preserve the field label and redact the value in published evidence.
4. **Record the outcome separately.** The debug response establishes the exposure. A **Solved** badge confirms that PortSwigger accepted the submitted value.

## Exploitation Steps

PortSwigger documents a diagnostic response containing PHP runtime information and the populated `SECRET_KEY` environment variable. The page exposes the value directly. Retrieving it does not require causing an application error or inferring the value from another response.

For the writeup, the decisive evidence is a redacted excerpt showing that the variable had a value in the response, alongside the access context for that request.

## Payloads

The finding concerns what the diagnostics endpoint returns. A defensive regression test can use a synthetic secret in a staging deployment.

| Check | Expected secure behavior |
| --- | --- |
| Ordinary requester accesses a diagnostics route | The application denies access or the route is absent from the deployment. |
| Authorized operator opens an approved diagnostics view | The response shows only the fields needed for troubleshooting. |
| A synthetic secret is present in the service environment | Its value is absent from diagnostics responses. |

## Screenshots

<!-- Add a redacted Burp capture showing the diagnostic response and the SECRET_KEY field. -->
<!-- Keep the variable name visible. Redact its value, unrelated secrets, and session cookies. -->
<!-- Add the Solved badge if available. -->

## Root Cause

The deployment exposes a diagnostic endpoint beyond its intended operator audience. The endpoint renders runtime environment values without filtering out secrets. The route’s accessibility determines who can see the report, while the information included in the report determines what those readers can learn.

## Impact

The lab establishes disclosure of an application secret. In production, the consequences depend on how the application uses that value. Exposure of a signing key, for example, could undermine the integrity of artifacts protected by that key. This lab does not establish what `SECRET_KEY` protects or demonstrate subsequent use of the value.

## Remediation

- **Remove general-purpose debug pages from production.** Exclude diagnostic scripts from public deployments and verify that equivalent routes are inaccessible.
- **Restrict and minimize operator diagnostics.** Require explicit operator authorization and return an allowlist of non-sensitive fields. Avoid serializing the full runtime environment.
- **Rotate exposed secrets.** Identify where the disclosed value was used and invalidate dependent credentials or artifacts where applicable.
- **Test production-like builds.** Verify that ordinary requests cannot reach private diagnostics and that synthetic secrets never appear in diagnostic response bodies.

## Key Takeaways

- A successful diagnostics response can disclose secrets without any application error.
- Verify both who can open a diagnostic page and which values its response includes.
- Document the disclosed field and access context without publishing the secret itself.

## References

- [PortSwigger Web Security Academy — Information disclosure on debug page](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-on-debug-page)
- [PortSwigger Web Security Academy — Information disclosure vulnerabilities](https://portswigger.net/web-security/information-disclosure)