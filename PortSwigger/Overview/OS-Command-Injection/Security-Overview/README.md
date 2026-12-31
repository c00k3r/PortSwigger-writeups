# OS Command Injection — Security Overview

**Platform** · PortSwigger Web Security Academy  
**Coverage** · Four labs on blind execution, timing, output redirection, and out-of-band evidence

OS command injection occurs when an application lets untrusted input change the operating-system command it executes. A common cause is building a shell command from request fields and passing the resulting string to a shell. The shell can interpret some of that input as executable syntax. The command runs with the permissions of the application’s service account.

In the labs in this series, the vulnerable feature is a feedback form. The underlying flaw stays the same across all four labs. What changes is the **evidence available to confirm execution**.

## Direct and Blind Command Injection

In direct command injection, the application returns command output in the same HTTP response. In blind command injection, that response omits the output. The resulting effect can still be visible in response timing, a file served by another handler, or an external network event.

| Evidence channel | What the lab demonstrates | What the evidence establishes |
| --- | --- | --- |
| **Time delay** | Backend execution delays the feedback response. | A repeatable delay supports an execution finding when compared with normal latency and attributed to the backend process. |
| **Output redirection** | Command output is written to a file that another application feature can serve. | The retrieved contents establish what was disclosed. File and process telemetry can link the output to its source. |
| **Out-of-band interaction** | An external service records a DNS lookup associated with the feedback submission. | A correlated event establishes an outbound interaction. Process attribution requires additional evidence where multiple components could have caused it. |
| **Out-of-band data exfiltration** | The DNS interaction carries the operating-system username. | The event establishes that a server-derived value crossed the application’s network boundary. |

## Assessment Methodology

1. **Capture an ordinary request.** In **Burp Suite → Proxy → HTTP history**, record a normal feedback submission, its response body, and its elapsed time. This gives you a baseline for what the application normally returns.
2. **Trace input to the process boundary.** In a code review, identify how request fields reach process creation. Record whether the application invokes a shell, which executable it runs, and which service identity performs the work.
3. **Separate execution from disclosure.** A timing difference, an outbound lookup, and recovered data support different conclusions. State what each observation establishes and use process, filesystem, or resolver telemetry to corroborate it where available.
4. **Report the demonstrated impact.** These labs establish outcomes such as a delay, an outbound interaction, or disclosure of the operating-system username. Broader impact depends on the service account’s access to files, secrets, and network resources.

## Remediation Priorities

| Control | What to implement |
| --- | --- |
| **Remove unnecessary subprocesses** | Use an application library or dedicated service API for the intended operation. |
| **Avoid shell interpretation** | If a subprocess is required, invoke a fixed executable with a structured argument list and shell interpretation disabled. Validate arguments for that executable, including values it could interpret as options. |
| **Limit filesystem access** | Run the worker with minimal permissions. Keep temporary files and process output outside web-served directories. |
| **Restrict network egress** | Limit outbound connections to approved destinations. Include DNS resolver access in the policy. |
| **Verify the fix** | Test that normal feedback still works and that unexpected input cannot change the executable, add unapproved options, or produce unauthorized file or network effects. |

Fix the command construction first. Filesystem isolation and egress restrictions reduce the impact if an execution flaw remains.

## Lab Writeups

| Lab | Difficulty | Main takeaway |
| --- | --- | --- |
| [Blind OS command injection with time delays](blind-os-command-injection-with-time-delays.md) | Practitioner | Compare response timing against a baseline and attribute the delay to the backend. |
| [Blind OS command injection with output redirection](blind-os-command-injection-with-output-redirection.md) | Practitioner | A separate file-serving feature can disclose output from a blind execution path. |
| [Blind OS command injection with out-of-band interaction](blind-os-command-injection-with-out-of-band-interaction.md) | Practitioner | A correlated DNS event can establish an outbound side effect. |
| [Blind OS command injection with out-of-band data exfiltration](blind-os-command-injection-with-out-of-band-data-exfiltration.md) | Practitioner | An outbound interaction that carries a server-derived value establishes disclosure. |

## References

- [PortSwigger Web Security Academy — OS command injection](https://portswigger.net/web-security/os-command-injection)