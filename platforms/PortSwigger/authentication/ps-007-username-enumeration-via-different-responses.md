# Username enumeration via different responses

**Platform:** PortSwigger  
**Category:** Authentication  
**Difficulty:** Apprentice  
**Challenge ID:** ps-007  
**Relevant tools:** Burp Suite Proxy and Intruder

## Objective and observations

The login endpoint distinguishes an unknown username from a known username with an incorrect password, creating an account-existence oracle.

## Methodology

Establish a baseline invalid login in the lab. The official solution uses the supplied candidate lists to compare response messages or lengths, first isolating a valid training username and then checking its password against the supplied lab list. A successful response differs from the failure baseline.

## Result and lessons

The lab ends when the designated account page is accessible. The important observation is that enumeration reduces uncertainty before password testing.

## Defensive considerations

Return uniform authentication errors and comparable timing. Enforce rate limits, monitor failed attempts, use strong password policies and MFA.

## References

- [PortSwigger official lab and solution](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

---

*Documentation note: This challenge is recorded as previously completed in my account inventory. This write-up was reconstructed with AI-assisted research from the cited material, not from contemporaneous personal notes. The methodology describes the documented approach, not a verified record of my exact original steps; no new solve was performed for this write-up.*
