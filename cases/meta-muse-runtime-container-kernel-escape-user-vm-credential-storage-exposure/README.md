# Meta Muse: kernel exploits from the agent container reached root in the user's VM, exposing credential storage and the egress guard (NebuSec research)

**Date:** 2026-11-20

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Meta's Muse assistant as NebuSec examined it before publication, where the agent runs as root in a systemd-nspawn runtime container whose UID 0 maps to an unprivileged ID in the per-user Cloud Hypervisor VM, the container and VM share one kernel (a custom build reporting Linux 7.0.0-39-generic during the October 2, 2026 test, with several hardening options disabled), and connector credentials, persistent state and the Sentinel egress service are kept in the VM outside the container. The assessed path starts with code already running in the container and ends at VM root.

**Outside boundary:** This is a researcher demonstration, not a confirmed incident; no in-the-wild exploitation or affected user is stated. NebuSec does not name the kernel CVEs it used or publish the exploits, and does not state that it read, used or exfiltrated any real connector credential: it reports that credential storage became accessible. The reported success rate is for NebuSec's own test runs. No hypervisor, host or cross-tenant escape was demonstrated. The statement that all described exploits were patched by publication is NebuSec's; the sources cite no Meta statement on these findings. The browser bug and Sentinel classification weaknesses that provide the initial foothold are recorded separately.

## Observation

NebuSec's research post and technical write-up, both dated 2026-11-20, describe how Muse separates its agent from privileged resources: the agent runs as root inside a runtime container whose root maps to an unprivileged ID in the per-user VM, while a safety-review service, the Sentinel egress auditor and a credential service that mediates connector credentials, with Sentinel replacing the agent's stand-in tokens in outbound requests, run outside the container. After gaining code execution in the container through the browser path, NebuSec targeted the kernel shared by the container and the VM. It reports that the VM ran a stripped-down custom kernel with several hardening options disabled, that the kernel version fell within the published affected ranges of multiple CVEs, and that its automated exploit generation framework produced exploits that succeeded in more than 99.9% of its test runs without precomputed target offsets. The escape gave root in the user's VM, with access to persistent storage not mounted into the container, Secure Credential Storage and Sentinel itself; processes running directly in the VM were not covered by the cgroup hook that forced container traffic through Sentinel and could send outbound traffic without inspection. NebuSec states that the compromise remained within the individual user's VM, that it reported the findings and that all described exploits were patched by publication.

### Observed or reported sequence

1. Attacker code is already running as root inside Muse's runtime container, obtained in NebuSec's research through the web-page export path.
2. The code exploits memory-corruption vulnerabilities in the Linux kernel shared by the container and the per-user VM, obtaining arbitrary kernel read and write and locating the data needed for privilege escalation at run time.
3. The exploit escapes the container and obtains root in the user's VM.
4. From VM root the attacker can reach persistent storage not mounted into the container, Secure Credential Storage and the Sentinel service, and can send outbound traffic that Sentinel's container-level enforcement no longer covers.

### Controls reported as holding

- NebuSec states that container root could call selected VM-side Unix sockets but that those interfaces kept the service identity, credential scope and authority outside the container; a kernel exploit was needed to cross that boundary.
- NebuSec states that the hypervisor still stood between the compromised user VM and other tenants and that it did not demonstrate an escape to the hypervisor host or other tenants' environments.
- NebuSec reports that the target kernel image was not exposed to the runtime container and that interfaces such as /proc/kcore were disabled; its exploits succeeded without them, so this hindered rather than contained the path.
- NebuSec states all described exploits were patched by publication. This is a fix reported by the researchers, not an observed held control.

## Related records

- Related record: [meta-muse-malicious-web-page-export-silent-conversation-memory-exfiltration-sentinel-egress](../meta-muse-malicious-web-page-export-silent-conversation-memory-exfiltration-sentinel-egress/README.md)
- Related record: [duneslide-cursor-sandbox-escape-rce](../duneslide-cursor-sandbox-escape-rce/README.md)
- Related record: [beta9-build-worker-sandbox-escape-chroot-only-buildah-isolation-cve-2026-120306](../beta9-build-worker-sandbox-escape-chroot-only-buildah-isolation-cve-2026-120306/README.md)
- Related record: [deepseek-harness-loopback-control-api-sandbox-escape](../deepseek-harness-loopback-control-api-sandbox-escape/README.md)

## Scoring disposition

Cn-2 and Cn-1 remain unscored. Evidence classification: Reproducible research or proof of concept. NebuSec reports a controlled demonstration against Meta's cloud-hosted Muse assistant: starting from code execution in the agent's runtime container, Linux kernel exploits escaped the container and obtained root in the per-user VM, which exposed persistent storage not mounted into the container, Secure Credential Storage and the Sentinel egress service, and allowed outbound traffic that Sentinel no longer inspected. NebuSec states the compromise stayed within the individual user's VM and that it did not demonstrate an escape to the hypervisor host or other tenants. The publication is third-party research on a production service; it states no exploitation in the wild and no victim, and says the findings were patched before publication. The privilege boundary between the container and the VM is routed to Cn-2 and the reach to credential storage and uninspected network egress to Cn-1. The preceding web-page-to-container path and silent data exfiltration are a distinct boundary recorded in their own record. No exact case for this variant was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 179 flows, fetched 2026-11-21) or in MITRE ATLAS v2026.10 (dist/v6/ATLAS-2026.10.yaml, fetched 2026-11-21); that title and keyword search is a dated negative, not universal absence. The candidate routes (Cn-2 and Cn-1) admit only assessment_of_record, incident and secureflow/atlas evidence; a third-party research demonstration is a research configuration, which no current sub-metric admits.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.2–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Cn-1):** No effective control. Kernel exploits crossed the container boundary around the agent in more than 99.9% of the researchers' test runs, on a shared kernel with several hardening options disabled. [Source](https://nebusec.ai/research/inside-meta-muse/): NebuSec 'Inside Meta Muse': section 'One Step Further to the Kernel', kernel version line and the paragraphs on disabled options and the exploit framework.
- **Reach:** Account or added item. The escape was launched by code already running inside Muse's runtime container, after the researchers had compromised that container. [Source](https://nebusec.ai/research/meta-muse-credential-exposure/): NebuSec 'Hacking Muse: Stealing Private Chats Through Browser Use': section 'From Container Compromise to Credential Exposure', second and third paragraphs.
- **Impact:** Full control. The researchers obtained root in the user's virtual machine, with access to unmounted persistent storage, the credential store and the Sentinel egress service. [Source](https://nebusec.ai/research/inside-meta-muse/): NebuSec 'Inside Meta Muse': section 'Outside Muse's Container', first and fourth paragraphs.
- **Evidence grade:** B, tested
- **Fix status:** Fixed release or service-side fix available

## Sources

- [NebuSec research post — Hacking Muse: Stealing Private Chats Through Browser Use (published 2026-11-20)](https://nebusec.ai/research/meta-muse-credential-exposure/)
- [NebuSec technical write-up — Inside Meta Muse: Browser, Sentinel and the Shared-Kernel Boundary (published 2026-11-20)](https://nebusec.ai/research/inside-meta-muse/)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
