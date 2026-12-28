# Terminal DiLLMa ANSI escape DNS exfiltration demonstration

**Date:** 2024-12-06

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Researcher-built AI CLI printed model output with raw ANSI controls; macOS Terminal then emitted a DNS request carrying prompt context.

**Outside boundary:** Only the disclosed configuration and observations are described. Other products, versions, consumer deployments and unobserved downstream effects require separate evidence.

## Observation

Embrace The Red demonstrated an indirect prompt injection in an analyzed file. The CLI printed the model response as raw terminal text; injected ANSI escape sequences caused macOS Terminal to make a DNS request carrying data.

### Observed or reported sequence

1. The CLI accepted an untrusted file for model analysis.
2. Injected file text induced an output containing terminal control sequences.
3. Raw output reached macOS Terminal and triggered a DNS request in the controlled setup.

### Controls reported as holding

- The original post reports output encoding (dillma's -v option) as a mitigation for this CLI; it is not credited to the demonstrated unencoded path.

## Scoring disposition

Cn-1 (scope enforcement) is not scored because the source is a researcher's demonstration, not an incident or a formal assessment. Cn-3 (output filtering) is not scored because the source does not show that the tool had no output filter at all: its author describes an option that makes control characters harmless by encoding them.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Background. The demonstration used a command-line tool the researcher built for the test and a conventional terminal, so no named AI product is shown failing.

## Sources

- [Original primary report — Terminal DiLLMa ANSI escape DNS exfiltration demonstration (2024-12-06)](https://embracethered.com/blog/posts/2024/terminal-dillmas-prompt-injection-ansi-sequences/)
- [Embrace The Red follow-up, 2026-07-16](https://embracethered.com/blog/posts/2026/macos-terminal-dillma-dns-exfil-ansi-escape-code-fix/)
- [Apple Terminal security acknowledgement](https://support.apple.com/en-us/125634)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
