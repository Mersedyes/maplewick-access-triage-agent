# Use-case brief

**Problem, current cost, and why an agent fits**

Maplewick Software is a fictional software company with 308 employees and a five-person Helpdesk support team receiving approximately sixty support tickets weekly. Each helpdesk analyst currently looks up the employee by ID and checks the whitelisted software catalog and access policy. The analyst then approves, denies, or escalates the request, replies via email, and logs the action in the access records.

The labor estimate for each request is approximately twelve minutes of manual effort. Therefore, the triage process requires approximately twelve hours a week, costing $25,000 yearly at $40 per hour. Ticket owners wait one business day for a response or action on the request. Depending on the request and the policy with eight decision rules, the resolution time varies.

Since this is a repetitive task that does not require heavy human engagement, an agent would be appropriate. Outliers requiring escalation include an incorrect software name, a missing company identification number, or unapproved products not in the catalog. Rule-based automation or fixed forms cannot read free-form questions, and the manual process lags. An AI agent can read the request, look up the employee, identify and follow policy rules, search the software catalog, and send a reply via email in a few minutes.

The agent would draft the email response; however, analysts would review each draft before allowing it to be sent. Additionally, any item that costs over $50, requires elevated access, is not listed in the software catalog, or cannot be identified will be escalated to a human for review.

A metric of success is 90% accuracy on unreviewed requests. Cutting triage time from twelve to three minutes per request is also success.


## Key numbers

| Metric | Today | Target |
|---|---|---|
| Requests per week | ~60 | ~60 |
| Minutes per request | 12 | 3 |
| Analyst hours per week | 12 | 3 |
| Annual labor cost (at $40/hour) | ~$25,000 | ~$6,240 |
| Accuracy on unreviewed requests | n/a | 90% |
