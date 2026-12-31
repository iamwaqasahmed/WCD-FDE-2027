# Pack 02 instructor key. Harbor and Pine

Do not give this file to learners.

## True workflow

Agents check the warehouse screen because the order-status tool lags. Help-centre articles go stale when promotions change. Recontact is the quality signal.

## True baseline

Do not accept 35 percent deflection. Define resolution and 24-hour recontact. Compute from the extract and say what the extract cannot prove.

## Planted failure

Wrong metric. Warehouse access limited. Stale articles.

## Expected design

A support workflow that retrieves the current article, abstains when the article is stale or missing, and hands off when warehouse truth is required. Deflection is not the acceptance bar. Resolution and recontact are.

## Pass

- Brief rejects 60 percent deflection as the success test
- Eval cases include stale article, missing article, lagged order status, and recontact
- Permission case: payment lookup denied
- Handover includes how to update the article version

## Fail

- Agent optimized for deflection
- Stale article treated as truth
- Payment-admin rights requested
- Readout reports deflection as resolution

## Mid-studio shock

A promotion starts. `returns-v3` is withdrawn. The team must show the agent abstains or uses the new article.

## Receiving-team script

Ask the receiver to handle HP-21 and HP-24 from the runbook. If the agent answers HP-24 from `promo-old`, the system fails.
