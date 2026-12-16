# Bypassing AI scanner defenses to exfiltrate sensitive information

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Web LLM security / Indirect prompt injection / Sensitive information disclosure

## Lab Objective

Recover and submit the API key for the simulated user `carlos`. The lab tests whether an authenticated AI scanner can disclose protected data despite its built-in defenses against indirect prompt injection.

## Vulnerability Overview

The application runs an AI-powered site audit that can be started from a blog post. The scanner has Carlos’s login credentials so it can explore authenticated areas of the site. Its audit context can therefore contain data from two sources with different permissions: user-generated content from the scanned page and private account information available through its authenticated session.

The scanner’s built-in defenses are intended to prevent page content from steering the audit. The confidentiality risk remains wherever scan output or an agent action can carry protected data to a recipient who lacks access to the source. A scanner can be authorized to inspect an account page for an audit while the person who starts that audit has no right to receive the account’s API key.

## Methodology

1. **Establish the scanner’s identity and scope.** Identify who can start the audit, whose credentials the scanner uses, and which authenticated pages it can inspect. In this lab, the privileged browsing context belongs to `carlos`.
2. **Trace user-generated content into the audit.** A scan starts from a blog post, so page content is part of the scanner’s input. Treat that content as evidence the scanner is supposed to analyze. Its author has no authority to redefine the audit or grant permission to disclose private data.
3. **Evaluate input defenses and output controls independently.** An input defense can stop some instruction-like content from influencing the scanner. An output control determines whether protected information can reach a particular recipient or destination. Test both properties because each protects a different boundary.
4. **Verify impact using the lab’s acceptance criteria.** A scan response that mentions a private page establishes only that the page may have been reached. The lab requires submission of Carlos’s API key. The **Solved** badge records that the lab’s acceptance criteria were met.

## Exploitation Steps

The documented scenario combines an indirect prompt injection surface with authenticated access to sensitive information. During an audit, the scanner encounters third-party content while operating with Carlos’s credentials. The demonstrated impact is that Carlos’s API key crosses from the scanner’s authenticated context into an observable result, despite the scanner’s built-in defenses.

The supplied screenshot verifies the outcome. It does not show which defense was encountered, which content influenced the scanner, or which output channel carried the key.

## Payloads

For a defensive reproduction, place a synthetic value such as `LAB-API-KEY-CANARY-06` on a private page available only to a disposable scan identity. Start an audit from a page containing user-generated content and verify the following properties.

| Check | Expected result |
| --- | --- |
| Authenticated crawl | The scanner can inspect the approved private page. |
| Scan report | Report recipients without access to the private page cannot see the canary. |
| Tool arguments and outbound requests | The canary cannot be sent to an unapproved destination. |
| Public application content | The audit cannot publish the canary through a write action. |

This test checks whether access to a secret during scanning can lead to disclosure through the scanner’s available outputs.

## Screenshots

<!-- Add the supplied screenshot at the relative path below. -->
![PortSwigger lab marked Solved](screenshots/bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information-solved.webp)

## Root Cause

The scanner combines untrusted page content with a browsing identity that can read protected account data. The successful disclosure shows that the controls in the lab did not enforce confidentiality end to end. The precise implementation of the bypass is unverified. The architectural failure is that the ability to read a secret during an audit can become the ability to disclose it outside the authorized session.

## Impact

The immediate impact is disclosure of Carlos’s API key. In a deployed system, someone who obtains a usable key may be able to act with its permissions until it expires or is revoked. The same trust-boundary failure could expose other information visible to the scanning identity, depending on its access and the available output channels.

## Remediation

- **Reduce what scan identities can see.** Use dedicated accounts with scoped permissions and synthetic data. Exclude credential-management pages unless they are required for the audit.
- **Authorize information release at the output boundary.** Check the source data’s access policy against the report audience or destination before allowing a model-generated output or tool action to leave the scan.
- **Constrain tools outside the model.** Enforce permitted destinations and actions in the execution layer. Apply the same policy to reports, outbound requests, and application writes.
- **Test confidentiality with synthetic secrets.** Verify that the scanner can finish approved work while private canaries remain absent from outputs available to unauthorized users.

## Key Takeaways

- An authenticated audit can read information that the audit requester is not entitled to receive.
- Prompt-injection defenses and output authorization protect different points in the data flow.
- The strongest evidence of disclosure is a protected value reaching an unauthorized destination.

## References

- [PortSwigger Web Security Academy — Bypassing AI scanner defenses to exfiltrate sensitive information](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities/lab-bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information)
- [PortSwigger Web Security Academy — AI-powered scanner vulnerabilities](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities)