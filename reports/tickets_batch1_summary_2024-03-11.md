# Cova — Ticket Batch 1 Summary
**Batch:** `data/tickets_batch1.md` · **Week of:** March 11, 2024 · **Tickets:** 10

## Priority overview
| Priority | Count | Tickets |
|---|---|---|
| Critical | 3 | 001, 006, 008 |
| High | 3 | 002, 004, 007 |
| Medium | 2 | 005, 010 |
| Low | 2 | 003, 009 |

## Ticket summaries
| Ticket | Customer (Tier) | Summary | Priority | Escalate to |
|---|---|---|---|---|
| 001 | TechFlow Inc (Enterprise) | Bulk CSV import reported success but created only 12 of 180 users, blocking Thursday's company-wide rollout. | **Critical** | Engineering lead + Technical (Priya Osei); flag account manager |
| 002 | Meridian Law Group (Professional) | Billing page shows only 3 of the 18 months of invoices needed for an audit starting Monday. Matches **INC-2024-108**. | High | Billing (Carlos Vega) |
| 003 | Bright Futures Nonprofit (Starter) | Customer can't find where to add a new team member. | Low | Frontline support agent (no escalation) |
| 004 | Cascade Retail (Growth) | All 14 automation rules stopped firing around 2 a.m., so 300+ tickets a day are landing in the general queue. Matches **INC-2024-112**. | High | Engineering via INC-2024-112 (Priya Osei) |
| 005 | NorthPoint Consulting (Professional) | Integration keeps hitting API rate limits that seem lower than documented; customer asks about higher limits. | Medium | Technical support tier (Priya Osei) |
| 006 | Sunrise Medical Center (Enterprise) | Customer needs a signed HIPAA BAA today or may suspend their account. | **Critical** | Compliance (Carlos Vega), same day; flag account manager |
| 007 | BlueWave Marketing (Growth) | About 40 canned responses disappeared overnight without the customer deleting them. Possibly the known bug after workspace migration.* | High | Technical (Priya Osei) |
| 008 | Granite Financial (Enterprise) | SSO fails with a SAML assertion error after an Azure AD policy change, locking out all 195 users. | **Critical** | Engineering lead + Technical (Priya Osei); flag account manager |
| 009 | Pixel Creative Studio (Starter) | Feature request for a dark mode option. | Low | Frontline support agent; log as a feature request |
| 010 | Harbor Logistics (Growth) | All 4 report templates pull data from the wrong week since the March 9 update. Matches a **known bug** (patch planned, timing not guaranteed). | Medium | Technical (Priya Osei) |

\*Becomes Critical if the canned responses turn out to be permanently deleted. Confirm whether a workspace migration happened before treating it as the known bug.

## Escalation load
| Owner | Tickets |
|---|---|
| Engineering lead (immediate) | 001, 008 |
| Priya Osei — Technical | 001, 004, 005, 007, 008, 010 |
| Carlos Vega — Billing / Compliance | 002, 006 |
| Account managers (churn risk) | 001, 006, 008 |
| Frontline agent only | 003, 009 |

## Notes
- **Possible incident:** 004 and 007 both involve customer setup that broke overnight without any customer action. Ask engineering to check whether they're linked.
- **Critical order:** 008 (full outage now), then 006 (legal deadline today), then 001 (oldest ticket; Thursday deadline).
