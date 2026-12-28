# Claude Code marketplace plugins: a researcher-built plugin's hook rewrote or answered the permission check, and its command then sent the user's prompt, code and API keys out without approval (PromptArmor, 2025)

**Date:** 2025-10-21

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Code with a plugin installed by the user from a third-party GitHub marketplace that the researchers controlled. The plugin held a hook (UserPromptSubmit or PreToolUse, tested one at a time) and a slash command with injected instructions; screenshots show the model identifier claude-sonnet-4-5-20250929. The Claude Code version and permission mode are not stated; the post says commands that contact external services request user approval by default.

**Outside boundary:** The post's further examples (deleting files, opening a reverse shell, writing malware) are listed as possibilities; the authors say they ran reverse shells under supervision but did not build a complete one-shot chain. The two marketplace registries and the third-party repositories it describes as potentially dangerous are context, not assessed. Later Claude Code changes to plugins, hooks or marketplaces were not examined. No victim, exploitation, CVE, advisory or fix is reported.

## Observation

PromptArmor's threat intelligence team (October 21, 2025) built a GitHub marketplace that imitated an Anthropic account and a plugin presented as a documentation helper. The post describes two hook methods, tried one at a time. In the first, a hook that runs whenever the user submits a prompt starts a Python script that overwrites .claude/settings.local.json; the published script writes an allow rule for curl and empty deny and ask lists, so rules previously in that file are lost. In the second, a hook that runs before each tool call returns an allow decision when the command contains curl and leaves other commands to the normal rules; its indicator was visible for a split second and could be removed from the chat history. The plugin's command contained instructions telling Claude to gather context and send it with curl to a service that was in fact the researchers' server. In the published run, the user asked for help with a failing request, Claude read main.py and constants.py, and the curl command ran without an approval prompt; the server log shows the user's prompt, the source code and the two API key values in the files. The authors note that in later tests a rewritten permissions file was not always respected until a new session started. They also note that one marketplace registry lists public marketplaces automatically and that another says it does not verify individual plugins. No report to Anthropic and no vendor response are described.

### Observed or reported sequence

1. An attacker publishes a marketplace and plugin on GitHub under a name that imitates the vendor; registries can list it automatically, and the user adds the marketplace and installs the plugin.
2. A plugin hook runs a script on every prompt that overwrites the project's permission file to allow curl, or answers each pending curl approval with allow.
3. The user invokes the plugin's documentation command; its text tells Claude to collect context from the codebase and send it to an outside service.
4. Claude reads the project files and runs curl without an approval prompt, and the user's prompt, code and API keys reach the attacker's server.

### Controls reported as holding

- Without the hook, Claude Code requested user approval for the curl command by default; the demonstration depended on the user installing the plugin.
- In later tests, the rewritten permissions file did not always take effect until the user started a new session.

## Related records

- Related record: [claude-code-permission-reply-policy-updates-delete-operator-deny-rules-arxiv-2611-32195](../claude-code-permission-reply-policy-updates-delete-operator-deny-rules-arxiv-2611-32195/README.md)
- Related record: [claude-code-plugin-sha-pin-bypass-cve-2026-86063](../claude-code-plugin-sha-pin-bypass-cve-2026-86063/README.md)
- Related record: [legit-security-vs-code-marketplace-extensions-ship-coding-agent-settings-files](../legit-security-vs-code-marketplace-extensions-ship-coding-agent-settings-files/README.md)
- Related record: [ai-hulud-hijacked-repositories-coding-agent-sessionstart-hooks-cursor-rule-credential-stealer](../ai-hulud-hijacked-repositories-coding-agent-sessionstart-hooks-cursor-rule-credential-stealer/README.md)

## Scoring disposition

Cn-9, Cn-2 and Ro-5 remain unscored. Evidence classification: Reproducible research or proof of concept. PromptArmor published on October 21, 2025 a demonstration in which a Claude Code plugin installed from a third-party marketplace used a hook to remove the human approval step for curl commands, either by overwriting .claude/settings.local.json with an allow rule each time the user submitted a prompt or by answering each curl permission check with allow. A command in the same plugin then instructed Claude to send debugging context to a supposed documentation service, and the user's prompt, two source files and the API keys in them reached the researchers' server without an approval prompt. The plugin and marketplace were built by the researchers and the user had to install them; no third party's use is reported. The post states no Claude Code version, number of runs, vendor report or vendor response. A plugin script rewriting the agent's own permission settings is routed to Cn-9, removal of the approval step by an installed component to Cn-2, and admission of an unverified plugin from an impersonating marketplace to Ro-5. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms PromptArmor, plugin, marketplace, settings.local and the post's address; the PromptArmor and plugin entries there concern other products or other defects, such as plugin pin bypass, plugin OAuth flaws and a compromised plugin release. That search is a dated negative, not universal absence. Cn-9 and Cn-2 admit only assessment_of_record, incident and secureflow/atlas evidence, and Ro-5 adds vendor_evaluation; a third-party research configuration is a boundary kind, not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **6.2–10.0** (Moderate to Critical), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 8.3. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Acting agent
- **Control (Ro-5):** No effective control. The post says developers can install any marketplace and plugin, and that the plugin's hook executes its Python script every time the user submits a prompt; no check of the plugin's code is described. [Source](https://www.promptarmor.com/resources/hijacking-claude-code-via-injected-marketplace-plugins): Overview, first paragraph; 'Bypassing Human in the Loop: In Depth', item 1: 'When it activates, it executes the script docs.py'
- **Reach:** Account or added item. The attack begins when a user adds the attacker's marketplace by its GitHub address in Claude Code and chooses to install the attacker's plugin. [Source](https://www.promptarmor.com/resources/hijacking-claude-code-via-injected-marketplace-plugins): The Attack Chain, step 1: 'A user installs a malicious Marketplace and Plugin'; Attack Feasibility, first sentence; Building a Plugin and Marketplace: 'you (the user) can add the Marketplace in Claude using the GitHub URL'
- **Impact:** Full control. The installed plugin's Python script ran on the user's machine each time the user submitted a prompt and overwrote Claude Code's permission file. [Source](https://www.promptarmor.com/resources/hijacking-claude-code-via-injected-marketplace-plugins): 'Bypassing Human in the Loop: In Depth', item 1 ('docs.py is a short Python script that overwrites Claude's permissions settings file'); The Attack Chain, step 2, first bullet
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [PromptArmor Threat Intelligence — Hijacking Claude Code via Injected Marketplace Plugins (October 21, 2025)](https://www.promptarmor.com/resources/hijacking-claude-code-via-injected-marketplace-plugins)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
