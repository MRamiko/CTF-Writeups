# MY GIT

> **Completion unconfirmed:** Reference documentation only. This entry was imported from an unreliable automated extraction and is not counted as a personal solve until confirmed.

**Platform:** CyLab  
**Category:** General skills  
**Challenge ID:** cl-017  
**Relevant tools:** Git CLI

## Objective and observations

The training Git server relies on commit author metadata to decide whether to update a file. Commit names and email addresses are client-controlled rather than proof of identity.

## Methodology

Clone the assigned challenge repository and read its instructions. Inspect the local Git author configuration and distinguish the authenticated remote account from the author fields in a commit. The documented lab uses repository-local configuration to match the expected training identity, then commits and pushes the designated file. The server's response reveals the challenge result.

## Result and lessons

The lesson is that Git author metadata is not an authorization mechanism. The server can accept a commit with self-declared attribution.

## Defensive considerations

Enforce permissions using authenticated identities and server-side checks. Verify signatures against trusted keys where commit provenance matters; do not authorize privileged actions based on author strings.

## References

- [Public challenge explanation](https://picoctfsolutions.com/picoctf-2026-my-git)
- [CyLab Security Academy](https://learn.cylabacademy.org/)

---

*Documentation note: AI-assisted reconstruction based on the cited material. Personal completion and original methodology have not been confirmed; no new solve was performed for this write-up.*
