# Blind OS command injection with time delays

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Blind OS command injection / Timing side channel

## Lab Objective

Demonstrate that the feedback handler can execute an unintended operating-system command even when the HTTP response contains no command output. The lab’s success condition is a 10-second delay in the feedback response.

## Vulnerability Overview

The feedback handler passes user-controlled input into a server-side command. If the shell interprets part of that input as command syntax, the input can affect what the server executes beyond the intended feedback operation.

The injection is **blind** because the application does not include the command’s output in its HTTP response. The response time provides a separate signal. If the handler waits for the process to finish, a delay in that process also delays the HTTP response. An otherwise ordinary response can therefore carry evidence of unintended execution through its timing.

## Methodology

1. **Establish a feedback baseline.** Capture ordinary submissions in **Burp Suite → Proxy → HTTP history**. Record the response status, body, and elapsed time across several requests so you have an idea of normal variation.
2. **Trace the execution boundary.** In a defensive code review, follow the feedback fields into process creation. Identify whether the handler constructs a shell command, which values become arguments, and whether the request waits for the process to exit.
3. **Evaluate the timing evidence.** Compare the documented delay with the baseline. A single slow request can result from network jitter, application load, or a timeout. Process logs or traces, where available, help establish what caused the delay.
4. **Record the outcome separately.** A timing capture documents the observed latency. A **Solved** badge confirms that PortSwigger accepted the result for that run.

## Exploitation Steps

PortSwigger’s scenario demonstrates that feedback input affects a backend command and delays completion of the HTTP request. The response body does not display command output. The observable effect is the additional time before the server responds.

The useful comparison is between a normal feedback submission and the delayed response. Report the measured difference alongside the baseline. If the only evidence is one slow response, describe it as a timing anomaly until it can be attributed to the backend process.

## Payloads

The security-relevant input is the feedback data that reaches process execution. The following cases describe defensive regression tests for that boundary.

| Test case | Expected secure behavior |
| --- | --- |
| Ordinary feedback submission | Complete the intended feedback operation. |
| Feedback contains punctuation or unexpected characters | Treat the input as data or reject it under the documented field rules. |
| Handler invokes an approved subprocess | Run only the fixed executable with structured arguments and shell interpretation disabled. |
| Approved subprocess exceeds its execution limit | Terminate the process and handle the timeout predictably. |

## Screenshots

<!-- Add a Burp capture showing the ordinary feedback response time and the delayed response time. -->
<!-- Add the Solved badge if available. Redact session cookies and any personal feedback details. -->

## Root Cause

The feedback handler lets untrusted input cross from application data into shell command interpretation. Waiting for the backend process makes the effect visible through response latency. The execution flaw remains even when the application suppresses command output.

## Impact

The lab demonstrates unintended server-side command execution through a measurable delay. In production, the process’s operating-system permissions determine what else that execution could affect, including accessible files, application data, and network resources.

## Remediation

- **Remove shell execution from the feedback flow.** Use a library or service API to perform the intended operation directly.
- **Pass structured arguments if a subprocess is required.** Invoke a fixed executable with shell interpretation disabled. Validate inputs and guard against values being interpreted as executable options.
- **Restrict the process.** Use a least-privilege service account and set execution time limits.
- **Verify process behavior in regression tests.** Confirm that legitimate feedback still works and that user-controlled text cannot alter the executable, supply unapproved options, or start additional processes.

## Key Takeaways

- Blind command injection can affect response timing without returning command output.
- Compare against a baseline and use process telemetry where available to distinguish execution from ordinary latency.
- Fix the boundary where user-controlled data reaches process execution.

## References

- [PortSwigger Web Security Academy — Blind OS command injection with time delays](https://portswigger.net/web-security/os-command-injection/lab-blind-time-delays)
- [PortSwigger Web Security Academy — OS command injection](https://portswigger.net/web-security/os-command-injection)