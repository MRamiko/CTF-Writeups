# Reflected XSS into HTML context with nothing encoded

**Platform:** PortSwigger  
**Category:** XSS  
**Difficulty:** Apprentice  
**Challenge ID:** ps-003  
**Relevant tools:** Browser developer tools

## Objective and observations

The search feature reflects untrusted text into the HTML response without encoding it for its output context.

## Methodology

Search for a harmless marker and inspect where it is rendered. In the lab, a minimal script element invoking the browser's alert function demonstrates that the value is interpreted as active markup rather than text. Compare the raw response with the browser DOM to identify the reflection.

## Result and lessons

A browser alert is the lab's success signal. Reflected XSS requires a victim to load the crafted request; it does not persist by itself.

## Defensive considerations

Use context-aware HTML encoding and auto-escaping templates. Avoid raw HTML interpolation, and deploy CSP as a secondary layer.

## References

- [PortSwigger official lab and solution](https://portswigger.net/web-security/cross-site-scripting/reflected/lab-html-context-nothing-encoded)

---

*Documentation note: This challenge is recorded as previously completed in my account inventory. This write-up was reconstructed with AI-assisted research from the cited material, not from contemporaneous personal notes. The methodology describes the documented approach, not a verified record of my exact original steps; no new solve was performed for this write-up.*
