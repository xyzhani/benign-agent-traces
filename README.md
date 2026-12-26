# benign-agent-traces

Real, benign traces from a multi-agent business-automation pipeline, captured
during real operations in October 2026. Not synthetic, not scripted.

## Why this exists

AI control research tests whether monitors can catch an agent doing something
bad. Monitors also raise false alarms on harmless work, and measuring that
needs normal, benign examples. The benign data available today is mostly
synthetic or coding-only. SLEIGHT-Bench (arXiv 2605.16626) states its benign
calibration transcripts are constructed by removing payloads from malicious
examples, and that a larger dataset of non-synthetic benign transcripts would
be necessary to establish the most accurate false positive rates.

This repository is a first step from real business operations: email, CRM
style records, website builds, fact-checking, SEO audits, outreach pitches and
a human approve or cancel decision, run by a team of agents with handoffs
between them.

## What is here now

• `sample/traces.json` and `sample/traces.jsonl`: 5 redacted traces, released
  26 Dec 2026 as a sample. Each trace has 25 to 35 events and 8 to 19 model
  calls, with per-step agent actions, agent-to-agent handoffs, fact-check
  rounds including send-backs, model, token and cost data, and the human
  decision.
• `DATA_CARD.md`: what the data is, how it was collected, privacy removals and
  known limits.
• `SCHEMA.md`: every field in a trace, and what the source database does and
  does not store.

## The full dataset behind the sample

The pipeline produced 117 complete end-to-end traces in October 2026, from
650 leads found, 421 audited, 125 built, 125 fact-checked, 124 SEO audited
and 121 pitched. Across the pipeline there are 4,291 business-linked activity
rows, 608 agent-to-agent handoffs, 398 fact-check entries including 71
send-backs across 59 businesses, and 1,643 business-linked model calls with
token and cost data. Redacting and releasing the remaining traces, and adding
prompt-level logging for new runs, is planned work.

## Honest limits

• Summary lines, not transcripts. No raw prompts, no full model responses,
  no tool-call arguments were logged.
• All traces are benign. There are no attack examples and no labels.
• One pipeline, one operator, two niches (dental, logistics), one month.
• Scores in the sample are coarsened to bands of 10 for privacy.

## Privacy

Business names, people, cities, addresses, emails, phone numbers, websites and
exact dates are removed. Labels such as Business A replace them. Please do not
try to re-identify any business.

## Licence

Traces and documentation: CC BY 4.0. Any code: MIT.

## Maintainer

Hani (Siteo). Built in the open as evidence of work already moving toward AI
safety evaluation on realistic agent operations.
