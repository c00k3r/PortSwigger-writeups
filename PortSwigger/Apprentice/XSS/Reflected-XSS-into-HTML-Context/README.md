# Cross-Site Scripting: Reflected XSS into HTML Context with Nothing Encoded

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

Reflected Cross-Site Scripting (XSS) in HTML Element Content (CWE-79)

## Lab Objective

Demonstrate that the search results page can execute JavaScript supplied through the search input. The lab uses a call to `alert()` as proof of execution.

## Vulnerability Overview

The search page echoes the submitted term into the HTML response for that search. Echoing the term lets the page show what the user searched for. The vulnerability is that the application inserts the term into HTML element content without encoding it for that context.

When the browser parses the response, it interprets raw markup as part of the document. The server intended to display a search term, but the browser can interpret that term as an element and execute script in the application's origin.

This is **reflected** XSS because the input comes back in the response to the same request. The lab does not require the application to save the input for later visitors.

## Exploitation

**Relevant input**

```text
Search term: <user-supplied text reflected in the results page>
```

**What the lab demonstrates**

| Observation | What it establishes |
| --- | --- |
| An ordinary search term appears in the results page. | The search input reaches the HTML response. Reflection alone can be legitimate. |
| The response includes user-controlled markup without HTML encoding. | The browser can interpret the input as document structure. |
| The browser executes JavaScript and displays an alert. | The reflected input crosses from data into executable content in the application's origin. |

**Why it works**

In HTML element content, a raw `<` followed by a valid tag name can start an element. When the response contains `&lt;` in the same position, the browser emits a literal `<` text character. It does not parse that decoded character a second time as the start of a tag.

```html
<!-- Safely encoded markup displays as text -->
<p>Search results for &lt;strong&gt;example&lt;/strong&gt;</p>
```

The alert establishes that script ran. The underlying security issue is that the script runs with the page's origin, where it can interact with the application under the browser's normal security rules.

## Impact

- Script running in the application's origin could read page content or same-origin responses available to the affected user.
- If the affected user is signed in, the browser could send authenticated requests initiated by the script. The application's permission checks still determine which actions are available to that user.
- `HttpOnly` limits direct JavaScript access to session cookies. The browser can still attach those cookies to authenticated requests, so the flag does not prevent XSS from acting through the user's session.

## Remediation

- Render the search term through the template engine's default HTML escaping. Review every location that reflects the input and use encoding appropriate to that location, since HTML text, attributes, and JavaScript have different parsing rules.
- If client-side code renders the term, assign it through `textContent` or an equivalent text-only API.
- Add a regression test using harmless markup such as `<strong>example</strong>`. Verify that the text appears literally and that the browser creates no `strong` element from the search term. Testing only for the presence of the term can miss the vulnerability.
- Use a restrictive Content Security Policy as an additional safeguard alongside correct output encoding.

## Key Takeaways

- Reflection is the data flow. XSS occurs when the browser interprets reflected data as executable content.
- Identify the output context before choosing an encoding rule. This lab places the search term in HTML element content.
- A useful regression test checks both what the user sees and what the browser parsed.

## Tools Used

- Web browser and the lab's search interface, as used in the official walkthrough.
- Browser developer tools can help distinguish the raw HTML response from the DOM the browser creates.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)