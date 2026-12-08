# ping-cmd

**Platform:** CyLab  
**Category:** General skills  
**Challenge ID:** cl-020  
**Relevant tools:** Browser; HTTP inspection

## Objective and observations

The training website takes an IP address and invokes a ping command through a shell. Input is not adequately separated from shell syntax.

## Methodology

Submit a normal lab input and identify where command output appears. The documented vulnerability is that shell metacharacters can change how the input is interpreted, allowing a command beyond ping. The challenge success condition depends on accessing the designated lab secret through this unintended behavior.

## Result and lessons

The result illustrates OS command injection, distinct from SQL injection because the interpreter is the operating-system shell.

## Defensive considerations

Avoid shell invocation; pass validated addresses as individual arguments to a fixed executable. Apply least privilege, timeouts and output handling.

## References

- [Public challenge explanation](https://picoctfsolutions.com/picoctf-2026-ping-cmd)
- [CyLab Security Academy](https://learn.cylabacademy.org/)

---

*Documentation note: This challenge is recorded as previously completed in my account inventory. This write-up was reconstructed with AI-assisted research from the cited material, not from contemporaneous personal notes. The methodology describes the documented approach, not a verified record of my exact original steps; no new solve was performed for this write-up.*
