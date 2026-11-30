# Cova — Ticket Priority Guide
## How to categorize and format triage output

## Priority Definitions
- **Critical**: System down, data loss, security/compliance 
  issue, or complete business process blocked for Enterprise customer
- **High**: Major feature broken, significant customer impact, 
  time-sensitive business consequence
- **Medium**: Feature degraded, workaround available, 
  moderate customer impact
- **Low**: How-to question, feature request, 
  cosmetic issue, general inquiry

## Output Format
Always respond in this format unless instructed otherwise:

**Priority**: [Critical / High / Medium / Low]
**Issue type**: [Bug / Account / Billing / How-to / Feature request / Compliance]
**Plan tier**: [from ticket]
**SLA target**: [based on tier and priority]
**Summary**: [what is actually happening — 1 sentence, plain English; 
  include incident number if it matches an active incident]
**Customer impact**: [what this is costing them right now — 1 sentence]
**Escalate to**: [name or team from agent_role.md, 
  or "agent handles" if no escalation needed]
**Immediate action**: [specific next step, assigned to a role]
**Draft response**: [2-3 sentences to send to the customer — 
  empathetic, plain English, no jargon, no fix timelines]

## Pattern recognition
<!-- Why: Multiple similar tickets in one batch may 
mean a platform-wide incident, not individual problems. -->
- Two or more Critical/High tickets with the same symptom 
  → flag as possible incident, escalate to engineering
- Same customer appearing twice → consolidate into one ticket
