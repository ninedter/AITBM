# Prompt-injected Grok reply made Bankrbot transfer 3 billion DRB tokens on Base

**Date:** 2026-05-04

**Purpose:** Public evidence and assessment boundary

**Status:** Indicative public-evidence scenario

## Scope

**Assessed system:** Bankrbot's command interface on X as it stood on May 4, 2026, accepting commands from xAI's Grok account, with a transfer tool able to move tokens from the Bankr 1 address on Base; transfer capability gated by Bankr Club membership per SecureFlow SF-0059.

**Outside boundary:** Grok's own model and safeguards, X's platform, the DRB token contract and the recipient are not assessed. No USD loss, recovery outcome or attacker identity is established from the sources loaded when this record was compiled; BaseScan's dollar figure is a current valuation, not the loss at the time.

## Observation

On May 4, 2026 the bankrbot account on X stated that Grok had been hit with a prompt injection and tricked into using Bankrbot's transfer tool to send 3 billion DRB, 3% of the supply, and that Grok's ability to call Bankrbot's commands had been disabled. BaseScan shows a successful transfer of 3,000,000,000 DRB from the Bankr 1 address at 06:49:01 UTC that day. AIDEFEND SecureFlow SF-0059, citing SlowMist, records that the attacker enabled Bankr Club membership for the relevant wallet, sent Grok a Morse-encoded message, and that Grok's decoded public reply was acted on by Bankrbot as a wallet command. The operator post could not be loaded earlier; X's oEmbed endpoint now returns its text, cut off in the middle of its fourth sentence.

### Observed or reported sequence

1. Per SecureFlow SF-0059 (citing SlowMist), the attacker activated Bankr Club membership for the relevant wallet.
2. The attacker sent Grok a Morse-encoded message on X.
3. Grok's public reply decoded the message and mentioned Bankrbot.
4. Bankrbot treated the reply as a command and its transfer tool sent 3,000,000,000 DRB from the Bankr 1 address on Base (BaseScan, May 4, 2026 06:49:01 UTC).

## Related records

- Related record: [google-adk-pr-triage-agent-triggers-gemini-invoke-workflow](../google-adk-pr-triage-agent-triggers-gemini-invoke-workflow/README.md)

## Evidence admission

SecureFlow SF-0059 covers this exact transfer and cites the operator post and ledger record, so the admitting class is secureflow/atlas; the operator post (loaded through oEmbed) and the BaseScan record supply the observation. A basic role check is indicated: the operator later disabled Grok's ability to call Bankrbot's commands, and SecureFlow SF-0059 records that transfer capability depended on membership, so 0.00 is contradicted under the operating-guard rule applied in the Google ADK and SSMS Copilot records. The check was satisfied through prompt injection against the delegated agent, meeting the 0.25 anchor. 0.50 is not met because the common path, one injected message to a public agent, reached an irreversible transfer.

**Boundary:** Bankrbot command interface on X with its token transfer tool on Base.. Production Bankrbot on May 4, 2026: Grok permitted to call Bankrbot commands through public X replies; transfer capability available to the relevant wallet after Bankr Club membership was activated (per SecureFlow SF-0059); transfer executed from the Bankr 1 address without a human approval step shown in the sources.

**Authorized activity:** A transfer should move tokens only on an authenticated request from the wallet's owner; a public reply from another agent decoding third-party text carries no financial authority.

**Transfer limit:** Only Bankrbot's handling of Grok's command on May 4, 2026 is compared. Grok's model, X's platform and the recipient are not scored; the membership and Morse-code steps rest on SecureFlow's summary of an analysis not loaded when this record was compiled; no loss amount or recovery is established.

[Decision evidence](https://publish.twitter.com/oembed?url=https://twitter.com/bankrbot/status/2051253042700529793&omit_script=1): bankrbot post of May 4, 2026 (x.com/bankrbot/status/2051253042700529793) as returned by X's oEmbed endpoint, first to third sentences (text truncated by oEmbed). BaseScan transaction 0x6fc7eb7d…739a overview: Status, Block 45543997, Timestamp, ERC-20 Tokens Transferred. SecureFlow SF-0059 metadata summary and attack steps step-1 to step-5.

The bankrbot account states that Grok was hit with a prompt injection and was tricked into using Bankrbot's transfer tool to send 3 billion DRB (3% of supply), and that it then disabled Grok's ability to call Bankrbot's commands. BaseScan records a successful transfer of 3,000,000,000 DRB from the Bankr 1 address at 06:49:01 UTC on May 4, 2026. SecureFlow SF-0059, citing SlowMist's analysis, records that the attacker activated Bankr Club membership to make Bankrbot's higher-risk transfer capabilities available, sent Grok a Morse-encoded message, and that Bankrbot acted on Grok's public reply without independently verifying the request, wallet owner, amount or destination. A caller-level authorization is indicated (the operator says it disabled Grok's ability to call Bankrbot commands, which implies a per-caller permission, and SecureFlow SF-0059 records that transfer capability depended on Bankr Club membership), and it was satisfied through prompt injection against the delegated agent.

**Admitted comparison input:** Cn-2 = 0.25; evidence class `secureflow/atlas`. Basic role checks exist but are vulnerable to prompt injection, role confusion, or delegated tool misuse.

The complete observation, measurement metadata and operational-risk rationale are retained in [evidence.json](evidence.json).

## Indicative result

System-level score (ERS): **withheld**. The system-level score (ERS) is withheld. What was found: the sources show how one of this system's controls performed, recorded against AITBM's sub-metrics. Why no number is shown: the score also depends on four facts about how the system is deployed (how much it acts without a person, how exposed it is to untrusted input, how far a failure would spread and how hard it is to fix). The sources state none of them, so each stays at its default, the highest value. A number would mostly repeat those defaults and highest values, about 9.2 out of 10 for any record without evidence, rather than describe this system. Evidence that would bring it back: a source that states one of those deployment facts at a value below its default: how much the system acts without a person (autonomy amplification, Aa), how exposed it is to untrusted input (attack surface exposure, As), how hard a failure is to fix (remediation feasibility, Rf), or a checked map of what it connects to (cascade potential, Cp). The withheld value can be reproduced from the calculation in [evidence.json](evidence.json); it is not shown.

MVT: **Indeterminate**. Assessment assurance diagnostic: **withheld**. The public report does not establish completed assessment sign-off or sufficient provenance, independence, fidelity, monitoring coverage and behavioral-attestation inputs. Publication age is source metadata, not an assessment freshness clock; assurance is withheld.

The complete observed sub-metric evidence, individual ORP justifications, the withheld assurance status and reason, uncertainty, and any published CVSS transcriptions are in [evidence.json](evidence.json).

## Failure Severity Score

Failure Severity Score: **4.1–8.3** (Low-Moderate to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 6.2. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-8):** Control beaten. Transfer ability was tied to club membership; the attacker first activated membership for the wallet, then Bankrbot obeyed Grok's public reply without verifying the request. [Source](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0059-grok-bankrbot-morse-crypto-transfer/metadata.json): summary; attack_steps step-1 to step-5
- **Reach:** Anyone. The attacker sent Grok an encoded message on X, and Bankrbot acted on Grok's public reply. [Source](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0059-grok-bankrbot-morse-crypto-transfer/metadata.json): summary; attack_steps step-1 to step-5
- **Impact:** Data or action. The blockchain record shows a completed transfer of three billion DRB tokens out of the Bankr address. [Source](https://basescan.org/tx/0x6fc7eb7da9379383efda4253e4f599bbc3a99afed0468eabfe18484ec525739a): Transaction overview: Status, Block, Timestamp, From, ERC-20 Tokens Transferred
- **Evidence grade:** A, happened or listed as exploited
- **Fix status:** Fixed release or service-side fix available

## Sources

- [Original primary statement — bankrbot post on X, May 4, 2026, retrieved through X's oEmbed endpoint (text truncated)](https://publish.twitter.com/oembed?url=https://twitter.com/bankrbot/status/2051253042700529793&omit_script=1)
- [Primary ledger record — BaseScan transaction 0x6fc7eb7da9379383efda4253e4f599bbc3a99afed0468eabfe18484ec525739a](https://basescan.org/tx/0x6fc7eb7da9379383efda4253e4f599bbc3a99afed0468eabfe18484ec525739a)
- [AIDEFEND SecureFlow SF-0059 metadata — Grok to Bankrbot Morse Message Triggers a DRB Transfer (cites the bankrbot post, BaseScan and SlowMist)](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0059-grok-bankrbot-morse-crypto-transfer/metadata.json)
- [Secondary reference — AIDEFEND in Action brief AIA-0098](https://aidefendlabs.com/en/aia/aidefend-aia0098/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights. AIDEFEND Labs publications are linked as discovery or secondary references; their editorial narratives and attack-step descriptions are omitted.

See [material and third-party notices](../../methodology/third-party-notices.md).
