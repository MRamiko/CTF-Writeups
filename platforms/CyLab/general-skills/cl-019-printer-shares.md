# Printer Shares

> **Completion unconfirmed:** Reference documentation only. This entry was imported from an unreliable automated extraction and is not counted as a personal solve until confirmed.

**Platform:** CyLab  
**Category:** General skills  
**Challenge ID:** cl-019  
**Relevant tools:** smbclient

## Objective and observations

A file has been sent to a network printer. The supplied lab exposes an SMB service that permits anonymous enumeration.

## Methodology

Use the challenge host and port to inspect the SMB service with smbclient. The documented approach lists available shares without credentials, revealing information exposed through the service. Inspect the returned share metadata rather than assuming a password is required.

## Result and lessons

The lab illustrates information disclosure through anonymous SMB access. The challenge's secret is omitted.

## Defensive considerations

Disable unnecessary guest access, apply share and filesystem permissions, restrict network exposure and avoid placing sensitive content in share metadata.

## References

- [Public challenge explanation](https://picoctfsolutions.com/picoctf-2026-printer-shares)
- [CyLab Security Academy](https://learn.cylabacademy.org/)

---

*Documentation note: AI-assisted reconstruction based on the cited material. Personal completion and original methodology have not been confirmed; no new solve was performed for this write-up.*
