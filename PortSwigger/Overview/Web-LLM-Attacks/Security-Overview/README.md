# Web LLM Attacks — Security Overview

A web application can give a large language model access to tools that retrieve product information, manage accounts, run database queries, or browse a site. The model can propose actions based on a conversation or the content it reads. The application controls which actions run, whose permissions they use, and where the results go.

These labs examine what happens when those controls fail. The same chat interface can expose several different weaknesses, so identifying the component that caused the security impact is part of the investigation.

## How an LLM-Enabled Application Executes Actions

1. **Input enters the model context.** The application supplies the user’s message and may add retrieved content such as product reviews, blog comments, or web pages.
2. **The model proposes an action.** It can generate a text response or request a tool call with arguments derived from that context.
3. **The application executes the action.** A backend service, browser session, or HTTP client performs the operation under a particular identity and network scope.
4. **The application handles the result.** Tool output can be returned to the model, shown to the user, written into a report, or passed to another system.

The model can influence the proposed action. The execution layer must decide whether the action is authorized, and the output layer must decide whether the recipient can see the result.

## Vulnerability Classes

| Vulnerability | Where the boundary fails | What the lab series illustrates |
| --- | --- | --- |
| **Excessive agency** | A tool grants broader capabilities than the workflow requires. | A public chat assistant can reach a general-purpose database debugging tool with write access. |
| **Vulnerable backend tool** | The backend interprets an untrusted tool argument as executable syntax. | An LLM-accessible API contains an OS command injection flaw. The assistant is the path to the API, while the backend causes the command execution. |
| **Indirect prompt injection** | Third-party content influences decisions in a later conversation or scan. | A product review or scanned page can influence an action taken under a different user’s identity. |
| **Sensitive information disclosure** | Protected data moves from an authenticated context to a recipient who lacks access. | A scanner can read an account API key during a scan and disclose it outside that account’s session. |
| **Secondary infrastructure vulnerability** | An agent-generated request reaches a vulnerable component downstream. | A request influenced by scanned content can encounter a routing-based SSRF flaw that exposes an internal service. |

## Comparing the Chat and Scanner Labs

The live-chat labs start with a user interaction. The application gives the assistant tools such as product lookup or account management. The key questions are whose data the assistant can access and whether the current user authorized a proposed change.

The scanner labs start with an audit. The scanner may have dedicated credentials, an authenticated browser, or network access that the person starting the scan does not have. This makes two boundaries especially important. The scanner must stay within its execution scope, and the application must release findings only to recipients who are allowed to see the underlying data.

The final scanner lab adds a routing boundary. An approved initial connection can still lead to an unintended upstream if a proxy accepts untrusted routing metadata. Scanner permissions, network reachability, proxy routing, and backend authorization each affect the outcome.

## Assessment Methodology

1. **Establish a normal baseline.** Observe what an ordinary product lookup, account action, or site scan does. Identify the expected input, tool, and result before assessing unexpected behavior.
2. **Map input provenance.** Record which content came from the user, from another site user, or from a trusted application component. Retrieved content remains subject to the trust level of its original source.
3. **Identify effective permissions.** Determine whose identity executes each tool call, which resources it can reach, and which controls run at the backend. Separate read access from permission to change state.
4. **Trace the complete data path.** Follow the action from the model’s proposal through execution and any downstream routing. For disclosures, trace the result from the protected source to the recipient.
5. **Verify the effect independently.** An assistant message can describe an action that never ran. Use a confirmed backend state change, a controlled output, or the Academy’s **Solved** result as evidence of the outcome. A solved badge confirms completion and provides no detail about the exact request or tool call.

## Defensive Controls

| Layer | Control |
| --- | --- |
| **Model context** | Preserve the origin of retrieved content and present it as data. Treat model-generated tool calls as proposals. |
| **Tool execution** | Expose narrowly scoped tools with typed inputs. Enforce authorization server-side using the current caller and the target resource. |
| **Sensitive actions** | Require explicit approval through a trusted application flow. Bind approval to the specific action and account. |
| **Backend services** | Keep untrusted arguments out of SQL and shell syntax. Give service identities only the permissions they need. |
| **Scanner and network** | Use scoped scan identities. Enforce destination rules outside the model, apply them after redirects, and restrict proxy routes to approved upstreams. |
| **Outputs and reports** | Check recipient permissions before publishing findings or sending data elsewhere. Use synthetic secrets in regression tests to verify that protected data stays within its allowed audience. |

## Lab Writeups

| Lab | Difficulty | Main takeaway |
| --- | --- | --- |
| [Exploiting LLM APIs with excessive agency](lab-01-exploiting-llm-apis-with-excessive-agency.md) | Apprentice | A public assistant’s tool permissions should match the task it serves. |
| [Exploiting vulnerabilities in LLM APIs](lab-02-exploiting-vulnerabilities-in-llm-apis.md) | Practitioner | Validate tool arguments at the backend, where their effects occur. |
| [Indirect prompt injection](lab-03-indirect-prompt-injection.md) | Practitioner | A stored product review can affect a different user’s conversation. |
| [Exploiting AI agents to perform destructive actions](lab-04-exploiting-ai-agents-to-perform-destructive-actions.md) | Apprentice | Authenticated scanning needs execution limits on account changes. |
| [Exploiting AI agents to exfiltrate sensitive information](lab-05-exploiting-ai-agents-to-exfiltrate-sensitive-information.md) | Apprentice | Permission to read a secret during a scan does not grant permission to disclose it. |
| [Bypassing AI scanner defenses to exfiltrate sensitive information](lab-06-bypassing-ai-scanner-defenses-to-exfiltrate-sensitive-information.md) | Practitioner | Enforce output authorization independently of prompt-injection defenses. |
| [Exploiting AI agents to trigger secondary vulnerabilities](lab-07-exploiting-ai-agents-to-trigger-secondary-vulnerabilities.md) | Practitioner | Evaluate the scanner’s request policy and downstream routing together. |

## References

- [PortSwigger Web Security Academy — Web LLM attacks](https://portswigger.net/web-security/llm-attacks)
- [PortSwigger Web Security Academy — AI-powered scanner vulnerabilities](https://portswigger.net/web-security/llm-attacks/ai-powered-scanner-vulnerabilities)
- [OWASP — AI Agent Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/AI_Agent_Security_Cheat_Sheet.html)