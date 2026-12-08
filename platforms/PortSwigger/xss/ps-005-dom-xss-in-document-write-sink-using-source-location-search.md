# DOM XSS in document.write sink using source location.search

**Platform:** PortSwigger  
**Category:** XSS  
**Difficulty:** Apprentice  
**Challenge ID:** ps-005  
**Relevant tools:** Browser developer tools

## Objective and observations

A search-tracking script reads the URL query through location.search and inserts it into an image attribute via document.write.

## Methodology

Enter a unique marker, inspect the live DOM, and trace its path from the URL to the generated image element. The lab's documented proof closes the attribute context and introduces an SVG element with a harmless load-event alert. The critical finding is the unsafe browser-side source-to-sink flow.

## Result and lessons

The success signal is script execution in the browser. A server response can appear harmless even when the final DOM is vulnerable.

## Defensive considerations

Avoid document.write and unsafe HTML sinks. Construct elements with safe DOM APIs, validate URL values and assign plain text using textContent where appropriate.

## References

- [PortSwigger official lab and solution](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-document-write-sink)

---

*Documentation note: This challenge is recorded as previously completed in my account inventory. This write-up was reconstructed with AI-assisted research from the cited material, not from contemporaneous personal notes. The methodology describes the documented approach, not a verified record of my exact original steps; no new solve was performed for this write-up.*
