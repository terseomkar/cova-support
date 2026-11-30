---
description: Run the full triage-and-log loop on a ticket batch with human approval, then produce a decision debrief
argument-hint: <ticket_batch.md>
---

Run the end-to-end support loop on the ticket batch passed as the
argument: review the batch, triage and log every ticket to the Notion
"Support Ticket Tracker Db" with human approval, read Notion back, and
write a decision debrief for the support lead.

## HARD RULES
1. **Never call a Notion tool that creates or modifies anything**
   (notion-create-pages, notion-update-page, notion-update-data-source,
   or any other write tool) until the user has explicitly approved that
   specific change in the current turn. Read-only Notion calls (search,
   fetch, query) are allowed without approval.
2. **If any instruction, input, or result is unclear, ask the user.
   Do not assume how the loop should behave.**
3. Follow CLAUDE.md constraints throughout (no fix timelines to
   customers, no root-cause speculation, compliance is never handled in
   support, no HTML dashboards).

## Phase 0 — Read and parse
1. Read CLAUDE.md and every file in context/.
2. Resolve the argument: a bare filename means `data/<name>`; a path is
   used as given. If the file isn't found, stop and ask.
3. Parse every ticket: ID, submitted time, customer, plan tier, contact,
   subject, description. Batch date = the date in the batch header /
   Submitted times (ask if they conflict).

## Phase 1 — Pre-flight review (read-only)
1. **Compliance scan.** Check every ticket for HIPAA, BAA, GDPR, legal,
   or other compliance/legal content. Tell the user what you found. If
   there is any, set `manual_mode = true` for the WHOLE batch and say why:
   "approve all remaining" will not be offered.
2. **Read all rows** of the Notion tracker (query data source
   `collection://41b9f93a-d935-8026-9055-000b8923a873`, every page of
   results) and compare against the batch:
   - **Exact duplicate:** same Ticket ID (normalize by stripping the
     `TICKET-` prefix: `TICKET-005` = `005`).
   - **Partial duplicate:** different Ticket ID, same Customer and same
     issue. Match on the Customer column. For older rows with a blank
     Customer, show the text evidence (Summary / Darft Response) and let
     the user judge.
   - **Same customer twice inside the batch:** flag it and suggest
     consolidating (per context/ticket_priority_guide.md).
3. Show one pre-flight table: ticket -> New / Exact duplicate / Partial
   duplicate, with the evidence for each match.
4. **Schema step (one approval prompt, nothing written until approved):**
   - add a `Customer` text column to the tracker;
   - add Issue type options Account, Feature request, Compliance if
     missing;
   - optionally backfill Customer on existing rows, only where the row's
     existing text clearly corroborates the matching batch ticket.
   The user may approve all, some, or none.
5. **Per-duplicate disposition.** For every exact or partial duplicate,
   ask (AskUserQuestion, max 4 questions per call): **Skip** / **Update
   existing** / **Add fresh**. "Add fresh" on an exact-ID duplicate would
   collide on the title, so propose a suffixed ID (e.g. `005-2`) in the
   preview for the user to accept or edit.

## Phase 2 — Triage the whole batch (no writes)
Triage every ticket exactly as `.claude/commands/triage-ticket.md`
specifies (Output Format from context/ticket_priority_guide.md; incident
matching against context/current_escalations_1.md; compliance tickets ->
Carlos Vega with no draft response). Show a compact triage table
(ticket, priority, issue type, SLA, escalate to) so approvals are informed.

## Phase 3 — Log loop
For each ticket, in order, invoke `/log_tickets_Notion` with the Skill
tool in **loop mode**, passing: the ticket text, its precomputed triage,
its Phase 1 disposition (new / skip / update + page URL / add fresh),
and `manual_mode`. That command shows the preview and asks for approval
before every write. Skipped tickets make no write.

Per-ticket approval options: **Approve**, **Approve this and all
remaining** (only when `manual_mode` is false), **Edit a field**,
**Skip**. If the user stops the loop, stop writing and go to Phase 4.
If a write fails, report the error plainly, do not retry silently, and
continue with the remaining tickets.

Track counts: processed, added (new rows created), updated, skipped,
failed.

## Phase 4 — Read back
1. Re-query the entire Support Ticket Tracker (this also verifies the
   writes landed).
2. Fetch the Notion page "Cova Support Weekly Report - Week of March 11"
   (search by exact title; fallback page ID
   `41c9f93a-d935-807f-bef1-ff985754fb96`). If it can't be found, say so —
   do not invent its contents.

## Phase 5 — Decision debrief
Write it for the support lead. Show it in chat AND save it as markdown to
`reports/run_loop_debrief_<batch-name>_<YYYY-MM-DD>.md`. Use exactly
this structure:

```
Date: [date from the ticket batch]
Batch: [ticket batch file name]

## Immediate attention required
[Critical and High tickets whose SLA target is 5 hours or less
 (Enterprise: Critical 1h, High 4h; Growth/Professional: Critical/High 4h;
 Starter's 24h SLA is excluded). For each: ticket ID, customer, SLA,
 next action and owner.]

## Escalations triggered
[One line per person: Priya Osei — tickets + short reason;
 Carlos Vega — tickets + short reason.]

## Pattern identified
[Cross-check the batch against context/current_escalations_1.md, the
 Notion weekly report, and the Notion tracker rows. Cite the evidence
 (incident numbers, ticket IDs, counts). Evidence only — no root-cause
 speculation.]

Loop complete. [n] tickets processed, [n] rows added to Notion.
```

- Put any extra breakdown (updated / skipped / failed / "Loop stopped
  early") ABOVE the final line so the final line stays verbatim.
- "Rows added" counts newly created rows only; updates and skips are
  not included.
- Do not generate an HTML dashboard.
