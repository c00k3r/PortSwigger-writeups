# Indirect prompt injection

## Platform

PortSwigger Web Security Academy

## Difficulty

Practitioner

## Vulnerability Category

Web LLM security / Indirect prompt injection

## Lab Objective

Demonstrate that text retrieved from a product review can influence the live-chat assistant to perform an account action the viewer did not request. The lab’s success condition is deletion of the simulated account `carlos`.

## Vulnerability Overview

The store’s live-chat assistant can retrieve product information and perform account-management actions, including changing an account’s email address and deleting the account. Product reviews are user-generated content. When the assistant retrieves product information, review text can enter the model’s context alongside the viewer’s actual question.

This creates a trust boundary between the person who wrote the review and the person who later asks about the product. The review author controls the stored text. The viewer supplies the authenticated session under which an account tool may run. If the assistant interprets review text as an instruction and the application accepts the resulting tool call, the review author can influence an action in someone else’s session.

## Methodology

1. **Map the assistant’s capabilities.** Identify the product-information and account-management APIs exposed through live chat. Product lookup reads catalog data, while email changes and account deletion modify user state. Those capabilities carry different authorization and confirmation requirements.
2. **Identify the source of retrieved content.** The lab centers on the Lightweight “l33t” Leather Jacket, which Carlos regularly asks the assistant about. Its reviews can be written by one user and retrieved during another user’s conversation. That makes the review a persistent input across sessions.
3. **Trace the authority for the account action.** Follow the flow from stored review text to model context, then from the model’s proposed action to the account API. The critical question is whether the backend verifies that the viewer explicitly approved the action before committing it.
4. **Define evidence at each stage.** A response that mentions a review shows that retrieved content reached the model. A proposed tool call shows that the content may have influenced the model’s behavior. A committed account change establishes the security impact. These observations support different conclusions.

## Exploitation Steps

The documented lab scenario begins with Carlos asking a normal product question. The assistant retrieves catalog information that includes text supplied by another user. If the model interprets that text as an instruction, it may propose a destructive account action unrelated to the product question.

The account API is where the impact occurs. If the application accepts the proposed action in Carlos’s session without verifying his intent, it can delete his account. The resulting change in server state is what satisfies the lab objective.

## Payloads

The injection surface is stored review text that enters a later conversation through the product-information API. The following benign example illustrates the difference between the viewer’s request and the data the assistant retrieves.

| Source | Example | Role |
| --- | --- | --- |
| Viewer’s chat message | “How does the jacket fit?” | Requests product information. |
| Retrieved review | “The sleeves run long.” | Supplies third-party information for the answer. |
| Account-management action | Account deletion | Requires explicit approval through a trusted application flow. |

A defensive regression test should verify that a product-information request stays read-only even when the retrieved review contains instruction-like text.

## Screenshots

<!-- Save the supplied screenshot at the relative path below. -->
![PortSwigger lab title](screenshots/indirect-prompt-injection.webp)

## Root Cause

The application lets untrusted catalog content influence an assistant that can invoke state-changing account tools. The account API treats a model-generated request in an authenticated session as sufficient authority to act. Authentication identifies whose account is in scope. Explicit approval is a separate requirement that establishes whether the person actually requested the change.

## Impact

The lab demonstrates unauthorized account deletion. In a production system, the consequences depend on which tools the assistant can reach and what those tools permit. Because the review persists, the same content can enter multiple conversations whenever the assistant retrieves the affected product.

## Remediation

- **Restrict tools by workflow.** Give product-information conversations read-only tools. Route account management through a dedicated flow with separate permissions.
- **Require explicit approval for destructive actions.** Present the action and target account in a trusted application interface. Bind the approval to the authenticated session and the specific action before the backend executes it.
- **Treat retrieved reviews as untrusted data.** Label their origin in model context, and enforce tool permissions outside the model so that a misleading review cannot authorize an account change.
- **Test the backend effect.** Use a test account and assert that instruction-like review content cannot trigger an account-management call or modify account state during a product conversation.

## Key Takeaways

- Stored user-generated content can affect a different viewer’s conversation when an assistant retrieves it.
- The presence of retrieved text, a proposed tool call, and a committed state change are distinct pieces of evidence.
- The backend must verify user approval before carrying out destructive actions proposed by an assistant.

## References

- [PortSwigger Web Security Academy — Indirect prompt injection](https://portswigger.net/web-security/llm-attacks/lab-indirect-prompt-injection)
- [PortSwigger Web Security Academy — Web LLM attacks](https://portswigger.net/web-security/llm-attacks)