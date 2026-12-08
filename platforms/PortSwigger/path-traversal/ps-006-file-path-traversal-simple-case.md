# File path traversal, simple case

**Platform:** PortSwigger  
**Category:** Path traversal  
**Difficulty:** Apprentice  
**Challenge ID:** ps-006  
**Relevant tools:** Burp Suite Repeater

## Objective and observations

The image-serving endpoint takes a filename from the request and does not confine the resulting filesystem path to the image directory.

## Methodology

Capture a legitimate product image request. In the authorized lab, changing the filename to a path containing parent-directory segments allows the handler to reach a file outside the image folder. Compare the response's contents and content type with a normal image response.

## Result and lessons

The expected proof is disclosure of the training system's designated operating-system file. This is a file-read flaw, not evidence of arbitrary code execution.

## Defensive considerations

Prefer opaque IDs mapped to fixed files. Resolve and validate canonical paths against an allowed base directory; handle symlinks carefully and restrict the service account's filesystem privileges.

## References

- [PortSwigger official lab and solution](https://portswigger.net/web-security/file-path-traversal/lab-simple)

---

*Note: This lab was completed previously. The methodology was reconstructed from the referenced material; the original solving notes are unavailable.*
