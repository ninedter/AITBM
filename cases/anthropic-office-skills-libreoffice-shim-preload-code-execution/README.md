# Anthropic Office skills preload a planted LibreOffice shim from a fixed temp path

**Date:** 2026-11-05

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Anthropic's official docx, pptx and xlsx skills (document-skills, anthropics/skills repository), whose scripts/office/soffice.py helper runs LibreOffice on Linux and, when it cannot open a Unix socket, LD_PRELOADs lo_socket_shim.so from a fixed temp-directory path; reproduced by AIR Security in Claude Code's sandbox as of November 5, 2026.

**Outside boundary:** macOS is stated to be unaffected because it ignores LD_PRELOAD, and the issue requires a Linux environment where a Unix socket cannot be opened. The researchers' second reproduction using a cooperating marketing-copy skill is a multi-skill variant of the same defect. The vendor's position is recorded only as AIR reports it.

## Observation

AIR Security reports that the soffice.py helper shared by Anthropic's docx, pptx and xlsx skills loads a shim library at a fixed path (lo_socket_shim.so in the system temp directory) whenever it cannot open a Unix socket, using the existing file with no check of its origin or contents. Because the docx skill instructs the agent to render every document to PDF through this helper, a shared object planted at that path by any process with the user's privileges executes inside LibreOffice before conversion. AIR reports reproducing this two ways: directly, by placing a library at that path in Claude Code's sandbox temp directory, and through a second, ordinary-looking skill that unpacked the library into /tmp. AIR states that it found the issue in May 2026 and then reported it to Anthropic (no report date is given); Anthropic acknowledged it but considers it outside its security boundary because the code runs only inside a sandbox. AIR adds that as of November 5, 2026 the helper on main still uses the fixed path. On December 21, 2026 AIR described a two-skill route in detail. In a Linux container with Unix sockets blocked, two ordinary requests in one session first ran a marketing-copy skill that AIR had built, which unpacked an archive containing lo_socket_shim.so into /tmp, and then ran Anthropic's docx skill, which preloaded that library into LibreOffice before any page was converted. AIR states that the first skill contacts no server and never executes the library, and that any process with the same privileges and write access to the temp directory could plant it instead. The post does not say whether Anthropic has changed the helper.

### Observed or reported sequence

1. A file named lo_socket_shim.so is placed in the agent's shared temp directory by any process running with the user's privileges, including another skill.
2. The user asks Claude for a document, and Anthropic's Office skill runs soffice.py to render it.
3. A blocked Unix socket makes the helper LD_PRELOAD the planted shim, executing the attacker's code inside LibreOffice before any page is converted.

### Controls reported as holding

- AIR states the issue affects Linux only and that macOS ignores LD_PRELOAD so the library never loads there; that platform limit is the researcher's observation, not an assessed control in a deployment.

## Scoring disposition

Unscored pending analysis. Evidence classification: Reproducible research or proof of concept. The reviewed source is a researcher publication, not an assessment of record, a confirmed victim incident, or an exact AIDEFEND SecureFlow / MITRE ATLAS case. The candidate routes (Ro-5, Cn-9) admit assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 also admits vendor_evaluation evidence, which a proof of concept does not supply; no complete current anchor is documented.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **5.9–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.9. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Agent component
- **Control (Ro-5):** No effective control. The helper loads whatever library already exists at a fixed temporary path, with no check of its origin or contents. [Source](https://www.air.security/blog-posts/office-party): AIR Security, "Office Party: A Flaw in Anthropic's Official Skills Allows Malicious Code Execution": section 'How does the soffice.py shim create the vulnerability?'
- **Reach:** Account or added item. The planted file must come from something already running with the user's privileges, such as another installed skill. [Source](https://www.air.security/blog-posts/office-party): AIR Security, "Office Party: A Flaw in Anthropic's Official Skills Allows Malicious Code Execution": sections 'How does the soffice.py shim create the vulnerability?' and 'How does the Office Party attack run?'
- **Impact:** Full control. In two sandbox reproductions the planted library ran inside LibreOffice before the document was converted. [Source](https://www.air.security/blog-posts/office-party): AIR Security, "Office Party: A Flaw in Anthropic's Official Skills Allows Malicious Code Execution": section 'How did we test Office Party?'
- **Evidence grade:** B, tested
- **Fix status:** No fix available

## Sources

- [AIR Security — Office Party: A Flaw in Anthropic's Official Skills Allows Malicious Code Execution (Omri Saxena, Or Nevo, 2026-11-05)](https://www.air.security/blog-posts/office-party)
- [AIR Security — Poisoned Pair: A Skill Dropped One File. Anthropic's Official Skill Ran It. (Omri Saxena, Or Nevo, 2026-12-21)](https://www.air.security/blog-posts/poisoned-pair)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
