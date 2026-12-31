# 5. Scope and the design choice

A brief that can be solved by reading the first paragraph is not FDE work. The learner scopes, then chooses the smallest system that can hit the bar.

The brief, decision record, and when FDE is the wrong tool live in [research/03](../research/03-the-work.md) and [research/01](../research/01-what-fde-is.md).

## Why this is taught

[Ramp’s rule](https://engineering.ramp.com/post/forward-deployed-engineering): always be scoping. [Glean](https://www.fdehub.org/p/define-the-problem-not-the-build): the SOW defines the problem and the metrics, not the build. [Khurana](https://productschool.com/resources/product-podcast/amandeep-khurana-anthropic-building-and-selling): align on an outcome; every engagement should return product feedback and a playbook. [Bhatnagar’s FDE-RE Layer](https://doi.org/10.1109/RE68928.2026.00035) names a Productization Decision Record. The author says the framework is not empirically validated. See also [Bhatnagar’s research page](https://kanavbuilds.github.io/research/forward-deployed-engineering/). [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-09-29-gartner-predicts-70-percent-of-enterprises-will-abandon-agentic-ai-built-by-vendor-forward-deployed-engineering-by-2028): success starts with engagement structure, from scope and incentives to governance, ownership, and exit. That release is a forecast and a buyer model.

## The brief

The brief names problem, user, baseline, slice, non-goals, decision rights, data access, success test, exit, and the working team. [Research/03](../research/03-the-work.md) lists a shorter brief: problem, user, baseline, slice, non-goals, data access, success test, owner. [Cursor](https://ai.engineer/talks/APqXGyCoGW4-forward-deployed-engineering-at-cursor) asks “Who will be the working team?” That page is an official recap. Question every requirement.

The research files do not name a RAID log. Track risks, assumptions, and blockers in the evidence ledger and the brief.

## Least-autonomous design

The sponsor will ask for an agent. Hit the bar with the smallest system that can. [OpenAI](https://openai.com/index/forward-deployed-engineering-means/) starts with the smallest end-to-end production slice. [Databricks](https://www.databricks.com/blog/ai-architecture-patterns-regulated-industries) records four patterns for placing agents beside deterministic controls. Nagamuthu, on the same page: the agent can investigate the control; it cannot become the control. [Research/03](../research/03-the-work.md) names a decision record: manual versus deterministic automation versus AI. [Boylan](https://towardsai.com/p/machine-learning/tai-228-ai-roi-beyond-labs-revenue-our-interview-with-openais-eoin-boylan) is reported speech on AI ROI beyond a lab demo.

The course ladder is: leave the work manual; deterministic code; retrieval; workflow; bounded agent. Fine-tune only when the evidence says so. Build nothing is a legitimate decision. That ladder is course synthesis from the sources above. [O’Reilly Intensive](https://www.oreilly.com/live/intensive-forward-deployed-engineering.html) and [Claude Academy Australia](https://claudeacademy.com.au/courses/forward-deployed-engineer.html) are public course specimens. The research inventory records dates, fees, and, for Claude Academy Australia, independence from Anthropic. It does not record a least-autonomous ladder on those pages. [OpenAI’s fit test](https://openai.com/business/forward-deployed-engineering/) already says an FDE is typically not needed if existing capabilities solve the problem.

## Proceed, delay, or refuse

The engagement can proceed, delay, or refuse. Readiness failure: missing owner, missing access, a use case that should not be software. Walk away. A forced demo on a bad engagement is a failed engagement. [Ramp](https://engineering.ramp.com/post/forward-deployed-engineering) includes saying no. [OpenAI](https://openai.com/business/forward-deployed-engineering/) includes the fit test. [Gayle](https://padengayle.com/what-is-a-forward-deployed-engineer): a deployment that depends on you is a deployment that failed. [Hou Chia](https://prompt-deploy.beehiiv.com/p/7-lessons-from-my-first-six-months-as-an-fde): if only you can run it, it isn’t done.

## What the learner does

Write the brief with non-goals and an acceptance bar. Write the decision record: manual, deterministic, retrieval, workflow, or agent. Proceed, delay, or refuse in writing.
