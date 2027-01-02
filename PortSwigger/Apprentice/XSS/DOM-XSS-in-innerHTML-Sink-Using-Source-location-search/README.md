# Cross-Site Scripting: DOM XSS in `innerHTML` Sink Using Source `location.search`

## Platform

PortSwigger Web Security Academy

## Difficulty

Apprentice

## Vulnerability Category

DOM-Based Cross-Site Scripting (XSS) in HTML Element Content (CWE-79)

## Lab Objective

Demonstrate that the blog's search page can execute JavaScript when its client-side code renders a search term from the URL. The lab uses a call to `alert()` as proof of execution.

## Vulnerability Overview

The search page reads the search term from `location.search` and assigns it to the `innerHTML` property of a `div`. The search term is meant to tell readers what they searched for. Assigning it to `innerHTML` instead tells the browser to parse it as an HTML fragment and replace the `div`'s contents with the resulting nodes.

The trust boundary is crossed in the browser, where data from the URL becomes document structure. In the earlier `document.write()` lab, the search term first lands inside a tracking image's `src` attribute. Here, the search term supplies the contents of the `div` directly. The browser can therefore create new child elements from the input without an existing attribute boundary being crossed.

## Exploitation

**Source-to-sink flow**

```text
Source          location.search
Input           Search term from the URL query string
Sink            innerHTML assignment
Output context  HTML fragment inside the search display div
```

| Observation | What it establishes |
| --- | --- |
| Client-side code takes the search term from the URL and displays it in the page. | The query string supplies data to the search display. |
| The browser creates an element from the supplied content inside the search display. | The assignment parses the search term as markup. |
| A resource-load error on the inserted element triggers a handler that calls `alert()`. | The parsed markup can cause JavaScript execution in the blog's origin. |

**Why it works**

Browsers generally do not execute `<script>` elements inserted through `innerHTML`. However, the HTML fragment can still contain elements with inline event handlers. In this lab, the browser creates an image element, attempts to load its resource, and fires an error event when the load fails. The handler attached to that event produces the alert.

This distinction matters in code review. Checking only for inserted `<script>` elements misses behavior that the browser can trigger through events on other elements.

## Impact

- Opening a crafted search URL can trigger JavaScript execution during normal rendering of the search page.
- Script running in the blog's origin can read page content and make same-origin requests using the visitor's session. The application's authorization checks determine which data and operations are available.
- A review limited to the raw HTTP response can miss the vulnerable markup because the client's `innerHTML` assignment creates it at runtime.

## Remediation

- Render the search term through `textContent` so the browser creates text rather than parsing an HTML fragment.

```javascript
searchDisplay.textContent = searchTerm;
```

- If the search UI highlights matching text, create the highlight elements with DOM APIs and populate their contents with text. Keep the application's element structure separate from the user's search term.
- Add a browser regression test using harmless markup such as `<strong>example</strong>`. Verify that the full string appears as literal text and that the search display contains no `strong` child element.

## Key Takeaways

- `location.search` supplies untrusted data. The choice of DOM API determines whether the browser displays that data as text or interprets it as markup.
- `innerHTML` can introduce executable behavior through event handlers even when inserted script elements are inert.
- A useful regression test checks both the displayed text and the DOM structure the browser created.

## Tools Used

- Web browser and the Web Security Academy search interface, as used in the official lab walkthrough.
- Browser DevTools **Sources** and **Elements** panels can help trace the `innerHTML` assignment and inspect the resulting DOM.

## Disclaimer

Educational lab write-up. Only test systems you own or have permission to assess.

[Official PortSwigger lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-innerhtml-sink)