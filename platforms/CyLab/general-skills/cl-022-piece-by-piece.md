# Piece by Piece

> **Completion unconfirmed:** Reference documentation only. This entry was imported from an unreliable automated extraction and is not counted as a personal solve until confirmed.

**Platform:** CyLab  
**Category:** General skills  
**Challenge ID:** cl-022  
**Relevant tools:** SSH; file; archive utilities

## Objective and observations

The challenge provides multiple fragments of an archive in the assigned remote home directory.

## Methodology

Connect to the assigned instance, inventory the files and identify their format and numbering. Reassemble the parts in their intended order, inspect the combined archive, and extract it using the appropriate utility and any provided password. Avoid changing the original fragments so the reconstruction can be repeated.

## Result and lessons

The reconstructed archive contains the challenge result. Exact filenames and secret values from the original attempt are not retained.

## Defensive considerations

File ordering matters in split archives; preserve originals, validate the combined file type and inspect extraction destinations before opening untrusted archives.

## References

- [Public challenge explanation](https://picoctfsolutions.com/picoctf-2026-piece-by-piece)
- [CyLab Security Academy](https://learn.cylabacademy.org/)

---

*Documentation note: AI-assisted reconstruction based on the cited material. Personal completion and original methodology have not been confirmed; no new solve was performed for this write-up.*
