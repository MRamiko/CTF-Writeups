# 2FA simple bypass

**Platform:** PortSwigger  
**Category:** Authentication  
**Difficulty:** Apprentice  
**Challenge ID:** ps-008  
**Relevant tools:** Browser and Burp Suite

## Objective and observations

The application separates password verification and second-factor verification, but fails to enforce the second-factor state consistently on protected pages.

## Methodology

Observe the normal login sequence using the supplied training account, including the account-page route after verification. In the lab's second account, the first factor is accepted but the verification step has not finished. The documented solution checks the account route directly and reveals that the server does not require completion of the second factor.

## Result and lessons

Loading the designated account page without completing the second factor is the lab success criterion. The weakness is an authorization state-machine flaw rather than a weakness in OTP generation.

## Defensive considerations

Keep pre-MFA sessions restricted. Check server-side MFA completion on every protected endpoint, rotate session identifiers when authentication is upgraded, and test direct navigation before verification.

## References

- [PortSwigger official lab and solution](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)

---

*Documentation note: This challenge is recorded as previously completed in my account inventory. This write-up was reconstructed with AI-assisted research from the cited material, not from contemporaneous personal notes. The methodology describes the documented approach, not a verified record of my exact original steps; no new solve was performed for this write-up.*
