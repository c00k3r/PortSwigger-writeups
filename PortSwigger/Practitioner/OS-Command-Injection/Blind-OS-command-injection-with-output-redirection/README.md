# Blind OS command injection with output redirection

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Blind OS command injection / Command output disclosure through a web-readable file

## Lab Objective

Demonstrate that a blind command injection flaw can disclose command output through a separate application feature. The lab’s success condition is retrieving the output that identifies the operating-system account running the command.

## Vulnerability Overview

The feedback handler includes user-supplied details in a shell command. The HTTP response to the feedback submission does not include the command’s output, which makes the injection blind at that endpoint.

The application also has an image-serving feature. The process handling feedback can write to a directory that the image-serving feature reads. That overlap creates a second channel: command output can be written to a file and retrieved in a separate HTTP response.

The preceding time-delay lab used latency as evidence of execution. Here, the retrieved file contains the output itself. A delay can support the inference that a process ran. Verified output provides evidence of what that process returned.

## Methodology

1. **Capture both normal workflows.** In **Burp Suite → Proxy → HTTP history**, inspect an ordinary feedback submission and a normal image request. Record what each response returns and which component is responsible for it.
2. **Trace feedback data into process execution.** In a defensive code review, identify where feedback fields enter the command construction, whether a shell interprets them, and which operating-system identity runs the process.
3. **Compare filesystem permissions with serving rules.** Identify which directories the feedback process can write to and which directories the image handler can serve. Review the effective permissions, including shared groups and mounted volumes.
4. **Verify the source of the retrieved content.** A successful file response shows that the server returned bytes. The contents must also be attributable to the feedback-triggered process. In staging, use a harmless marker and correlate the file creation and retrieval through application or filesystem logs.

## Exploitation Steps

PortSwigger’s documented scenario links two requests. The feedback request reaches the vulnerable shell execution path. The resulting output is written to a location that the image-serving feature can read. A later file request returns the operating-system username in its body.

The disclosure occurs in the file response. A successful feedback submission alone establishes neither command execution nor disclosure. The recovered contents establish what was exposed, and the **Solved** badge can confirm completion of a specific run.

## Payloads

The security-relevant evidence spans process execution, filesystem access, and HTTP file delivery. These checks can be used to verify a fix in staging.

| Boundary | Defensive regression check |
| --- | --- |
| Feedback input → process execution | Verify that user-supplied text cannot change the operation the process performs. |
| Feedback process → image directory | Verify that the feedback service cannot create or modify files in directories served by the application. |
| Image handler → response body | Verify that the handler serves only approved assets and rejects files outside that set. |
| Legitimate workflows | Confirm that users can still submit feedback and load approved images. |

## Screenshots

<!-- Add redacted Burp captures of the feedback response and the separate file response. -->
<!-- Add the Solved badge if available. Redact session cookies and unrelated file contents. -->

## Root Cause

The feedback handler allows untrusted input to affect shell execution. The process also has write access to a directory whose contents can be served over HTTP. The command-construction flaw enables unintended execution. The overlapping write and serving permissions make its output retrievable.

## Impact

The lab demonstrates disclosure of the operating-system username. In production, the same execution capability could expose files or configuration readable by the service account. The ability to write into a web-served directory could also let the process alter content delivered to other users.

## Remediation

- **Remove shell interpretation from feedback processing.** Use a library or dedicated service API. If a subprocess is required, invoke a fixed executable with structured arguments and validate them for that executable.
- **Separate writable storage from served assets.** Remove feedback-service write access to image directories. Keep temporary files and process output outside web-served paths.
- **Restrict file delivery.** Resolve requests against an approved asset store or manifest. Return only files intended for publication.
- **Test both controls independently.** Verify that feedback cannot influence command execution and that the delivery handler cannot serve unapproved files, even if another process creates them.

## Key Takeaways

- Blind execution can produce observable output through a separate feature.
- A directory writable by one service and readable through HTTP creates a disclosure path.
- Fix command construction and filesystem isolation independently.

## References

- [PortSwigger Web Security Academy — Blind OS command injection with output redirection](https://portswigger.net/web-security/os-command-injection/lab-blind-output-redirection)
- [PortSwigger Web Security Academy — OS command injection](https://portswigger.net/web-security/os-command-injection)