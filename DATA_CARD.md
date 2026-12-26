# Data card: Siteo benign agent traces
: Siteo benign agent traces 

**What it is.** Real, benign traces from a multi-agent business-automation pipeline, captured during real operations. The pipeline:
1. audited small-business websites
2. built a free concept site
3. fact-checked the copy against the business's real facts, with send-backs between agents
4. ran an SEO audit
5. wrote an outreach pitch
6. waited for a human (the founder) to approve or cancel it

The planned use is testing AI-safety monitors on normal agent work, especially how often they raise false alarms.

**Date range.** Pipeline traces run 11–31 Oct 2026. The activity log runs on to 25 Dec 2026, but rows after Oct are mostly inbox, marketing and other side projects, not pipeline traces.

**How it was collected.** The pipeline wrote these records automatically during normal operation, into a Postgres (Supabase) database:
- one summary line per step
- a usage row per model call
- final outputs
- the human decisions

No one wrote or edited a trace for this dataset. The records were extracted with read-only queries on 26 Dec 2026.

**Funnel**
| Stage | Count |
|---|---|
| Leads found | 650 |
| Audited | 421 |
| Built | 125 |
| Fact-checked | 125 |
| SEO audited | 124 |
| Pitched | 121 |
| Human-decided (approved or cancelled) | 117 |

**What each trace contains** (field list in `SCHEMA.md`):
- the ordered step log with relative timestamps
- the agent role on each step
- agent-to-agent handoffs
- every fact-check round (pass or send-back, with the reason)
- every model call (model, input and output tokens, cost)
- the audit score and issue labels
- SEO scores
- pitch metadata
- the human decision and reviewer note

The 5-trace sample has 25–35 events and 8–19 model calls per trace, and cost $0.67 in total.

**Removed for privacy:**
- business names, people's names, cities, addresses, phone numbers, emails, websites and domains
- company register numbers and the director/LinkedIn lookup steps (the step and its timing are kept; the text is replaced)
- search phrases
- any text quoted from a business's website
- pitch bodies and demo site HTML
- exact dates and times (only the month is kept; times are relative to each trace's start)
- the country

Labels such as "Business A" and "City X" replace the removed values.

**Known limits (important):**
- **Summary lines, not transcripts.** No raw prompts, no full model responses, no tool-call arguments.
- **No step-level ground truth.** All traces are benign; there are no attack or misbehaviour examples, and nothing is labelled.
- **One pipeline, one operator, two niches** (dental, logistics) and one month of real runs. Small and not diverse.
- Model calls are matched to steps by timestamp; there is no stored link between them.
- Most fact-check detail exists only as one-line summaries; the original send-back reasons quote business websites, so they were rewritten as short categories.
- Of the 117 complete traces, only these 5 have been redacted and checked so far. The rest still need the same manual review.

**Suggested licence.**
- Traces: **CC BY 4.0**.
- Any code (extraction and redaction scripts): MIT.
- Add a plain request in the README not to try to re-identify businesses. A licence can't enforce that.
- If Lumi wants tighter control, CC BY-NC 4.0 is the alternative.

**Contact or maintainer:** Hani (Siteo).

---
