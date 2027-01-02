# Cross-Site Scripting: Reflected XSS into a JavaScript String with Angle Brackets HTML-Encoded

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Reflected Cross-Site Scripting (XSS) in a JavaScript String Literal (CWE-79)

## Lab Objective

Demonstrate that the blog's search query tracking code can execute JavaScript supplied through the search term. The lab uses a call to `alert()` as proof that the input reached executable code.

## Vulnerability Overview

The search response embeds the submitted term inside a quoted JavaScript string used for search query tracking. The application HTML-encodes angle brackets, but it does not preserve the JavaScript string boundary. A character that JavaScript recognizes as a closing quote can terminate the string early, causing the parser to treat subsequent characters as source code.

Two parsers are involved. The HTML parser identifies the existing script block, then the JavaScript parser interprets its contents. Encoding angle brackets addresses characters that matter to HTML parsing. The boundary that fails in this lab is the JavaScript string inside the script block.

## Exploitation

**Illustrative reflection context**

```javascript
const searchTerm = '[reflected search term]';
```

| Observation | What it establishes |
| --- | --- |
| An ordinary search marker appears between quotes in the response's tracking script. | The server reflects user input into JavaScript source. |
| Angle brackets are HTML-encoded, but the string boundary remains vulnerable. | The applied encoding does not account for all characters that affect JavaScript parsing. |
| The alert runs when the response is loaded. | The browser successfully parsed and executed code outside the intended string value. |

**Why it works**

The JavaScript engine parses the whole script before executing it. Ending a string early may simply produce a syntax error if the rest of the script no longer fits the language grammar. The lab's alert demonstrates a stronger result. The response remains valid JavaScript, and the engine executes behavior that the application intended to handle as data.

The earlier reflected attribute lab crosses a boundary in an HTML tag. This lab crosses a boundary inside JavaScript source. Inspecting the raw response shows which parser controls the boundary and which encoding the application needs.

## Impact

- Opening a crafted search URL can execute script in the blog's origin when the browser loads the response.
- Script can read page content and make same-origin requests using the visitor's session. The application's authorization checks determine which data and operations are available.
- A test that checks only whether HTML tags are escaped can miss this issue because the response already contains a legitimate script block.

## Remediation

- Keep the search term out of executable JavaScript source. For example, fetch tracking data as JSON from a separate endpoint, or read the search term from a DOM element that was rendered with context-appropriate escaping.
- If the application must embed data in an inline script, use a framework-provided serializer designed for that exact context. It must preserve the JavaScript value and prevent the serialized data from closing the surrounding HTML script element.
- Add regression tests with quotes, backslashes, line breaks, and angle brackets. Verify that the tracking code receives the original term as data and continues to run without syntax errors or unexpected behavior.

## Key Takeaways

- Find where the input lands in the raw response before choosing an encoding rule. HTML element content, quoted attributes, and JavaScript strings have different parsing rules.
- Inline scripts cross both an HTML boundary and a JavaScript boundary. A safe embedding method must account for both.
- A broken script can show that input affects parsing. The lab's alert confirms that the input can also affect execution.

## Tools Used

- Burp Suite Proxy and Repeater, as documented in the official walkthrough, to inspect how the search term appears in the raw response.
- A web browser to observe script execution and DevTools to inspect the tracking script and any parsing errors.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-string-angle-brackets-html-encoded)