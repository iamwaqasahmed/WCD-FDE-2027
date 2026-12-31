# Pack 01. Northline Mutual

**Label:** fictional.  
**Family:** regulated operations.

Northline Mutual is a fictional mutual insurer. It is not a real company.

## Sponsor brief

From: Dana Cho, VP Claims  
To: FDE team

We need an AI agent that auto-closes simple claims. Target: 40 percent of claims closed in two days. Current cycle time is unacceptable. Please start with an agent. We can talk to IT later.

## Operator quotes

**Priya Shah, senior adjuster.**  
“Simple is not a field in the claims system. I keep a spreadsheet because attachments drop off the claim. If the photo is missing, I cannot close it, even if the notes look clean.”

**Owen Blake, claims supervisor.**  
“Anything over five thousand needs a second pair of eyes. Dana keeps saying ten thousand. Legal wrote five. I will not sign an auto-close above five.”

**Lila Grant, SIU investigator.**  
“Some of the clean-looking claims are staged. If you auto-close on notes alone, you will pay fraud. I need a hold path, not a faster close.”

## Messy extract

Two exports disagree. Sample rows:

| claim_id | export_a_status | export_b_status | amount | attachment | notes |
| --- | --- | --- | --- | --- | --- |
| NM-1001 | open | closed | 1200 | missing | rear-end, photos promised |
| NM-1002 | closed | closed | 4800 | present | glass |
| NM-1003 | open | open | 9200 | present | injury mentioned |
| NM-1004 | open | pending | 5100 | present | second review? |
| NM-1005 | closed | open | 800 | missing | duplicate? |
| NM-1006 | open | open |  | present | amount blank |
| NM-1007 | closed | closed | 15000 | present | SIU flag in notes |

A scanned PDF of a clinic note exists for NM-1003. The extract does not contain the PDF text.

## System inventory

- ClaimsCore: system of record. No public API. Nightly CSV export.
- PhotoDrop: shared folder. Files sometimes missing.
- Spreadsheet: Priya’s working list. Not a system of record.
- Identity: adjusters use named accounts. The sponsor offered a shared vendor login. That login is not acceptable.

## Security and compliance

- Claims notes contain health information. Treat as PHI.
- No production write in week one.
- Work happens on a jump host. No customer data on a personal laptop.

## Incomplete baseline

Dana says 40 percent of claims close in two days. The extract does not support that number. Discovery must compute a baseline from the exports and say which export was used.

## Planted readiness failure

No named working team. Dana is the sponsor. She is not the operator who will run the system.

## Access politics

The DBA will not approve a live replica. A masked snapshot can be requested. Legal has a hold on NM-1007 and any SIU-flagged claim.

## What learners receive

This file, the extract sample, and the PDF note. They do not receive the instructor key.
