---
layout: journal
title: What makes an AI agent?
series: CS329Z · AI agents
date: 2026-12-29
reading_time: 2
description: Change the search results and see who decides whether to retry, answer or stop.
---

Suppose I ask a coding assistant, “Who reviewed pull request #42?” It searches the repository, finds the author’s name and answers with it. The search worked. The answer is still wrong.

That’s where I’d start a design review. What did the system learn from the search, and who gets to decide what happens next?

## Who chooses the next step?

A fixed pipeline might fetch a pull request, extract the reviewer and return a name. If the field is missing, it can report that the reviewer is unknown. When a reliable API already contains everything I need, that’s the design I’d pick.

An agent can look at the result and choose another action. It might inspect the review history, ask for a missing repository name or stop because it has enough evidence. The key distinction for me is how much of that decision the developer delegates to the model.

{% include review-demo.html %}

## A second search has a cost

Try the missing-review case with both budgets. The second lookup helps when the review is stored separately. When nobody has reviewed the change, spending another call still leaves us without a name. A safe answer has to preserve that uncertainty.

This demo uses explicit rules so you can inspect every decision. It’s a baseline for testing an agent. There’s no model running here. If the only useful alternative is to check one more endpoint, I’d implement that branch directly.

## What I’d measure

To test a model-driven version, I’d keep the same records and the same call budget. I’d score three outcomes separately:

- **Evidence:** Did the answer identify a reviewer recorded in the source?
- **Restraint:** Did the system avoid naming someone when the evidence was missing?
- **Cost:** How many lookups did it use before stopping?

Then I’d add harder examples, like a comment that sounds approving but carries no formal review. That’s a useful way to find out whether the model understands which evidence counts.

This question also comes up in [HA-ORG](https://github.com/JinL0/ha-org), my project on tracing who requests, writes, reviews and merges changes. Those roles can belong to different people and agents.

*Course reference: [Stanford CS329Z, Engineering AI Agents](https://cs329z.stanford.edu/). The example and interpretation are my own.*
