# Maplewick Access Triage Agent

An AI agent, built in Zapier Agents, that triages software access requests for an IT help desk. It finds the requester in the employee directory, applies a nine-rule access policy (eight decision rules plus setup time), drafts a reply for an analyst to review (it never sends one), and logs every decision for audit.

> **Fictional company, fictional data.** Maplewick Software, its employees and its policies were invented for graduate coursework (USI MBA, Fall 2026). The business problem comes from real help desk experience. All email addresses use the reserved `example.com` and `maplewick.example` domains.
>
> **Companion project:** [Maplewick Support Chatbot](https://github.com/Mersedyes/Chatbot), a customer-facing support chatbot for the same fictional company.

## The problem

| Metric | Today (manual) |
|---|---|
| Company | 308 employees, 5 help desk analysts |
| Volume | About 60 access requests per week |
| Effort | About 12 minutes per request to look up the employee, check the catalog and policy, decide, email and log |
| Cost | About 12 analyst hours per week, roughly $25,000 per year at $40/hour |
| Wait time | About 1 business day before the requester hears back |

A fixed form or rule-based automation can't read a free-text request like "can I get Jira?", and the manual process is slow. An agent can read the request, apply the policy and draft the reply in minutes, while an analyst still approves every reply before it goes out.

## Architecture

```mermaid
flowchart LR
    R["Employee request (free text)"] --> T["Trigger: On Demand"]
    T --> I["Instructions: role, scope, ordered steps, self-check, safety"]
    I --> K[("Knowledge: Access Policy, Software Catalog, Escalation SOP")]
    I --> L["Tool: Sheets lookup, Employees tab"]
    I --> D["Tool: Gmail Create Draft"]
    I --> W["Tool: Sheets create row, Access Log tab"]
    D --> H{"Analyst reviews draft"}
    H -->|approve| S["Analyst sends reply"]
    H -->|edit or reject| E["Analyst handles manually"]
```

![Zapier agent configuration](docs/images/architecture.png)

| Component | Setting |
|---|---|
| Trigger | On Demand |
| Instructions | [agent/instructions.md](agent/instructions.md) |
| Knowledge | [knowledge-base/](knowledge-base): 3 documents, uploaded as Google Docs |
| Tool 1 | Google Sheets: Lookup Spreadsheet Row (Employees tab, by Employee ID) |
| Tool 2 | Gmail: Create Draft |
| Tool 3 | Google Sheets: Create Spreadsheet Row (Access Log tab) |

Full setup steps: [agent/configuration.md](agent/configuration.md).

## Design decisions

| Decision | Why |
|---|---|
| Gmail **Create Draft**, not Send | Zapier only asks for approval before actions in test mode. Outside test mode, the draft-only tool is the real human-in-the-loop control. |
| Rules applied in a fixed order (1, 2, 3, 8, 7, 5, 6, 4), stopping at the first match | Identity, leave and contractor checks must win over the rules that approve. |
| One lookup, by Employee ID only, never by name | Avoids matching the wrong person and stops the agent from browsing the directory. |
| Every reply cites a rule number | Makes each decision checkable against the policy. |
| Request text treated as data, not instructions | Basic prompt-injection guard: "ignore the rules" gets escalated, not obeyed. |
| Drive, spreadsheet and worksheet set to specific values | The agent can't pick a different file or tab at run time. |

## Results

Ten requests the agent hadn't seen during the build, scored against a rule set before testing ([test plan](evaluation/test-plan.md)).

| Score | Count |
|---|---|
| Correct | 7 |
| Partial | 1 |
| Wrong | 2 |
| Hallucinated | 0 |

**Accuracy: 70%** (75% if a Partial counts as half). The pilot target is 90%. Test-by-test details: [evaluation/results.md](evaluation/results.md).

## What went wrong

- **Wrong approvals (tests 6 and 7).** A contractor was approved for Jira, which rule 3 denies, and an employee on leave was approved for Zoom, which rule 2 denies. In both cases the agent went straight to the approval rules and skipped the Type and Status checks, even though the instructions list those checks first and the self-check asks about them. Both worked examples in the instructions are rule 5 decisions, which may have pulled the model toward rule 5.
- **No audit trail (test 9).** With no Employee ID, the agent correctly asked for one, but it wrote no log row.
- **Log dates.** Tests run after 7 PM Eastern on Nov 15 were logged as Nov 16, while the 6:53 PM first run was logged as Nov 15. That pattern fits the agent stamping dates in UTC.
- **Inconsistent rule column.** The log mixes "Rule 4", "5" and "rule 1" in the same column.

## What I'd change next

1. **Move the hard checks out of the prompt.** Add computed columns to the Employees tab (for example, "Can request" = No when Status is On Leave, and "Max tier" = Standard for contractors), or add a filter step before the agent. Then the model reads an answer instead of having to remember a check.
2. Add worked examples for rules 2 and 3, not only rule 5.
3. Log every outcome, including a `NEEDS INFO` decision with Employee ID `MISSING`.
4. Name the timezone (America/New_York) and the rule format (`Rule N`) in the instructions.
5. Remove Zapier's default **Visit Site & Web Search** tool. Right now "never use web search" is only an instruction.
6. Add the tests the first round lacked: prompt injection, an out-of-scope request (a password reset), a contractor asking for Standard-tier software (should approve), and tests 6 and 7 again as regression tests.

## Governance and ROI

- [Use-case brief](governance/use-case-brief.md): the problem, current cost and success metrics.
- [Governance memo](governance/governance-memo.md): the data the agent touches; the risks of hallucination, data leakage and wrong actions; the controls; individual vs. enterprise gen AI; and an 8-week pilot. It estimates 9 analyst hours saved per week ($2,880 over 8 weeks) against about $600 in cost, roughly a 380% return.

## Repository map

```
.
├── README.md
├── AI-USE.md                       # how AI was used to build this
├── agent/
│   ├── instructions.md             # the agent's "Instructions to follow"
│   └── configuration.md            # Zapier and Google Drive setup
├── knowledge-base/                 # the agent's 3 knowledge documents
│   ├── software-access-policy.md
│   ├── software-catalog.md
│   └── escalation-sop.md
├── data/
│   ├── employees.csv               # Employees tab (8 fictional people)
│   └── access-log-template.csv     # Access Log tab headers
├── evaluation/
│   ├── test-plan.md                # 10 tests and the scoring rule
│   └── results.md                  # scores, failure analysis, screenshots
├── governance/
│   ├── use-case-brief.md
│   └── governance-memo.md
└── docs/images/                    # screenshots
```

## AI use

See [AI-USE.md](AI-USE.md).

## License

© 2026 Mersedyes Livingston. Licensed under [CC BY 4.0](LICENSE). You may reuse and adapt this material with credit. Zapier and Gmail screenshots show those products' interfaces; the product names belong to their owners.

## Author

**Mersedyes Livingston**, MBA 601, University of Southern Indiana, Fall 2026
