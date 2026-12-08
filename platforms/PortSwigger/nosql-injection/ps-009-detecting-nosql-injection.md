# Detecting NoSQL injection

**Platform:** PortSwigger  
**Category:** NoSQL injection  
**Difficulty:** Apprentice  
**Challenge ID:** ps-009  
**Relevant tools:** Burp Suite Repeater

## Objective and observations

The MongoDB-backed product filter evaluates user-controlled input in a JavaScript-like query context.

## Methodology

Compare a normal category selection with a malformed string to detect a parser error. Follow with syntactically valid true and false expressions and compare the product lists. The lab demonstrates that an always-true condition can alter the original filtering behavior; the request must preserve the intended characters through URL encoding.

## Result and lessons

The expected outcome is disclosure of unreleased products. The paired true/false probes distinguish controlled query logic from a generic server error.

## Defensive considerations

Use structured driver queries without dynamic JavaScript evaluation. Validate scalar types, prohibit user-controlled operators and enforce visibility rules independently.

## References

- [PortSwigger official lab and solution](https://portswigger.net/web-security/nosql-injection/lab-nosql-injection-detection)

---

*Documentation note: This challenge is recorded as previously completed in my account inventory. This write-up was reconstructed with AI-assisted research from the cited material, not from contemporaneous personal notes. The methodology describes the documented approach, not a verified record of my exact original steps; no new solve was performed for this write-up.*
