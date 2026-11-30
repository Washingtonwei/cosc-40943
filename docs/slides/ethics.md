---
title: Ethics and Professional Responsibility
module: ethics
week: 14
day: Self-study
---

# Ethics and Professional Responsibility

Week 14 · What your software says about people · Self-study, required for the final

::: note
**Self-study:** there is no lecture on this deck this fall. Read it with the notes open (press N), then read the module. It is on the final exam.
:::

## A system that kept the books

::: steps
- 1999: every Post Office branch in the UK keeps its accounts on Horizon
- Horizon shows a shortfall, and the branch owes the money
- Many subpostmasters pay it from their savings
- Many are prosecuted, with Horizon's numbers as the evidence
:::

::: note
**Say:** Subpostmasters run the local post office branches, often a shop owner with a post office counter in the back. Horizon was built by ICL Pathway, a Fujitsu company. The Post Office has identified about 700 convictions between 1999 and 2015 in cases where Horizon evidence might have featured.
:::

## Horizon was wrong

::: steps
- "Many hundreds of people have been convicted, wrongly"
- At least 13 people may have taken their own lives
- 2024: Parliament quashes the convictions by law
:::

Post Office Horizon IT Inquiry, Final Report Volume 1, July 2025

::: note
**Say:** Read the first line slowly. That sentence is from the judge who chaired the public inquiry. Parliament had to pass a law to clear the convictions all at once, instead of one appeal at a time. Pause here. Let it land.

The inquiry's second report, on causes and responsibility, had not been published as of Nov 11, 2026.
:::

## They knew

> "Right from the very start of the deployment of this system, there were bugs and errors and defects which were well known to all parties."

Paul Patterson, Fujitsu Europe, to the inquiry, January 2024

::: note
**Say:** The inquiry also found that Fujitsu staff knew before rollout that Horizon could show losses that were not real. And Fujitsu staff gave witness statements in court about how reliable Horizon was. Patterson said he had seen evidence those statements were edited, and called it "shameful and appalling."
:::

## One true sentence

::: key
"The system can produce this shortfall on its own."
:::

::: ask
Who in that chain could have said it?
:::

::: note
**Say:** Take a couple of answers. The engineers who fixed the bugs. The ones who wrote the witness statements. The managers who read the defect reports. Almost everyone. Then the point of the case: all software has bugs, so the bugs are not the lesson. The lesson is that your obligation covers what you say about your software, not only the software.
:::

## Your software makes claims about people

::: steps
- A balance
- A grade
- A risk score
- "Not submitted"
:::

::: key
Someone reads it as a fact. Someone else lives with it.
:::

## Project Pulse makes one too

```java
peerEvaluationAverage.setAverageTotalScore(evaluations.stream()
        .mapToDouble(PeerEvaluation::getTotalScore).average().orElse(0.0));
```

EvaluationService.getPeerEvaluationAverage, at 494bf01, line 191

::: ask
What does a student get if nobody evaluated them this week?
:::

::: note
**Say:** This is real code, on main at commit 494bf01 (Nov 29, 2026). It computes your weekly peer evaluation average, the one I look at. Let them answer: 0.0.
:::

## Two very different stories, one number

::: cols
**Nobody evaluated you**

"We have no information."
|||
**Everyone rated you zero**

"Your whole team thinks you did nothing."
:::

::: warn
The report shows 0.0 for both, and the number feeds a grade.
:::

::: note
**Say:** This is Horizon's shape at classroom scale: no data, shown as if it were data. The fix is not a line of code. What should the report say when nobody evaluated a student? That is a business rule, and the client decides it. Your job is to notice the case and ask.
:::

## Two questions for any codebase

::: steps
- Where does my software show a number or a status about a person?
- What does it show when the data is missing, late, or wrong?
:::

::: joke
There are two hard problems in computer science: cache invalidation, naming things, and what to show when the list is empty.
:::

## A privacy promise is one line

```java
peerEvaluationAverage.setPrivateComments(null); // Do not include private comments in the summary.
```

EvaluationService.generateWeeklyPeerEvaluationSummaryForStudent, line 243

::: note
**Say:** Project Pulse promises you that a private comment goes to me, never to the student it is about. This one line keeps that promise. Delete it, and every student reads what teammates wrote about them in confidence. No test fails.
:::

## The agent does not know it is a promise

::: ai
"This field is unused by the frontend. I removed it to simplify the method."
:::

::: key
Name the promise in the spec. Test it. Put it in the agent's context.
:::

::: note
**Say:** Logs are the same kind of promise. In the observability lab, the rule was identifiers, not content: a log line says section 2, never a student's email address or comment. Logs get copied and searched by more people than the database.
:::

## Two clauses do most of the work

**1.01** "Accept full responsibility for their own work."

**6.07** "Be accurate in stating the characteristics of software on which they work..."

Software Engineering Code of Ethics, ACM and IEEE Computer Society, version 5.2

::: note
**Say:** The rest of 6.07 is worth reading out: "avoiding not only false claims but also claims that might reasonably be supposed to be speculative, vacuous, deceptive, misleading, or doubtful." The whole code is short. Read it on the bus.
:::

## Merging is a claim

::: cols
**What you say**

"This does what it says."
|||
**What it is, if you did not read it**

A guess.
:::

::: warn
"The agent wrote it" is not a defense. Clause 1.01 has no exception for generated code.
:::

::: note
**Say:** This is the Horizon witness statement at much lower stakes: a claim about software by someone who did not check. And the same goes for your MVP demo. "It handles every case" in front of your client is a 6.07 claim. "It handles these three; we have not tested the fourth" is the accurate one, and clients trust it more.
:::

## Raising a concern

::: steps
- The claim, and the case where it is wrong
- The evidence: a failing test, a log line, a screenshot
- A tracked record: an issue, not a chat message
- The person who owns the decision
- No answer? Escalate once, with the same record
:::

::: note
**Say:** This is clause 1.04, for a junior engineer. Evidence turns an opinion into a defect. If people are being harmed right now, skip the waiting, the same way the professionalism protocol skips straight to me for safety.
:::

## You are allowed to say it

::: key
"I think this is wrong, and here is the evidence."
:::

::: joke
The only thing worse than being the junior engineer who raised a false alarm is being the senior engineer who ignored a real one.
:::

::: note
**Say:** The hard part is not the steps. It is believing you are allowed. You are. Horizon is what happens when everyone assumes someone else will say it. Run the two questions on your own project in a team meeting. Fifteen minutes.
:::
