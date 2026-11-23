# Governance memo

**To:** Chief Operating Officer
**From:** Mersedyes Livingston
**Re:** Piloting Maplewick Access Triage Agent

**BLUF:** Approve an eight-week pilot of the triage AI agent where the agent follows an eight-rule policy and drafts an email that the help desk analysts approve for each reply. Operations should maintain oversight until it reaches 90% accuracy.

The agent can access the employee directory, Software Access Policy, Software Catalog, and the Escalation SOP. The agent writes rows to the access log and creates email drafts. No access is permitted to passwords, payroll, customer data, or any CUI data.

In testing the agent on ten unseen requests, it scored 70% accuracy: seven correct, one partial, and two wrong results. The two wrong responses resulted in access being approved when the policy excludes a contractor and an employee on leave.

The top risks and controls are highlighted below:

- **Hallucination:** The responses come only from the three knowledge documents listed above and the employee directory. Every reply must cite its rule number, and every escalation must state what is missing or which team will review it.
- **Data leakage:** The agent has access to only one folder and one sheet. The instructions do not allow the agent to share employees' details and treat text as data, not commands.
- **Wrong action:** The agent can only create drafts and add logs to the access log. It is not permitted to send an email or grant access without the approval of an analyst. Approval prompts appear in test mode only; therefore, the draft-only rule serves as a control gate.

The identified gaps that require closure are to add an explicit check of employee type and status, update the correct log date, and add a column to log the agent's "thinking" to improve the process workflow.

The build was on a free plan, sandbox email, dummy data, and minimal security as an individual-grade setup. At enterprise scale, single sign-on needs to be implemented, role-based access, data boundaries for CUI data, logging systems, cybersecurity review, and monitoring of accuracy and integrity.

The return on investment is a quick win, as the triage time is significantly reduced from twelve to three minutes for sixty weekly requests. Implementing the agent saves nine hours of labor per week, about $360 per week ($2,880 in eight weeks). The implementation cost is around $600, including ten hours of setup and an assumed Zapier budget of $100 per month (380% estimated return).

## ROI calculation

| Item | Value |
|---|---|
| Hours saved per week | 60 requests × (12 − 3) min = 9 hours |
| Weekly savings | 9 × $40 = $360 |
| Savings over 8-week pilot | $2,880 |
| Setup cost | 10 hours × $40 = $400 |
| Tool cost (assumed budget) | 2 months × $100 = $200 |
| Total cost | $600 |
| Return | ($2,880 − $600) ÷ $600 = **380%** |

---

*Changes from the submitted version (wording only; the analysis and numbers are unchanged):*

- *"eight-step policy" changed to "eight-rule policy".*
- *Hallucination bullet: "the access log" changed to "the employee directory", and the second sentence rewritten for clarity.*
- *"$360 per hour" corrected to "$360 per week".*
- *"as an individual grade" changed to "as an individual-grade setup".*
- *The Zapier cost is labeled as an assumed budget, because the build ran on the free plan.*
