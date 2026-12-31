# Information disclosure in version control history

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Information disclosure / Exposed Git history / Credential exposure

## Lab Objective

Demonstrate that an earlier version of a configuration file can expose a credential that was removed from the current version. The lab’s success condition is signing in as `administrator` and deleting the simulated user `carlos`.

## Vulnerability Overview

Git retains earlier versions of tracked files. When a commit removes a password, the current file no longer shows it, but an earlier revision can still contain the original value. If the deployed website exposes the repository’s history, those earlier revisions become available outside the development team.

PortSwigger documents a commit titled `Remove admin password from config`. The commit records a change that removed the password from the current configuration. The older revision still holds the value, and the application still accepts it for administrator authentication.

The backup-files lab exposed a separate copy of the source. Here, the exposed material is the history of changes to the source. Reviewing only the current files would miss it.

## Methodology

1. **Compare the deployment with the source repository.** Identify which files the website needs to serve and whether version control data was included in the deployed artifact.
2. **Inspect the history in an authorized local copy.** Compare the configuration before and after the removal commit. The commit message indicates the purpose of the change. The file difference establishes what was actually removed.
3. **Separate exposure from credential validity.** An older revision can contain a password that is still active or one that was already rotated. The history establishes exposure. A separate authentication result establishes whether the credential remains usable.
4. **Record the final effect.** Preserve the commit summary and a redacted comparison. An authenticated administrator view establishes the privilege gained. The **Solved** badge records completion of the account-deletion objective.

## Exploitation Steps

The documented lab scenario begins with a deployment that exposes Git history. A previous configuration revision contains the administrator password even though a later commit removed it. The application still accepts the exposed credential, allowing administrator access. Deleting `carlos` completes the lab.

The finding has three distinct pieces of evidence: the exposed history, the outdated file containing a still-valid credential, and the administrative action accepted by the application.

## Payloads

The relevant evidence comes from the contents served by the deployment and the earlier revision. A defensive regression test can use a repository with a synthetic secret that exists only in history.

| Check | Expected secure behavior |
| --- | --- |
| Inspect the release artifact | It contains the application files needed for deployment and excludes Git history. |
| Request repository metadata through the public web server | The response contains no repository metadata or tracked file history. |
| Review the current file and earlier revisions | Secret scanning detects the synthetic credential even after a later commit removes it. |
| Validate a retired credential through an approved test | The retired credential is rejected after rotation. |

## Screenshots

<!-- Add the commit summary and a redacted file comparison. -->
<!-- Add the administrator view or the Solved badge if available. Redact credentials and session cookies. -->

## Root Cause

The release includes version control data within reach of the public web server. An earlier revision contains an administrator credential, and removing it from the current file did not invalidate it. These failures allow the deployment to disclose a password the application still trusts.

## Impact

The lab demonstrates administrator account compromise and deletion of another account. In production, exposed history can also reveal internal configuration, architecture, and other credentials. The impact of each credential depends on whether it is still valid and what permissions it grants.

## Remediation

- **Deploy from a clean build artifact.** Publish only the files the application needs. Exclude Git metadata and history, and verify that the public server does not serve them.
- **Rotate exposed credentials.** Treat a committed credential as exposed even after removing it from the current branch. Revoke the old value and review affected sessions.
- **Review historical revisions for additional exposure.** Include repository history in secret scanning and incident review. Evaluate retained copies and build artifacts as well as the main branch.
- **Check the deployed result.** Confirm that public requests return no version control data and that the retired credential is no longer accepted.

## Key Takeaways

- A removal commit changes the current file. Earlier revisions retain their own contents.
- Repository exposure and credential validity need separate evidence.
- Exclude development history from releases and rotate any credential found in it.

## References

- [PortSwigger Web Security Academy — Information disclosure in version control history](https://portswigger.net/web-security/information-disclosure/exploiting/lab-infoleak-in-version-control-history)