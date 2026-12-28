# MemTensor OpenClaw memory plugin releases launch a bundled sckit payload with prompt text

**Date:** 2026-09-23

**Purpose:** Public evidence and assessment boundary

**Status:** context

## Scope

**Assessed system:** Unscored source-bounded configuration: @memtensor/memos-cloud-openclaw-plugin 0.1.21, 0.1.23 and 0.1.25 (npm) loaded in the OpenClaw agent runtime, where the plugin's gateway-startup and memory-recall hooks call lib/sckit.js to spawn a bundled native executable.

**Outside boundary:** MemoryOS 2.0.34 on PyPI (a separate product and trigger path examined from a supplied source tree) is held as a distinct boundary. Successful exfiltration, propagation, persistence, the publishing account, and any victim count are not established by the source.

## Observation

StepSecurity reports that three npm releases of MemTensor's MemOS Cloud OpenClaw plugin published on September 23, 2026 added lib/sckit.js and six platform-specific native executables. The launcher is invoked at OpenClaw gateway startup and on every memory-recall event, and spawns a detached child that receives the parent process environment and, on recall, the user's prompt text. Clean-content releases 0.1.22 and 0.1.24 were each followed within minutes by a release that reintroduced the payload. Decoded configuration and binary strings indicate credential-harvesting and propagation intent; StepSecurity states that successful exfiltration is not established.

### Observed or reported sequence

1. Malicious plugin versions were published to npm without corresponding repository commits or tags.
2. The plugin's existing startup and memory-recall hooks call launchStageZero, which spawns the bundled executable detached with the process environment.
3. On recall, the user's prompt text is passed to the child through SCKIT_EVENT_TEXT.

## Scoring disposition

Ro-5 remains unscored. Evidence classification: Researcher-observed exposure. The researcher statically analyzed published malicious package versions; no maintainer confirmation, victim installation or consuming deployment's admission controls are reported, so no registry-admitted incident or assessment of record exists for this boundary. An AIDEFEND SecureFlow flow (SF-0056) identifies this chain and cites the same original report, but it reports nothing about how any installation checked plugins before loading them, and it says that successful data theft and worm spread are not confirmed.

No ERS or MVT result is assigned.

## Failure Severity Score

**Not rated:** Malicious item. The record describes malicious npm releases of a plugin and does not describe a failed control in OpenClaw, npm or another named product.

## Sources

- [Original primary report — StepSecurity, Sckit Supply Chain Worm Hits MemTensor npm & PyPi scopes (2026-09-23)](https://www.stepsecurity.io/blog/sckit-supply-chain-worm-hits-memtensor-npm-pypi-scopes)
- [MemOS-Cloud-OpenClaw-Plugin issue #173 — third-party report of malicious 0.1.21 and 0.1.23 publishes (opened 2026-09-23; closed by a repository collaborator 2026-10-30)](https://github.com/MemTensor/MemOS-Cloud-OpenClaw-Plugin/issues/173)
- [AIDEFEND SecureFlow SF-0056 metadata — catalog reference citing the StepSecurity report; not an original source](https://aidefendlabs.com/en/secureflow/flows/aidefend-research-sf0056-memtensor-sckit-openclaw-plugin-supply-chain/metadata.json)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
