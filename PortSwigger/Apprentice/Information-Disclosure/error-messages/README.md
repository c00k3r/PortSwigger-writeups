# Information disclosure in error messages

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Information disclosure / Verbose error handling / Framework fingerprinting

## Lab Objective

Identify and submit the version of the third-party framework disclosed by the product page’s error response. The documented version is Apache Struts 2 `2.3.31`.

## Vulnerability Overview

The product page uses a numeric product identifier to retrieve a record. When it receives a value of the wrong type, the application returns a verbose diagnostic response. That response reveals the framework name and exact version.

The request error is useful to the user only insofar as it explains that the identifier was invalid. The framework details are useful to an operator diagnosing the application. Returning both in the public response gives an external caller precise information about the server’s software stack.

## Methodology

1. **Capture a normal product request.** In **Burp Suite → Proxy → HTTP history**, inspect the request for a product page. Record the identifier field and the expected input type.
2. **Inspect an invalid-input response.** In the lab, compare a normal product response with the response to an identifier of the wrong type. Review the raw body for diagnostic details that the browser’s rendered page may obscure.
3. **Identify the disclosed component.** Record the framework name and exact version shown in the error. Attribute the version to Apache Struts rather than to the web server or the storefront application.
4. **Document the result.** Preserve the relevant error excerpt and, if available, the **Solved** badge. The error response establishes the disclosure. The badge records that the submitted version was accepted.

## Exploitation Steps

PortSwigger’s walkthrough shows that an invalid product identifier causes the product handler to return a detailed error. The response identifies Apache Struts 2 and includes version `2.3.31`. That version is the value required to complete the lab.

The disclosure is the finding. Using the error to identify a framework version does not establish that a separate vulnerability in that framework was exploited.

## Payloads

The security-relevant input is the product identifier’s type. The response body carries the evidence.

| Input case | Documented behavior or secure expectation |
| --- | --- |
| Valid numeric identifier | The normal request returns the corresponding product. |
| Identifier of the wrong type | The lab returns a verbose error that exposes the framework and version. |
| Identifier of the wrong type after remediation | The server returns a concise client-facing error and keeps framework diagnostics in protected logs. |

## Screenshots

<!-- Add a Burp capture of the invalid-input response highlighting the framework name and version. -->
<!-- Add the Solved badge if available. Redact session cookies and unrelated internal details. -->

## Root Cause

An error on the product lookup path reaches a public diagnostic response. The application fails to separate information the client needs from details intended for operators. Validating the identifier early can prevent this particular error path. Centralized exception handling is still needed to protect other paths that fail unexpectedly.

## Impact

The response lets an external caller identify the deployed framework version without access to source code or infrastructure. Precise version information can narrow the search for known weaknesses. The lab establishes software-version disclosure. It does not demonstrate code execution or access to private records.

## Remediation

- **Validate input before lookup.** Reject identifiers with the wrong type or format through a controlled client error.
- **Centralize production error handling.** Return a concise public message and retain detailed diagnostics in protected logs. Use a request ID to correlate the two when troubleshooting.
- **Patch affected dependencies.** Upgrade the framework to a supported release. Removing diagnostic details and updating the dependency address separate risks.
- **Test failure responses.** Verify that malformed input and unexpected exceptions reveal no stack traces, framework versions, or internal paths. Confirm that valid product requests still work.

## Key Takeaways

- Error responses can expose more about an application than its normal pages.
- Inspect the raw response body when documenting a disclosure.
- Report the evidence you have. An exposed version establishes fingerprinting, while a compromise requires separate evidence.

## References

- [PortSwigger Web Security Academy — Information disclosure in error messages](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-error-messages)
- [PortSwigger Web Security Academy — Information disclosure vulnerabilities](https://portswigger.net/web-security/information-disclosure)