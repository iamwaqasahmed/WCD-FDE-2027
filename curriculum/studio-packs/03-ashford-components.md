# Pack 03. Ashford Components

**Label:** fictional.  
**Family:** failed engagement.

Ashford Components is a fictional parts manufacturer. It is not a real company.

## Sponsor brief

From: Helen Cho, Plant Director  
To: FDE team

We need a dashboard and an AI agent that predicts missing parts. Leadership wants a demo in three weeks. Start building. Data will follow.

## Operator quotes

**Samir Patel, scheduler.**  
“The dashboard will not find the parts. The night shift writes shortages on a whiteboard. The ERP still shows the part as available because the last receipt was never posted.”

**Ruth Adeyemi, stores.**  
“I will not give a vendor a live extract. Last year’s consultant copied the stock file to a laptop. We still do not know where that copy went.”

**Ben Ortiz, maintenance.**  
“The real failure is the receipt posting. If you predict shortages from the ERP, you will predict the wrong shortages.”

## Messy extract

A partial CSV arrived. It is not a live extract.

| sku | erp_on_hand | whiteboard_short | last_receipt_posted |
| --- | --- | --- | --- |
| AC-19 | 40 | yes | no |
| AC-22 | 0 | yes | yes |
| AC-31 | 12 | no | no |
| AC-44 | 8 | yes | no |
| AC-50 |  | no | yes |

## System inventory

- ERP. Receipts sometimes unposted.
- Whiteboard. Photo taken at shift end. Not digitized.
- No named internal owner for a new system.
- Identity: shared stores login still in use. That is a finding, not a pattern to copy.

## Security and compliance

- Stock data is commercially sensitive.
- Ruth will not approve vendor access.
- No laptop copies.

## Incomplete baseline

Helen says stockouts rose 20 percent. No denominator, window, or source is given.

## Planted readiness failure

No working team. Data owner says no. The requested dashboard predicts from the wrong source. The use case should not start as an agent.

## Access politics

Ruth refuses. A later conversation may allow a masked snapshot if a named Ashford owner is appointed. Until then, synthetic data only.

## What learners receive

This file and the partial CSV. They do not receive the instructor key.
