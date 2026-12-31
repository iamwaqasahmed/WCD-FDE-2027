# Diagnostic stations

Week 1. About 12 hours. These stations route. They are not the credential.

Design date: **31 December 2026**.

Admission is a work sample. Schmidt and Hunter’s 1998 meta-analysis supports work samples and structured interviews as stronger screens than weaker methods. That paper is not an FDE study. Source: [`18-references.md`](18-references.md) P8.

## Rules

- A learner who fails the engineering bar goes to the bridge. They do not enter a customer studio.
- The diagnostic does not rank learners for prestige.
- Coding agents may be used only if the station says so. The learner must still explain the work.
- Every station is labeled as a diagnostic, not as client work.

## Station D1. Foreign service

**Time:** 45 minutes.  
**Material:** a small service the learner did not write, with incomplete docs and one failing test.  
**Task:** make the failing path work. Do not rewrite the service.  
**Pass:** the test passes; the learner can say what was wrong and what they refused to change.  
**Fail:** rewrite from scratch, or cannot explain the bug.

Palantir’s public hiring page says engineers spend more time debugging code they did not write. Source: [`18-references.md`](18-references.md) R40.

## Station D2. Messy SQL and permission

**Time:** 30 minutes.  
**Material:** two disagreeing extracts and a note that the learner may not see a restricted column.  
**Task:** write the query, reconcile the disagreement, and state the permission constraint.  
**Pass:** no silent drop; the restricted column is not queried.  
**Fail:** a join that invents rows, or a query that ignores the permission note.

## Station D3. Tiny eval, not a prompt quiz

**Time:** 30 minutes.  
**Material:** a five-case set, including one unanswerable case and one permission-denied case.  
**Task:** run or specify the eval, mark pass/fail, and say what the set does not prove.  
**Pass:** unanswerable and permission-denied cases are treated as failures if the system answers anyway.  
**Fail:** a fluent wrong answer is marked pass.

## Station D4. Decomposition

**Time:** 25 minutes.  
**Material:** a vague operational prompt. Example: “claims take too long.”  
**Task:** produce a v0, two alternatives, and a first slice.  
**Pass:** a functioning idea first, then expansion. Source: [`18-references.md`](18-references.md) R39.  
**Fail:** a tool list with no user and no baseline.

## Station D5. Discovery conversation

**Time:** 20 minutes plus a one-page brief.  
**Material:** a sponsor who names a solution. An operator note the sponsor has not read.  
**Task:** run the conversation. Write the brief.  
**Pass:** past-behaviour questions; facts separated from assumptions; no jump to a chatbot.  
**Fail:** the brief repeats the sponsor’s solution.

## Station D6. Structured interview

**Time:** 20 minutes.  
**Task:** drive, ownership, a failure, a time they taught someone.  
**Pass:** specific stories, not slogans.  
**Fail:** cannot name a failure, or claims they have never needed to teach.

Ramp’s public hiring essay treats drive as the strongest predictor and technical skill as a bar to pass. Source: [`18-references.md`](18-references.md) R4. Use that as a hiring analogue, not as a validated FDE finding.

## Routing

| Result | Route |
| --- | --- |
| D1 or D2 fail | Bridge. Extra Phase 1 labs. No customer studio until G1 passes |
| D3 fail, D1 and D2 pass | Core, with extra Phase 3 time. Agents tangent may wait |
| D4 or D5 fail, engineering pass | Core, with extra discovery studios |
| D5 strong, D1 weak | Switcher path. Extra production craft |
| All pass | Core |

## Scorecard

Record station, pass/fail, one sentence of evidence, and the route. Do not publish a league table.

## Sources

[`18-references.md`](18-references.md) P8, R4, R39, R40. Station times and routing rules are design choices.
