# Blind OS command injection with out-of-band interaction

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Blind OS command injection / Out-of-band DNS interaction

## Lab Objective

Demonstrate that unintended command execution in the feedback handler can cause an external DNS lookup. The lab is complete when Burp Collaborator records the lookup associated with the feedback submission.

## Vulnerability Overview

The feedback handler includes user-controlled input in a server-side command. The application does not return command output in the feedback response, and the lab provides no accessible location from which to retrieve redirected output.

An external DNS lookup supplies a separate observation channel. The browser receives the ordinary feedback response, while the Collaborator event records activity outside that HTTP exchange. A correlated lookup can demonstrate that processing the feedback caused a network effect even when the response body offers no useful evidence.

The previous lab exposed command output through a downloadable file. Here, the DNS event establishes an interaction. It does not establish that command output or other application data was transferred.

## Methodology

1. **Capture the normal feedback flow.** In **Burp Suite → Proxy → HTTP history**, record a legitimate feedback submission and its response. Note what the response reveals about processing the submission.
2. **Trace the command boundary.** In a defensive review, determine how feedback values reach process creation, whether a shell interprets those values, and which service identity runs the process.
3. **Correlate the two observations.** Record the submission timestamp and the Collaborator event type, timestamp, and correlation identifier. Distinguish DNS interactions from HTTP callbacks. Where server telemetry is available, use it to attribute the lookup to the feedback process. A DNS event may show the address of a recursive resolver rather than the initiating host.
4. **Record the final outcome.** The correlated lookup is the lab-specific evidence. A **Solved** badge documents that PortSwigger accepted the result for the run.

## Exploitation Steps

PortSwigger’s documented scenario links the feedback submission to an unintended external DNS lookup. The vulnerable command path runs on the server, and Burp Collaborator observes the resulting interaction independently of the original response.

The key evidence is the relationship between the feedback request and the DNS event. A successful feedback response alone establishes only that the application responded. The out-of-band event supplies evidence of the additional side effect.

## Payloads

The relevant evidence spans the feedback request, process execution, and DNS telemetry. A defensive regression test can check these boundaries in staging.

| Boundary | Expected secure behavior |
| --- | --- |
| Feedback input → process execution | User-controlled text cannot change which operation the server performs. |
| Feedback worker → DNS resolver | Feedback processing can resolve only destinations required by its documented workflow. |
| Rejected input → application state | The application logs the rejection without launching an unexpected process or generating an unintended outbound interaction. |
| Ordinary feedback submission | The intended feedback workflow succeeds under the restricted process and network policy. |

## Screenshots

<!-- Add the feedback exchange and the corresponding Collaborator DNS event. Preserve event type and timing. -->
<!-- Add the Solved badge if available. Redact session cookies and live correlation identifiers. -->

## Root Cause

The feedback handler allows untrusted data to influence shell execution. The process also has enough network access to trigger external DNS resolution. The first flaw enables unintended execution. The second makes it observable beyond the application’s own HTTP response.

## Impact

The lab demonstrates unintended command execution through a DNS side effect. In production, further impact would depend on the process’s permissions and network access. The observed DNS event alone does not establish that files were read, secrets were disclosed, or an outbound HTTP connection succeeded.

## Remediation

- **Remove shell interpretation from feedback processing.** Use a library or service API for the intended operation. If a subprocess is necessary, invoke a fixed executable with structured arguments and validate the arguments for that executable.
- **Restrict DNS and network egress.** Allow the feedback worker to communicate only with the services it needs. Include DNS resolver policy in that review because blocking outbound HTTP alone leaves DNS as a possible interaction channel.
- **Limit service permissions.** Run the feedback worker with a dedicated identity and minimal filesystem and network access.
- **Test both boundaries independently.** Verify that feedback cannot alter process execution and that the worker cannot generate unauthorized outbound interactions. Confirm that normal feedback still works.

## Key Takeaways

- Out-of-band evidence can reveal server-side effects that never appear in the original HTTP response.
- Correlate DNS events with application activity before attributing them to a process.
- Prevent command injection at the execution boundary. Use egress restrictions to limit its consequences.

## References

- [PortSwigger Web Security Academy — Blind OS command injection with out-of-band interaction](https://portswigger.net/web-security/os-command-injection/lab-blind-out-of-band)
- [PortSwigger Web Security Academy — OS command injection](https://portswigger.net/web-security/os-command-injection)