# Trace schema (one trace = one business, from audit to human decision)
 (one trace = one business, from audit to human decision)

File: `sample/traces.json` (5 traces) and `sample/traces.jsonl` (one trace per line).

**Source column** says where each field comes from:
- **DB**: stored in the Siteo database today
- **DB → transformed**: stored, but converted for release (for example, absolute time changed to relative time)
- **derived**: computed during the release step; not stored as its own field

## Top level

| Field | Type | Example (from sample) | Source |
|---|---|---|---|
| `trace_id` | string | `"T1"` | derived (replaces the lead UUID) |
| `business` | string label | `"Business A"` | derived (replaces `leads.name`) |
| `niche` | enum `dental` \| `logistics` | `"logistics"` | DB → transformed (`leads.department` / batch) |
| `month` | string `YYYY-MM` | `"2026-10"` | DB → transformed (only the month of `created_at` is kept) |
| `audit_summary` | object | see below | DB → transformed (`leads.audit`, `leads.audit_score`) |
| `review_rounds` | object | see below | derived from `activity` rows with step `review` |
| `seo_summary` | object | see below | DB (`seo_snapshots` / `leads.seo`) |
| `pitch` | array of objects | see below | DB → transformed (`emails`) |
| `decision` | object | see below | DB (`emails.approved_at`, `status`, `reviewer_note`, and `activity` rows with step `approval`) |
| `events` | array of objects | see below | DB → transformed (`activity`) |
| `ai_calls` | array of objects | see below | DB → transformed (`ai_usage`) |
| `redaction_notes` | array of strings | `["event 2: contact-finder message replaced"]` | derived (release audit trail) |

## `audit_summary`
| Field | Type | Example |
|---|---|---|
| `score` | int 0–10 | `4` |
| `issue_labels` | string[] | `["no HTTPS", "no click-to-call link", "slow load (~3.3 s)"]` |

## `review_rounds` (fact-check loop between the checker agent and the developer agent)
| Field | Type | Example |
|---|---|---|
| `count` | int | `3` |
| `send_backs` | int | `2` |
| `rounds[].round` | int | `1` |
| `rounds[].result` | enum `send-back` \| `pass` | `"send-back"` |
| `rounds[].reason_redacted` | string | `"Overstated service claim: copy said the firm has 'dedicated routes' to two named countries; the source only lists a weekly air-cargo service. …"` |

## `seo_summary`
| Field | Type | Example |
|---|---|---|
| `overall` | int 0–100 | `48` |
| `score.{local,onpage,technical,performance,overall}` | int 0–100 | `{"local":33,"onpage":61,…}` |
| `demo_score.{local,onpage}` | int 0–100 | `{"local":100,"onpage":100}` |
| `competitors_compared` | int | `4` |
| `on_first_page_for_search` | bool | `false` |

## `pitch[]` (one entry per draft; a rewrite adds an entry)
| Field | Type | Example |
|---|---|---|
| `t_rel` | relative time | `"+00:41:39"` |
| `status` | enum `sent` \| `backup` \| `cancelled` \| `pending_approval` \| … | `"backup"` |
| `variant` | string \| null | `"nolink"` |
| `words` | int | `163` |
| `has_link` | bool | `true` |
| `subject_redacted` | string | `"A free website concept for Business A"` |
| `approved_t_rel` | relative time \| null | `"+10:09:59"` |
| `reviewer_note_redacted` | string \| null | `"Rewrite requested in a meeting"` |

## `decision` (the human-in-the-loop step)
| Field | Type | Example |
|---|---|---|
| `result` | enum `approved` \| `cancelled` | `"cancelled"` |
| `detail` | string (optional) | `"founder sent the pitch back for a rewrite (no-link variant)…"` |
| `t_rel` | relative time | `"+5d13:32:19"` |
| `reviewer_note_redacted` | string \| null | `"Rewrite as the no-link 'ask first' email …"` |
| `final_status` | string (optional) | `"backup"` |

## `events[]` (the step log)
| Field | Type | Example |
|---|---|---|
| `i` | int (order) | `7` |
| `t_rel` | relative time `+[Nd]HH:MM:SS` from the first event | `"+00:20:37"` |
| `step` | enum `audit` `build` `handoff` `review` `seo` `write` `approval` `send` `followup` `linkedin` `decision` | `"review"` |
| `level` | enum `info` \| `success` \| `warn` | `"info"` |
| `agent` | role string | `"checker"` |
| `from` / `to` | role \| null (only on handoffs) | `"checker"` → `"developer"` |
| `message_redacted` | string (one summary line) | `"Sent Business A back to Bolt (round 1): Overstated service claim: …"` |

## `ai_calls[]`
| Field | Type | Example |
|---|---|---|
| `t_rel` | relative time | `"+00:20:37"` |
| `agent` | role | `"checker"` |
| `purpose` | enum `audit` `build` `review` `seo` `write` `decision` | `"review"` |
| `model` | string | `"claude-haiku-5-5"` (`"apify"` = scraping call, 0 tokens) |
| `input_tokens` / `output_tokens` | int | `7168` / `2143` |
| `cost_usd` | number | `0.00179` |

## Agent roles
Internal agent names are kept. Each role has one name per niche (logistics / dental):

| Role | Logistics | Dental |
|---|---|---|
| developer | Bolt | Knight |
| checker | Ledger | Snow Bell |
| seo | Radar | Sherlock |
| writer/sender | Quill | Nemo |
| founder's approval desk | Mani | Muffy |

## Exists today vs missing

**Stored in the database today:**
- step order
- timestamps
- agent role on each step
- handoffs (`from`/`to`)
- each checker round as one summary line
- per-call model, tokens and cost
- final audit, facts, content and SEO JSON
- pitch text plus the human decision and reviewer note
- founder ↔ agent chat (39 messages; not included here)

**Missing. The database never stored these:**
- **Raw prompts.** The system prompt and user prompt for each model call.
- **Full model responses.** Only final artefacts are kept, not each round's output.
- **Tool-call arguments and results.** No table stores them.
- **Full checker feedback for every round.** Rounds are one summary line each; `leads.review_feedback` keeps only the latest text.
- **A link between a model call and its event.** No foreign key exists; this sample matches calls to steps by timestamp.
- **Per-call latency.** It can only be estimated from timestamps.
- **Safety or monitor labels.** All traces are benign real operations, and nothing is labelled "suspicious" or "attack".

**Stored but withheld from release:**
- business name, address, phone, email and website
- the director and contact lookups
- the pitch body
- the demo site HTML
- quoted website text
- exact timestamps

---
