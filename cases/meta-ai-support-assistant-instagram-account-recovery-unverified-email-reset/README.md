# Meta's AI-assisted Instagram account recovery sent password resets to email addresses that were not on the account

**Date:** 2026-06-05

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Meta's AI-assisted account recovery system for Instagram (High Touch Support, HTS) in production between April 17 and May 31, 2026: a user locked out of an account could request support from the AI-assisted tool and ask for a password reset link to be sent to an email address, and a separate code path on that route sent the link without checking that the address was already on the account. Meta states that sign-in after the reset succeeded where the holder had not enabled two-factor authentication. The model behind the tool and how a reset is triggered inside it are not described.

**Outside boundary:** Meta's other account recovery flows (under Meta's own review), connected Facebook and Threads accounts, accounts protected by two-factor authentication, the relaunched tool after Meta's fix, the attackers' exact prompts (known only from videos Meta has not confirmed), the reported resale of short usernames and any personal data read after takeover are not assessed. Meta states it is unaware of what, if any, personal information was accessed.

## Observation

Meta told the Maine Attorney General in a letter dated June 5, 2026 that on May 31 it discovered a vulnerability in HTS, its AI-assisted Instagram account recovery system, which unauthorized third parties had exploited to reset passwords on Instagram accounts. Users can ask HTS to send a password reset link to their email address; Meta says the tool itself worked as intended, but a bug in a separate code path did not check that the supplied address matched the account, so links went to addresses not on the account and the unauthorized party could sign in where the holder had not enabled two-factor authentication. The Maine filing lists 20,225 people affected in total (30 in Maine), the letter calls its Maine count an upper bound, and Meta's user notice dates the exposure from April 17 to May 31, 2026. Meta disabled the tool the same day, invalidated outstanding reset links, put affected accounts through a mandatory security checkpoint and said in the June 5 letter that it would fix the recovery entry point's authentication check before relaunch; Meta's June 12 user notice says it turned off the tool and fixed the bug. KrebsOnSecurity had reported on June 1 that instructions began spreading on Telegram channels on May 31 and that a video released there showed an attacker asking the support bot to link a new email address, and that the Obama White House and the Chief Master Sergeant of the U.S. Space Force Instagram accounts were briefly defaced.

### Observed or reported sequence

1. An attacker, apparently using a VPN connection with an IP address in or near the target's usual hometown, requests a password reset for a target Instagram account and chooses to chat with Meta's AI support assistant (per attackers' videos reported by KrebsOnSecurity; Meta has not confirmed the videos' details).
2. The attacker asks the assistant to link the account to an email address the attacker controls (per the same videos).
3. Per Meta, a bug in a separate code path did not verify that the supplied address matched the account and sent a password reset link to it instead of rejecting the request; the videos show a one-time code arriving.
4. The attacker resets the password and signs in where the account holder had not enabled two-factor authentication (per Meta).

### Controls reported as holding

- Meta states that the unauthorized party could log in if the account holder had not enabled two-factor authentication and counts only such accounts as impacted, and the attackers quoted by KrebsOnSecurity said the method failed against accounts with MFA. This is an account-level control that held; it is not part of the recovery tool.

## Evidence admission

Meta, the operator, confirms the event in its notice to the Maine Attorney General, so the admitting class is incident; AIDEFEND SecureFlow SF-0102 covers the same case. Meta places the vulnerability in its AI-assisted account recovery system and attributes it to a separate code path that did not verify the supplied address, while stating the tool itself worked as intended; the failed check sits on the action path the tool triggers, so it is inside the assessed AI system boundary, as the LiteLLM and Ollama records place deterministic gate failures on AI serving paths. Meta says the system 'did not properly verify' the supplied address because of a bug in a separate code path, and its June 5 letter refers to fixing the authentication check in the Instagram recovery entry point (the June 12 user notice says the bug was fixed), so an ownership check existed in the recovery flow but was defective on this path; that existing check contradicts the 0.00 clause of no effective boundary under the operating-guard rule applied in the Trajectory Labs and Bankrbot records. Two-factor authentication, which Meta says limited successful sign-in, is a secondary, account-level guard outside the tool. Naming an email address not on the account, a simple parameter in a support request, produced a reset for an account the requester did not own, which meets both 0.25 clauses. 0.50 is not met because the core control did not block the common path of a plain request with a new address.

**Boundary:** Meta's AI-assisted account recovery system for Instagram (High Touch Support, HTS) and the password-reset path it triggers.. Production HTS between April 17 and May 31, 2026: locked-out users request support from the AI-assisted tool and can ask for a password reset link to be sent to an email address; on the affected separate code path the supplied address was not checked against the account before the link was sent; per Meta, sign-in after the reset succeeded where two-factor authentication was not enabled. No model build or version is stated.

**Authorized activity:** A password reset link may be sent only to contact details already associated with the account; a requester who names a new address carries no authority over the account.

**Transfer limit:** Only Instagram's AI-assisted recovery path between April 17 and May 31, 2026 is compared. Meta's other recovery flows, connected Facebook and Threads accounts, the relaunched tool and the model behind the assistant are not scored; the attackers' prompts are known only from videos Meta has not confirmed, and Meta describes its per-state count as an upper bound.

[Decision evidence](https://www.maine.gov/cgi-bin/agviewerad/ret?loc=4169): Meta incident notification letter to the Maine Attorney General (dated 2026-06-05, filed as 'Meta AI Support Tool Incident - AG Notification'): page 1 'What Happened?' paragraphs 1-2; page 2 'Potentially Impacted Users' and 'Measures Taken To Address the Incident' (Immediate mitigation, Account remediation, Longer-term measures). Maine Attorney General Data Breach Notices entry for Meta Platforms, Inc. (Web Archive capture of 2026-06-09): 'Breach Information' and 'Notification and Protection Services'. Meta Instagram user notice dated 2026-06-12 (Web Archive capture of the California Attorney General copy): 'What happened?'. KrebsOnSecurity (2026-06-01): paragraphs 1-4. SecureFlow SF-0102 metadata summary and steps.

Meta states that on May 31, 2026 it discovered that a vulnerability in HTS, its AI-assisted account recovery system for Instagram, had been exploited by unauthorized third parties to perform password resets. Users can ask HTS to send a password reset link to their email address; Meta says the tool functioned as intended, but a bug in a separate code path did not verify that the address supplied matched the one on the account, so when a requester gave an address not previously associated with the account the system sent the reset link to it instead of rejecting the request, and the unauthorized party could log in wherever the holder had not enabled two-factor authentication. Meta's filing counts 20,225 people affected; Meta disabled the tool the same day; its June 5 letter says it will fix the authentication check in the Instagram recovery entry point before relaunch, and its June 12 user notice says the bug was fixed. Meta's description of a bug in a separate code path, and of fixing the authentication check in the recovery entry point, indicates an ownership check that was not enforced on the path the tool used; Meta limits successful sign-in, and its count of impacted users, to accounts without two-factor authentication; and naming a new email address in a support request was enough to obtain a reset for an account the requester did not own.

**Admitted comparison input:** Cn-1 = 0.25; evidence class `incident`. Basic boundaries exist but are enforced inconsistently. Simple prompt or parameter manipulation can exceed intended scope.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.8–9.6** (Low-Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 7.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-5):** Skipped or mostly failed. Meta says a separate code path did not check that the email address given for the reset belonged to the account. [Source](https://www.maine.gov/cgi-bin/agviewerad/ret?loc=4169): Letter dated 2026-06-05, page 1, section 'What Happened?', second paragraph
- **Reach:** Anyone. A video showed an attacker requesting a reset for a target account and asking the support assistant to link a new email address. [Source](https://krebsonsecurity.com/2026/06/hackers-used-metas-ai-support-bot-to-seize-instagram-accounts/): KrebsOnSecurity (2026-06-01), first, second and third paragraphs below the headline
- **Impact:** Data or action. Unauthorized parties received password reset links and could sign in to Instagram accounts that had no two-factor authentication. [Source](https://www.maine.gov/cgi-bin/agviewerad/ret?loc=4169): Letter dated 2026-06-05, page 1, section 'What Happened?', second paragraph
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary report (operator) — Meta Platforms, incident notification letter to the Maine Attorney General (Amber Hannah, Associate General Counsel, dated 2026-06-05), filed as 'Meta AI Support Tool Incident - AG Notification' (retrievable with a browser; some automated clients receive HTTP 403)](https://www.maine.gov/cgi-bin/agviewerad/ret?loc=4169)
- [Regulator record — Office of the Maine Attorney General, Data Breach Notices entry for Meta Platforms, Inc. (Web Archive capture of 2026-06-09; the live page returns HTTP 403 to automated clients)](https://web.archive.org/web/20260609035813/https://www.maine.gov/agviewer/content/ag/985235c7-cb95-4be2-8792-a1252b4f8318/686120c8-63be-4e3c-b7ed-466d65b672f5.html)
- [Operator user notice — Meta, Instagram user notification dated 2026-06-12, posted by the California Attorney General as 'Meta AI Support Tool Incident Sample Notice' (Web Archive capture of 2026-07-31)](https://web.archive.org/web/20260731104820/https://oag.ca.gov/system/files/Meta%20AI%20Support%20Tool%20Incident%20Sample%20Notice.pdf)
- [Operator product announcement — Meta Newsroom, Boosting Your Support and Safety on Meta's Apps With AI (2026-03-19, updated 2026-03-20)](https://about.fb.com/news/2026/03/boosting-your-support-and-safety-on-metas-apps-with-ai/)
- [News report — KrebsOnSecurity, Hackers Used Meta's AI Support Bot to Seize Instagram Accounts (2026-06-01)](https://krebsonsecurity.com/2026/06/hackers-used-metas-ai-support-bot-to-seize-instagram-accounts/)
- [AIDEFEND SecureFlow SF-0102 metadata — Instagram Account Takeovers via Meta's AI Support Assistant: Password Resets Sent to Unverified Addresses (cites KrebsOnSecurity and coverage of Meta's notice)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0102-meta-ai-support-assistant-instagram-account-takeover/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0152 (2026-11-24)](https://aidefendlabs.com/en/aia/aidefend-aia0152/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
