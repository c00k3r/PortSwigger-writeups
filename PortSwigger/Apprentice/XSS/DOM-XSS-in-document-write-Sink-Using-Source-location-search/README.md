# Cross-Site Scripting: DOM XSS in `document.write` Sink Using Source `location.search`

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

DOM-Based Cross-Site Scripting (XSS) in an HTML Attribute Context (CWE-79)

## Lab Objective

Demonstrate that the search tracking code can cause JavaScript to execute in the browser. The lab uses a call to `alert()` as proof of execution.

## Vulnerability Overview

The search page runs client-side JavaScript that reads the URL's query string through `location.search`. The tracking code incorporates the search value into the `src` attribute of an image by building an HTML string and passing it to `document.write()`.

The search value is intended to be part of the tracking image's URL. Passing it through an HTML string puts it in two contexts at once. It is data inside a URL, and that URL sits inside a quoted HTML attribute. The lab's code fails to preserve the attribute boundary, so the browser can interpret part of the value as new markup.

The unsafe markup is created by JavaScript running in the page. That makes the live DOM particularly useful for understanding the lab. It shows the image element after the tracking code has run, including changes that may be absent from the original server response.

## Exploitation

**Source-to-sink flow**

```text
Source          location.search
Input           Search term from the page URL
Output context  Quoted src attribute of an image
Sink            document.write()
```

| Observation | What it establishes |
| --- | --- |
| An ordinary search marker appears inside the image's `src` attribute in the live DOM. | The tracking code carries user-controlled data from the query string into an HTML attribute. |
| Untrusted input can affect the structure of the generated markup. | The code fails to keep the search value within the intended attribute. |
| The lab shows an alert when the resulting markup is parsed. | The behavior reaches JavaScript execution in the page's origin. |

**Why it works**

`document.write()` feeds a string into the browser's HTML parser. The parser sees the entire string as markup and has no information about which characters came from the application's template and which came from the search term. Once the attribute boundary fails, the parser can construct elements outside the intended image tag. Those elements can carry executable behavior.

The tracking image is where the untrusted value enters the markup. Loading an image is incidental to the root cause, which is parsing a string containing untrusted data as HTML.

## Impact

- Opening a crafted URL can cause script to execute in the vulnerable site's origin through ordinary client-side rendering.
- Script running in that origin can read page content and make same-origin requests with the visitor's session. Server-side permissions determine which operations are available.
- A review limited to static templates or the initial HTML response can miss the flaw because JavaScript constructs the vulnerable markup in the browser.

## Remediation

- Replace `document.write()` with DOM APIs. Create the image using `document.createElement('img')` and set its `src` property directly so the browser receives a URL value without reparsing an HTML string.
- Build the tracking URL from a trusted base and add the search term with `URL.searchParams.set()`. This keeps the term within the intended query parameter, even when it contains URL delimiters.
- Add a browser regression test with an ordinary search marker and a value containing quotes and angle brackets. Verify that the page creates only the expected tracking image and that parsing its URL yields the original search term as a single parameter value.

## Key Takeaways

- Trace the full data flow. `location.search` supplies untrusted data, `document.write()` parses the assembled HTML, and the quoted attribute is the boundary that fails.
- URL encoding and HTML attribute handling protect different boundaries. Building the URL through a URL API and assigning it through a DOM property addresses both.
- Inspect the live DOM when client-side code builds elements. The initial response and the final DOM show different stages of the page's construction.

## Tools Used

- Web browser and the lab's search interface.
- Browser DevTools **Elements** panel to inspect the tracking image created at runtime.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink)