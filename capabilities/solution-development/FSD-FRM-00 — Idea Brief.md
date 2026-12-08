---
title: FSD-FRM-00 — Idea Brief
framework: FitSD
document_id: FSD-FRM-00
capability: Solution Development
tier: 4
type: form (reference template)
version: 0.4
status: draft
owner: Management System Owner
approver: Approver
governing_process: FSD-PRO
date: 2026-12-07
tags:
  - fitsd
  - solution-development
  - project-gates
  - form
  - idea-brief
  - intake
  - scqa
  - sizing
---

# FSD-FRM-00 — Idea Brief

> **The Idea Brief asks: is this worth a proper look?** One page: enough on paper to decide whether an idea earns a Gate 1 review. Fill it in and it reads in the order a reader needs: how things are, what's wrong with that, the questions that raises, and what you want instead. That's Barbara Minto's situation–complication–question–answer shape, in FitSD's own words, so the page also works read aloud as a two-minute pitch. **Don't design anything yet**; requirements and options come at the gates, and so does the real priority (Gate 1 makes the case, Gate 2 designs it). The brief only takes a first guess at its size, so it can be ranked against whatever else is waiting. Once it's worth pursuing, this carries forward into Gate 1 (FSD-FRM-01) — and if you can already answer Gate 1's questions, go straight there; the brief is optional. Related demands may share one brief (the Gate 1 Approver decides whether they share a case). *(Form 00 — the optional pre-gate intake, before the numbered gates. Terms: see `FitSD — Definitions`.)* The live copy is held in the team's work-tracking system; this is the blank template.

## Header

| Field                              | Entry                                                        |
| ---------------------------------- | ------------------------------------------------------------ |
| **Working title**                  |                                                              |
| **Raised by**                      | *Who raised it: someone on the team, another team, or a third party / customer asking the team to take the work on* |
| **Date**                           |                                                              |
| **Demand source / primary driver** | *Where it came from and why: strategy, customer, compliance, risk, operational, finance/people; value / compliance / risk reduction* |

## 1. The brief

How things are, what's wrong with that, and what it costs to leave it. Keep it at thirty thousand feet. The detail comes at the gates.

| Field                            | Entry                                              |
| -------------------------------- | -------------------------------------------------- |
| **Current state**                | *How things are today, in a line. Just what's true; no verdict on it yet* |
| **Problem / gap**                | *What's the problem or gap this addresses, and why it can't be left as it is* |
| **Risks**                        | *What could go wrong if it's left alone, and anything obviously risky about doing it. A line or two. Gate 1 scores it and records it properly* |

## 2. Questions raised

Start with the question the brief exists to ask, and keep it open. *"How do we stop certificates expiring unseen?"* leaves room for options; *"should we buy tool X?"* has already picked one. Answer in outcomes. A named product is a Gate 1 option (FSD-FRM-01 §5), not an answer.

Add a row per question. The review will add its own and keep asking *why*, and those answers belong on the record rather than in someone's notes. Where the tool holding the live copy can't add rows, number the pairs in one field.

| Question                                | Answer                             |
| --------------------------------------- | ---------------------------------- |
| *The question this brief exists to ask* | *The outcome that would settle it* |
|                                         |                                    |

## 3. The outcome

What "done" would look like, and where its edges are. This is a first pass. Gate 1 sharpens it and Gate 2 fixes it.

| Field                            | Entry                                              |
| -------------------------------- | -------------------------------------------------- |
| **Outcome sought**               | *What would "done" look like — the outcome, not the design* |
| **In scope**                     |                                                    |
| **Out of scope**                 |                                                    |

**Service-quality expectations.** Name the standing **Service Acceptance baseline** as the quality bar this must eventually meet, and flag any project-specific emphasis, so quality shapes selection and design from the start, not just at acceptance. By reference only; don't re-specify it here. No baseline ratified yet? Say so and carry on. Name the bar you expect in the emphasis field; you need a ratified one by Gate 2, not to raise an idea.

| Field                              | Entry                                                        |
| ---------------------------------- | ------------------------------------------------------------ |
| **Applies the standing SAC baseline?** | Yes, see *FitSD — Service Acceptance Criteria* / None ratified yet |
| **Any project-specific emphasis**  | *e.g. this one leans hard on availability / continuity / a regulatory measure* |

## 4. Preliminary sizing

A first guess at how much this matters, how soon, and how big it is, so the review can rank it against whatever else is waiting. Score each **1–5**, where 5 is the most: the most urgent, the biggest impact, the most effort. Use the guides below, or your own if your implementation profile sets them. Score it yourself and give a reason. The review confirms or corrects the scores at triage, and Gate 1 scores afresh with what it then knows.

Read the three together; don't add them up, because effort runs the other way. Urgency and impact say how much it matters and how soon; effort says whether it's a quick win or a big bet. And they rank discretionary work: a mandated case (compliance or risk) doesn't weaken because it scores low.

**Urgency and impact.** 2 and 4 sit between the points shown.

| Score | Urgency                                                               | Impact                                                                         |
| ----- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **1** | No time pressure; it can wait for a slot                              | A convenience for a few people                                                 |
| **3** | Should land within months: a known date, or a cost that grows         | Clearly better for a team, or for a service people rely on                     |
| **5** | Needed now: a hard deadline, an audit finding, harm already happening | Felt across the organisation, or removes a serious risk or compliance exposure |

**Effort** is the people-time the whole job takes: building it, plus everything it needs to run (monitoring, documentation, handing it over to support). Count people-time, not calendar time: two people for a week is two weeks.

| Score | Effort                                     |
| ----- | ------------------------------------------ |
| **1** | Under 2 weeks                              |
| **2** | 2 weeks to a month                         |
| **3** | 1 to 3 months                              |
| **4** | 3 to 6 months                              |
| **5** | Over 6 months: think about splitting it    |

A 1 usually sits under your net-new effort line. Unless it brings in a new tool, supplier or service, it may be a routine change rather than work for the gates (FSD-PRO §1).

| Field       | Score (1–5) | Why                                                        |
| ----------- | ----------- | ---------------------------------------------------------- |
| **Urgency** |             | *How soon it bites if nothing happens*                     |
| **Impact**  |             | *How much better things are when it's done, and for whom* |
| **Effort**  |             | *People-time for the whole job, from the effort table*     |

## 5. Next step

| Field            | Entry                                        |
| ---------------- | -------------------------------------------- |
| **Recommendation** | Take to Gate 1 / Hold / Drop               |
| **Note**         | *One line on why, and any score the review changed* |
