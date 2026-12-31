# Blind OS command injection with out-of-band data exfiltration

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Blind OS command injection / Out-of-band data exfiltration over DNS

## Lab Objective

Demonstrate that the feedback handler can execute an unintended command and disclose its output through a channel outside the original HTTP exchange. The lab’s success condition is submitting the operating-system username under which the vulnerable process runs.

## Vulnerability Overview

The feedback handler passes user-controlled details into a shell command. Its HTTP response does not include command output, and the lab provides no accessible location from which to retrieve redirected output. An ordinary-looking feedback response therefore reveals little about what happened on the server.

The lab uses DNS as a separate observation channel. In the preceding out-of-band interaction lab, a correlated DNS event was enough to satisfy the objective. Here, the lookup carries a value derived from command output. The difference is between observing that a server-side action occurred and observing that data left the server as a result.

## Methodology

1. **Record a normal feedback submission.** In Burp Suite’s **Proxy → HTTP history**, note the submission time, response status, and body. This establishes what the application ordinarily returns to the requester.
2. **Trace process execution and egress separately.** In a defensive review, identify where feedback data enters process creation. Then review which DNS resolvers the service can reach and which queries those resolvers allow.
3. **Correlate the evidence.** Record the application event and the corresponding DNS event by timestamp and interaction identifier. A resolver’s source address may identify an intermediary. Process or resolver telemetry can help attribute the lookup to the feedback worker.
4. **Identify what was disclosed.** The relevant evidence is a DNS event carrying the operating-system identity. An event with no server-derived value establishes interaction only. The **Solved** badge records whether the Academy accepted the submitted username.

## Exploitation Steps

In PortSwigger’s documented scenario, feedback processing reaches a vulnerable shell execution path. The resulting operating-system username appears in an external DNS interaction rather than in the feedback response. Submitting that username completes the lab.

The evidence spans two channels. The feedback exchange identifies the application action under review. The correlated DNS event contains the disclosed value. Retaining both makes it possible to explain the finding without relying on the HTTP response alone.

## Payloads

The security-relevant evidence is the data carried by the outbound event. A defensive regression test can use a synthetic value in staging and verify each boundary independently.

| Boundary | Expected secure behavior |
| --- | --- |
| Feedback input → process execution | Feedback fields cannot alter the operation performed by the service. |
| Feedback worker → DNS | The worker can resolve only destinations needed for its configured workflow. |
| Internal data → outbound telemetry | Synthetic private values stay out of external DNS queries and other outbound requests. |
| Normal feedback flow | Legitimate feedback still succeeds under the restricted execution and network policies. |

## Screenshots

<!-- Add a redacted feedback exchange and the correlated Collaborator DNS event. -->
<!-- Preserve the event type and timing. Redact live callback identifiers and session cookies. -->
<!-- Add the Solved badge if available. -->

## Root Cause

The feedback handler allows untrusted input to affect shell execution. The service also has DNS access that permits data to leave through outbound lookups. Fixing command construction removes the execution flaw. Restricting DNS egress limits what the process can disclose if another execution flaw exists.

## Impact

The lab discloses the operating-system username of the service process. In production, the same weakness could expose other data readable by that process. The demonstrated username disclosure establishes a confidentiality impact. It does not establish that credentials or files were accessed in this run.

## Remediation

- **Remove shell interpretation from feedback processing.** Use an application library or dedicated API for the intended task. If a subprocess is required, use a fixed executable, structured arguments, and validation appropriate to that executable.
- **Restrict DNS egress.** Force the worker to use approved resolvers and enforce a destination policy appropriate to the service. Review DNS separately from outbound HTTP.
- **Apply least privilege.** Limit the feedback process’s access to files, secrets, and network services.
- **Test execution and disclosure independently.** Verify that unexpected input cannot alter process execution and that synthetic private values never reach external telemetry.

## Key Takeaways

- An outbound lookup shows that an interaction occurred. A lookup carrying a server-derived value demonstrates disclosure.
- The response that triggered the action and the channel that revealed its effect can be different.
- Command safety and DNS egress policy address separate parts of the failure.

## References

- [PortSwigger Web Security Academy — Blind OS command injection with out-of-band data exfiltration](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band-data-exfiltration)
- [PortSwigger Web Security Academy — OS command injection](https://portswigger.net/web-security/os-command-injection)