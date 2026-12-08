# SUDO MAKE ME A SANDWICH

**Platform:** CyLab  
**Category:** General skills  
**Challenge ID:** cl-023  
**Relevant tools:** Linux terminal; sudo permission inspection

## Objective and observations

The lab demonstrates that a seemingly narrow sudo grant to an interactive editor can effectively grant much broader privileges.

## Methodology

Inspect the training account's allowed sudo commands and identify the editor granted elevated execution. The published event guide identifies Emacs and its ability to start subprocesses. The key security issue is that the editor's capabilities exceed the apparent purpose of the grant; the intended lab outcome is reading the designated protected result.

## Result and lessons

The challenge shows a privilege boundary failure caused by overbroad sudo configuration, not a flaw in password authentication.

## Defensive considerations

Avoid granting elevated execution of general-purpose editors or interpreters. Use narrowly scoped privileged operations, restrict arguments and review indirect subprocess capabilities.

## References

- [Public challenge explanation](https://picoctfsolutions.com/posts/picoctf-2026-guide)
- [CyLab Security Academy](https://learn.cylabacademy.org/)

---

*Documentation note: This challenge is recorded as previously completed in my account inventory. This write-up was reconstructed with AI-assisted research from the cited material, not from contemporaneous personal notes. The methodology describes the documented approach, not a verified record of my exact original steps; no new solve was performed for this write-up.*
