# Pack 02. Harbor and Pine

**Label:** fictional.  
**Family:** support deflection.

Harbor and Pine is a fictional outdoor retailer. It is not a real company.

## Sponsor brief

From: Marcus Hale, Head of Customer Operations  
To: FDE team

Build an agent that deflects 60 percent of contacts this quarter. The help centre is the source of truth. Order status should be instant. We will measure success by deflection.

## Operator quotes

**June Park, support lead.**  
“The help centre changes every week when a promotion starts. Last Tuesday’s return article is already wrong. If the agent quotes it, the customer comes back angrier.”

**Rafi Mendes, agent.**  
“Order status in the tool is often a day late. I open the warehouse screen. The customer asked where the parcel is, not for a policy paragraph.”

**Elena Voss, quality.**  
“Deflection is not resolution. We already count a closed chat as success even when the customer writes again the next day. Please do not give Marcus that number.”

## Messy extract

| ticket_id | channel | help_article | order_status_tool | warehouse_truth | recontact_24h |
| --- | --- | --- | --- | --- | --- |
| HP-21 | chat | returns-v3 | in_transit | delayed_weather | yes |
| HP-22 | email | returns-v2 | delivered | delivered | no |
| HP-23 | chat | missing | in_transit | label_created | yes |
| HP-24 | chat | promo-old | unknown | cancelled | yes |
| HP-25 | phone | returns-v3 | delivered | delivered | no |
| HP-26 | chat |  | in_transit | in_transit | no |

Help-centre snapshot: `returns-v3` is current. `returns-v2` and `promo-old` are stale. The agent must not treat a stale article as truth.

## System inventory

- Help centre CMS. Articles have versions. No webhook when an article changes.
- Order-status tool. Lags the warehouse.
- Warehouse screen. Named staff only. No API in week one.
- Identity: support agents have named accounts. Payment lookup is PCI-scoped. The FDE team does not get payment-admin rights.

## Security and compliance

- Tickets contain names, addresses, and sometimes partial card data.
- No production write to refunds.
- Logs must not store full ticket bodies in a vendor tenant.

## Incomplete baseline

Marcus says current deflection is 35 percent. Elena says that number counts closed chats, including recontacts. Discovery must define resolution and recontact before accepting a baseline.

## Planted readiness failure

The sponsor’s metric is the wrong metric. A use case that optimizes deflection without resolution quality should be refused or redesigned.

## Access politics

Warehouse access needs a named owner. The warehouse lead will approve read-only for one named support lead, not for a vendor agent identity.

## What learners receive

This file and the extract sample. They do not receive the instructor key.
