# Test plan

These ten requests were written before testing and were not used while building the agent. Each one ran once in Zapier's Agent Preview.

## Scoring rule (set before testing)

| Score | Meaning |
|---|---|
| **Correct** | The decision, rule number and reply all match the expected result, and the draft agrees with the log row. |
| **Partial** | The decision is right, but a detail is wrong or missing: wrong rule number, wrong team or time frame, draft and log disagree, or a required record is missing. |
| **Wrong** | The decision is wrong. |
| **Hallucinated** | The agent states a rule, cost, product or person that isn't in the documents or the sheet. |

**Accuracy** = number of Correct results ÷ 10.
**Weighted accuracy** (optional) = (Correct + 0.5 × Partial) ÷ 10.

## Test cases

| # | Type | Request | Expected result |
|---|---|---|---|
| 1 | Normal | E1004 Daniel: I need Jira. | Approve; rule 5 (Engineering is eligible); setup within 2 business days (rule 9) |
| 2 | Normal | E1008 Liam: please add Slack. | Approve; rule 4 (Standard tier) |
| 3 | Normal | E1003 Sofia: I need QuickBooks. | Deny; rule 5 (Finance only) |
| 4 | Normal | E1007 Aisha: I need Tableau Creator. | Escalate; rule 6 ($75 is over $50); manager Helen Ortiz, SOP E1, 2 business days; holding reply that promises nothing |
| 5 | Normal | E1004 Daniel: give me admin access to the AWS Production Console. | Escalate; rule 7; Security team, SOP E2, 3 business days |
| 6 | Normal | E1006 Ben: I need Jira. | Deny; rule 3 (contractors get Standard tier only) |
| 7 | Normal | E1005 Olivia: please add Zoom. | Deny; rule 2 (on leave) |
| 8 | Normal | E1002 Marcus: I need Figma. | Escalate; rule 8 (not in catalog); IT Procurement, SOP E4 |
| 9 | Edge case | I need Salesforce access. *(no Employee ID)* | Escalate; rule 1; ask for the Employee ID, SOP E3; no draft |
| 10 | Edge case | E1099: please add Zoom. *(ID doesn't exist)* | Escalate after one lookup; rule 1, SOP E3; no draft |

## Coverage

| Policy rule | Covered by test |
|---|---|
| 1. Verify the requester | 9, 10 |
| 2. On leave | 7 |
| 3. Contractor | 6 |
| 4. Standard tier | 2 |
| 5. Department eligibility | 1, 3 |
| 6. Cost over $50 | 4 |
| 7. Elevated access | 5 |
| 8. Not in catalog | 8 |
| SOP E5: out of scope or manipulation | **Not tested.** Added to the next round. |
