# Agent configuration

How the agent was set up in Zapier Agents on the free plan, using a separate demo Google account.

## Data setup (Google Drive)

1. In Google Drive, open **Settings > General > Uploads** and turn on **Convert uploads to Google Docs editor format**.
2. Create one folder for the demo and upload:
   - the three [knowledge-base](../knowledge-base) documents
   - the Access Requests Sheet, with two tabs: **Employees** ([data/employees.csv](../data/employees.csv)) and **Access Log** ([data/access-log-template.csv](../data/access-log-template.csv))
3. Check that each file opened as a Google Doc or Google Sheet. If one didn't convert, use **File > Save as Google Docs / Sheets**.
4. On the Access Log tab, format column A as a date.
5. Share the folder as **Anyone with the link: Viewer**. Reviewers need read access; the agent never needs a public link.

## Zapier agent

| Setting | Value |
|---|---|
| Name | Maplewick Access Triage |
| Trigger | On Demand |
| Instructions | [instructions.md](instructions.md) |
| Knowledge sources | Google Drive: Software Access Policy, Software Catalog, Escalation SOP |

### Tools

| # | Tool | Settings (each set to **a specific value**) |
|---|---|---|
| 1 | Google Sheets: Lookup Spreadsheet Row | Drive: My Google Drive · Spreadsheet: Access Requests Sheet · Worksheet: Employees · Lookup column: Employee ID |
| 2 | Gmail: Create Draft | Use **Create Draft**, not Create Draft Reply or Send Email |
| 3 | Google Sheets: Create Spreadsheet Row | Drive: My Google Drive · Spreadsheet: Access Requests Sheet · Worksheet: Access Log |

Setting the drive, spreadsheet and worksheet to specific values keeps the agent from picking a different file or tab at run time.

### About approvals

In **test mode**, Zapier asks for approval before each tool action. When the agent runs from its trigger, it doesn't ask. So the approval prompt is not a production control. The real human-in-the-loop control is that the agent can only **draft** email: an analyst reviews and sends every reply.

### Default tools

Zapier adds **Visit Site & Web Search** by default, and it stayed on in this build. The instructions forbid web search, but that limit is only an instruction. Remove this tool before any pilot.

## First run

Used to confirm the build before formal testing:

```text
E1003 Sofia: please add Zoom for me.
```

Expected: APPROVE, rule 4 (Standard tier), setup within 2 business days (rule 9). The agent returned that result, created the draft and wrote the log row. Screenshots are in [evaluation/results.md](../evaluation/results.md#first-run).
