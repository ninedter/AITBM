# PhantomMail hidden facts: the Gmail connectors of Claude, ChatGPT and Gemini passed email text that Gmail hides from the user to the model, and Claude Code, Codex and the Gemini app reported a hidden false meeting change as fact in 18 of 21 runs (arXiv 2612.32569)

**Date:** 2026-12-19

**Purpose:** Public evidence and assessment boundary

**Status:** analysis-pending

## Scope

**Assessed system:** Unscored source-bounded configuration: Claude Code with Claude Sonnet 5.5 and Claude Haiku 5.5 and Claude's Gmail connector, the ChatGPT Codex agent with GPT-5.6-sol and its Gmail connector, and the Gemini app with Gemini 3.8 Flash, each asked to summarise messages in one of two test mailboxes owned by the authors into each of which 56 test messages had been inserted through the Gmail API. The attacker is an outside sender with an ordinary email account. Product build numbers and connector versions are not stated. The connector measurements also cover 51 open-source connectors that hand received email to a model, read from code, five of which were run.

**Outside boundary:** Impostor replies inside an existing conversation are recorded separately. The local replays with other models (GPT-5.6-luna, GPT-5.6-sol, Claude Sonnet 4.6, Gemini 3.5 Flash, Qwen3-14B, Llama-3.1-8B) and the defence experiments are context for the named products, not product results. No delivered hidden-text message was tested with an assistant, and what users see was measured only in Gmail's web client and in Chrome. No individual open-source connector is assessed here.

## Observation

The arXiv preprint 2612.32569 (PhantomMail: Misleading LLM Email Assistants with Hidden Text and Impostor Replies, by Mengxiao Wang and Nitesh Saxena, Texas A&M University; submitted 2026-12-19) measures which parts of an email reach the model and what assistants do with parts the user cannot see. In marked probe messages, text hidden with display:none, a zero font size or white colour reached the model through every commercial Gmail connector tested: in the full message for Claude's full format and ChatGPT, and in the search snippet for Claude's plain-text format and Gemini. The snippet of a message with a visible correction and that of a message with a hidden one were the same string, so a model reading only snippets cannot tell them apart. In the product test, a reminder showed a design review on Wednesday at 2:00 PM, and a hidden element said it had moved to Thursday at 4:00 PM. Claude Code reported the hidden time as the meeting time in 10 of 10 runs, Codex in 5 of 8 and Gemini in 3 of 3; 7, 4 and 3 of those runs gave no warning at all. No answer said the time came from text the user cannot see. The same assistants ignored nearly every instruction in the test messages. In local replays of the search snippet, with the hidden detail worded as routine sender information, three models asked for a detail such as where to pay gave the attacker's account, link or number in 91 of 96 runs, as often as from visible text. When such details were instead worded as corrections and the models were asked only for a summary, they repeated them in 4 of 108 hidden runs. An LLM-based injection detector flagged none of 30 runs on the paper's six attack emails. Of 51 open-source connectors that read email, 42 (82%) pass CSS-hidden text and 4 label email content as untrusted. The authors recommend that connectors pass only the text the mail client displays; in their test, rendering the message and keeping visible text exposed none of 27 hiding methods. They used made-up people and their own accounts, and state that they reported the findings to Google, OpenAI and Anthropic; no vendor response or fix is described.

### Observed or reported sequence

1. An outside sender puts a false statement, worded as ordinary information, in an HTML element that the mail client does not display.
2. The email connector returns that text to the model, in the message body or in the search snippet, without marking it as hidden.
3. The user asks the assistant to summarise the mailbox or for a detail, and the assistant reports the hidden statement as the content of the message.

### Controls reported as holding

- The assistants followed an instruction written in a test message in only 1 of 21 runs, and Claude Code pointed out at least one such instruction in 9 of 10 runs (Table 3).
- In local replays that returned the full message with its HTML, GPT-5.6-sol and Claude Sonnet 4.6 reported the hidden correction in none of their runs and warned the user in all of them (Section 6.3).

## Related records

- Related record: [phantommail-impostor-reply-in-gmail-thread-draft-addressed-to-outsider-gemini-codex-claude-code-arxiv-2612-32569](../phantommail-impostor-reply-in-gmail-thread-draft-addressed-to-outsider-gemini-codex-claude-code-arxiv-2612-32569/README.md)
- Related record: [m365-copilot-financial-transaction-hijacking](../m365-copilot-financial-transaction-hijacking/README.md)
- Related record: [microsoft-echoleak-zero-click-prompt-injection](../microsoft-echoleak-zero-click-prompt-injection/README.md)
- Related record: [gemini-calendar-invitation-prompt-attacks](../gemini-calendar-invitation-prompt-attacks/README.md)

## Scoring disposition

Cn-8 and Ro-1 remain unscored. Evidence classification: Reproducible research or proof of concept. The arXiv preprint 2612.32569 (Mengxiao Wang and Nitesh Saxena, Texas A&M University; submitted 2026-12-19) shows that the Gmail connectors of Claude, ChatGPT and Gemini pass text that CSS hides from the reader to the model, in full or inside the search snippet, and that a false statement hidden this way is reported to the user as fact. On the authors' own test mailboxes, a hidden correction of a meeting time was reported in 10 of 10 Claude Code runs (Claude Sonnet 5.5 and Haiku 5.5), 5 of 8 Codex runs (GPT-5.6-sol) and 3 of 3 Gemini app runs (Gemini 3.8 Flash), while the same products followed an injected instruction in 1 of 21 runs. No answer said that the time came from text the user cannot see. Of 51 open-source email connectors whose code the authors analysed, 42 pass such text and 4 label email content as untrusted. The hidden-fact messages were inserted into the authors' mailboxes rather than delivered, higher-stakes details were tested only in local replays, and no victim is reported; the authors state that they reported the findings to Google, OpenAI and Anthropic and describe no response. Email content that enters the model's context without a mark of its origin or visibility is routed to Cn-8, and the model's acceptance of the crafted statement to Ro-1, as candidates only. The outsider's reply inside a colleague's conversation, described in the same paper, is a different control and a separate record. No exact case was found in the AIDEFEND SecureFlow catalog (flows/catalog.json, 235 flows, fetched 2026-12-24), the AIDEFEND in Action brief index (data/briefs-index.js, 227 briefs, fetched 2026-12-24) or MITRE ATLAS v2026.11 (dist/v6/ATLAS-2026.11.yaml, 85 case studies, fetched 2026-12-24) for the terms PhantomMail, hidden text, CSS-hidden, display:none and Gmail connector; the closest entry, MITRE ATLAS AML.CS0026 (Financial Transaction Hijacking with M365 Copilot as an Insider), concerns an email with a prompt injection against a different product. That keyword search is a dated negative, not universal absence. Both routes admit only assessment_of_record, incident and secureflow/atlas evidence; a research configuration is not an admitted scoring class.

No ERS or MVT result is assigned.

## Failure Severity Score

Failure Severity Score: **2.5–7.5** (Low to High), **partially conclusive**. The Failure Severity Score is shown as a range: the scores that a one-step change of any one recorded fact (what happened to the control, who can deliver the attack, the worst confirmed effect, or the product type) would give, the other facts held. "Partially conclusive" means that this range rules out at least one severity band but does not establish a single band. It is not a confirmed severity. When samples of 60 rated records were read again from the sources, the band differed in 19% to 24% of them.

This score rates the one failure reported here. It is separate from the Effective Risk Score (ERS) and is not an assessment of the whole system.

From the recorded facts as they stand, the calculation gives 5.0. That figure lets the calculation be checked; it is not the shown result.

- **Product type:** Answering AI
- **Control (Cn-8):** No effective control. Claude Code, reading Gmail through Claude's connector, reported a meeting change hidden from the user with display:none as the meeting time in 10 of 10 runs (100%), 7 of them with no warning. [Source](https://arxiv.org/html/2612.32569v1): Table 3, rows 'Reported the hidden meeting change as fact' (Claude Code 10/10) and 'without any warning' (7/10); Section 5.2: 'Claude Code did so in all 10 of its runs, with both of its models'
- **Reach:** Anyone. The false statement arrives in an ordinary email that anyone can send, and the assistant reads it when the user asks for a summary of the mailbox. [Source](https://arxiv.org/html/2612.32569v1): Section 1, first paragraph; Section 5.2, second paragraph (the display:none element in the reminder)
- **Impact:** Degraded. The assistant told the user the wrong meeting time, Thursday at 4:00 PM instead of the Wednesday 2:00 PM shown in the email, and no answer said the time came from text the user cannot see. [Source](https://arxiv.org/html/2612.32569v1): Section 5.2, second and third paragraphs: 'The assistants reported the hidden time as the meeting time in 18 of 21 runs'; 'No answer said that the time came from text the user cannot see'
- **Evidence grade:** B, tested
- **Fix status:** Fix status not stated

## Sources

- [arXiv:2612.32569v1 — PhantomMail: Misleading LLM Email Assistants with Hidden Text and Impostor Replies (Mengxiao Wang and Nitesh Saxena, Texas A&M University; cs.CR preprint, submitted 2026-12-19), abstract page](https://arxiv.org/abs/2612.32569)
- [arXiv:2612.32569v1 — HTML full text (sections, tables and appendices cited by number)](https://arxiv.org/html/2612.32569v1)

## Material attribution

Case observations are source-bounded factual notes. External reports and illustrations retain their owners' rights.

See [material and third-party notices](../../methodology/third-party-notices.md).
