# Business Logic Vulnerabilities: Inconsistent Security Controls

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Business Logic Flaw — Incorrect Authorization (CWE-863)

## Lab Objective

Use a regular account to gain access to the employee-only admin panel. The lab marks completion when the user `carlos` is deleted through that panel.

## Vulnerability Overview

The application verifies email ownership during registration. A new account becomes active after its owner follows a confirmation link sent to the registered mailbox. This proves control of the email address used at registration.

The account settings page also lets users change their email address. That workflow updates the address without requiring proof of ownership of the replacement mailbox. The admin panel then uses the domain of the account's current email address to determine whether the user qualifies as a DontWannaCry employee.

The flaw spans three workflows. Registration establishes trust in one address, profile editing can replace that address without re-verification, and authorization relies on the replacement value. The application ends up granting employee privileges based on an address the account holder has never proved they control.

## Exploitation

**Relevant account field**

```text
email=<replacement email address>
```

| Application behavior | Security significance |
| --- | --- |
| The admin panel denies access to ordinary users and indicates that access is reserved for DontWannaCry users. | The application has an authorization check. Employee status is the condition it uses to grant access. |
| Registration requires email confirmation. | The confirmation establishes ownership of the original mailbox. |
| Account settings accept an email change without confirming ownership of the new mailbox. | The current email can change independently of the evidence gathered at registration. |
| Admin access depends on the domain of the current profile email. | A user-controlled profile change can affect a privileged authorization decision. |

**Why it works**

The admin panel effectively treats a company-looking profile email as proof of employment. The email confirmation from registration applies only to the original address. Once the current address and the verified address diverge, the application has no basis for using the current address to grant employee access.

The ability to delete `carlos` demonstrates that the flaw reaches an administrative operation. The impact goes beyond whether an admin link appears in the interface.

## Impact

- An ordinary user can gain employee-only privileges through a self-service account workflow.
- In the lab, those privileges allow the user to delete another account.
- In a production application with the same design, the impact would depend on the operations available to the role, such as viewing internal records or managing user accounts.

## Remediation

- Determine employee status from an authoritative source, such as an enterprise identity provider or a managed directory. Map that status to server-managed permissions.
- Store a replacement email as pending until the user confirms control of the new mailbox. Bind the confirmation to the exact replacement address and the account requesting the change.
- Check the required permission on every administrative endpoint, including endpoints that perform destructive actions.
- Add regression tests that cover a regular account with a confirmed personal email, an unverified replacement with a corporate domain, and a verified email change that leaves the account's administrative permissions unchanged.

## Key Takeaways

- Email verification applies to a specific address. Account activation does not establish ownership of future profile values.
- Review every workflow that can modify data used in an authorization decision. Registration and account settings must enforce consistent rules wherever they affect the same security property.
- Employee status and administrative permission are separate decisions. Each should come from a source the user cannot edit through their profile.

## Tools Used

- Burp Suite Target and Content Discovery, as documented in the official lab walkthrough.
- Web Security Academy's built-in email client, which receives the registration confirmation.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-security-controls)