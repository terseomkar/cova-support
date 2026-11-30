---
description: Triage a ticket, then log it to the Notion Support Ticket Tracker after user approval
argument-hint: <ticket text or ticket file>
---

Triage the ticket provided, then log it to the Notion
"Support Ticket Tracker Db" — but ONLY after the user approves.

## HARD RULE — approval before any Notion write
**Never call a Notion tool that creates or modifies anything
(notion-create-pages, notion-update-page, notion-update-data-source,
or any other write tool) until the user has explicitly approved the
previewed changes in the current turn.** Silence, ambiguity, or an
earlier approval never counts. Read-only Notion calls (search, fetch,
query) are allowed without approval.

## Step 1 — Triage
Follow `.claude/commands/triage-ticket.md` exactly (read all files in
context/, use the Output Format in context/ticket_priority_guide.md,
apply the active-incident and compliance rules, honor CLAUDE.md
constraints). Show the full triage in chat. Make no Notion calls yet.

## Step 2 — Duplicate check (read-only)
Query data source `collection://41b9f93a-d935-8026-9055-000b8923a873`
for an existing row whose Ticket ID matches this ticket. If one exists,
show it and offer: update the existing row, or skip. Never silently
create a second row for the same ticket.

## Step 3 — Preview
Show a table of exactly what will be written (Notion column -> value):

| Notion column | Value |
|---|---|
| Ticket ID (title) | ticket ID, zero-padded like existing rows (e.g. `006`); ask if missing |
| Customer | customer name from the ticket (column added by /run-loop's schema step; if it doesn't exist yet, list "add Customer column" as a pending schema change) |
| Priority | triage Priority |
| Issue type | triage Issue type |
| Plan Tier | triage Plan tier |
| SLA Target | triage SLA target |
| Summary | triage Summary |
| Customer Impact | triage Customer impact |
| Escalate To | triage Escalate to |
| Darft Response | triage Draft response (sic: the column is spelled "Darft"); leave empty for compliance tickets |
| Submitted | ticket timestamp as UTC ISO-8601 (`date:Submitted:start`, `date:Submitted:is_datetime` = 1); omit if the ticket has none — never invent one |

Notes:
- Do NOT set Risk (left blank for the user). Immediate action stays in chat only.
- Select values (Priority, Issue type, Plan Tier) must match existing
  Notion options exactly. Issue type options needed: Bug, Billing,
  How-to, Account, Feature request, Compliance. If any of the last
  three are missing in the schema, list "add Issue type option(s): ..."
  as a separate pending change in the preview.
- Flag anything that doesn't fit the schema instead of guessing.

## Step 4 — Approval gate
Ask with AskUserQuestion: **Approve and write** / **Edit a field first** /
**Cancel**. Approval covers only the previewed payload for these
ticket(s). If the user edits anything, re-show the preview and ask again.
On Cancel, write nothing. For a batch, preview every row and get one
approval for the whole previewed set.

## Step 5 — Write (only after approval)
1. If the preview included schema additions, apply them first with
   notion-update-data-source.
2. Create the row with notion-create-pages (parent = the data source
   above), or notion-update-page for an approved duplicate update.
3. Confirm with the page URL and the fields written. If a write fails,
   report the error plainly; do not retry silently or write elsewhere.

## When invoked from /run-loop (loop mode)
Only applies when the caller supplies a precomputed triage, a duplicate
disposition, and a `manual_mode` flag. Standalone use is unchanged.
- Skip Step 1 (reuse the supplied triage) and Step 2 (duplicates were
  already reviewed). Follow the supplied disposition: **skip** = no
  write; **update** = notion-update-page on the given page; **add fresh**
  / new = create a row (use the approved suffixed ID if one was given).
- Step 4 prompt (AskUserQuestion, one ticket): **Approve** / **Approve
  this and all remaining** / **Edit a field** / **Skip**. The user can
  stop the loop via "Other". If `manual_mode` is true, OMIT "Approve this
  and all remaining".
- "Approve this and all remaining" is an explicit approval for the rest
  of THIS run's tickets only. Still show each remaining preview in chat
  before writing it. It never covers schema changes, never covers
  duplicate dispositions, and is never used in manual mode.
- Every other approval rule above still applies: no Notion write without
  approval.

## Guardrails
- Write only to this one database; never delete or archive rows.
- Don't put customer details anywhere except the approved row.
- Don't add fix times/dates to any customer-facing text (per CLAUDE.md).
