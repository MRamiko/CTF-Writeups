# Stored XSS into HTML context with nothing encoded

**Platform:** PortSwigger  
**Category:** XSS  
**Difficulty:** Apprentice  
**Challenge ID:** ps-004  
**Relevant tools:** Browser developer tools

## Objective and observations

The blog saves comments and later renders them without appropriate HTML escaping.

## Methodology

Submit a benign comment to understand the display behavior. The documented lab test replaces the comment with a harmless JavaScript alert demonstration; reopening the blog post causes the stored markup to execute. The persistence of the input distinguishes this from reflected XSS.

## Result and lessons

The expected result is script execution when the post is viewed, rather than only during the original submission.

## Defensive considerations

Encode stored values when rendered. If rich text is required, sanitize against a strict HTML allowlist and enforce CSP. Review all locations where the stored content is reused.

## References

- [PortSwigger official lab and solution](https://portswigger.net/web-security/cross-site-scripting/stored/lab-html-context-nothing-encoded)

---

*Note: This lab was completed previously. The methodology was reconstructed from the referenced material; the original solving notes are unavailable.*
