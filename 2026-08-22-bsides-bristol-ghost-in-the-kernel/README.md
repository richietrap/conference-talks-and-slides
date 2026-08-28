# BSides Bristol 2026
## Ghost in the Kernel: Hunting BYOVD After Microsoft’s 2026 Driver Trust Shift

This folder contains the public materials for Richard Dosumu’s talk at **BSides Bristol 2026**.

## Talk overview

Kernel-mode drivers are trusted because modern operating systems depend on them. However, the same privilege that makes drivers useful can make vulnerable drivers valuable to attackers.

This talk explores **Bring Your Own Vulnerable Driver (BYOVD)**, Microsoft’s evolving Windows driver trust model, and practical defensive hunting using Code Integrity audit and enforcement events.

The focus is on helping defenders move from driver visibility to actionable decisions: identifying what exists, understanding what is legitimate, finding meaningful anomalies, and deciding whether to update, remove, investigate, contain, or manage a controlled exception.

## Key themes

- Windows drivers and the kernel trust boundary
- Bring Your Own Vulnerable Driver (BYOVD)
- Why signed does not necessarily mean safe
- The security and compatibility tension around legacy drivers
- Microsoft’s 2026 driver trust shift
- Code Integrity Event IDs 3076 and 3077
- Building a driver baseline before hunting
- Correlating driver events with endpoint behaviour
- Practical driver inventory and Code Integrity log collection
- Turning driver findings into remediation or managed exceptions

## Materials

- **Slides:** `slides/Ghost_In_The_Kernel_BSides_Bristol_2026.pdf`
- **Editable source:** `slides/Ghost_In_The_Kernel_BSides_Bristol_2026.pptx`
- **Explanatory notes:** `notes/ghost-in-the-kernel-explanatory-notes.md`

The public PDF is the preferred presentation format. The explanatory notes are reader-facing and are not a transcript of the original speaker script. The editable PowerPoint is retained alongside the public PDF for archival/source purposes.

## Key takeaways

**Signed ≠ Safe**  
A valid signature provides important provenance and integrity information, but does not prove that a driver is free from exploitable weaknesses or safe in every environment.

**Audit ≠ Enforcement**  
A Code Integrity audit event can show what Windows would block under enforcement. Audit visibility should not be mistaken for active protection.

**Legacy ≠ Harmless**  
A driver can be operationally necessary and still represent unresolved security exposure.

**Visibility enables action**  
Drivers need to be known, owned, monitored, and associated with an explicit remediation or exception path.

## Event

**Event:** BSides Bristol 2026  
**Speaker:** Richard Dosumu  
**Talk:** *Ghost in the Kernel: Hunting BYOVD After Microsoft’s 2026 Driver Trust Shift*

## Related talks

Other talks and conference materials are available in the repository, including work on:

- LLM evaluation and AI assurance
- OT remote-support security
- Cyber resilience and recovery assurance
- Security Advice Conflict Taxonomy

## References

The presentation draws on Microsoft documentation, vulnerability records, vendor advisories, and threat-research material. Specific source references are included in the presentation where appropriate.

For current Microsoft policy details, vulnerability status, and threat intelligence, consult the relevant primary sources because driver policy and threat activity can change over time.

## Usage

Please check the repository-level licence and any applicable source or talk-specific terms before reusing, adapting, or redistributing these materials.
