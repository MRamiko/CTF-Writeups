# bytemancy 0

> **Reference material:** Personal completion has not been confirmed.

**Platform:** CyLab  
**Category:** General skills  
**Challenge ID:** cl-021  
**Relevant tools:** Python; netcat

## Objective and observations

The supplied source requests three copies of ASCII decimal 101, without spaces.

## Methodology

Read the comparison in the provided program, convert the code point using `chr(101)` and repeat it three times. Verify the resulting string has length three and send it to the assigned service as a line. Sending the decimal digits instead would represent different bytes.

## Result and lessons

The expected response is the challenge success token, which is not reproduced.

## Defensive considerations

Recognize the difference between representations of a value and the underlying bytes. Check encoding and framing at protocol boundaries.

## References

- [Public challenge explanation](https://picoctfsolutions.com/picoctf-2026-bytemancy-0)
- [CyLab Security Academy](https://learn.cylabacademy.org/)

---

*Note: This explanation is based on the cited references. Personal completion and original methodology have not been confirmed.*
