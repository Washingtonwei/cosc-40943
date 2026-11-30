# Ethics and Professional Responsibility

> **Purpose (one line):** treat what your software says about a person as your own statement: find where your code turns missing or wrong data into a claim about someone, keep the promises it makes about their data, and raise a concern so that it gets acted on.

## 1. Learning objectives

By the end of this module, a student can:

1. Explain why the Post Office Horizon scandal is a software engineering failure, not only a management one.
2. Find a place in a codebase where the software makes a claim about a person, and say what happens to that person when the claim is wrong.
3. Point to the line of code that keeps a privacy promise, and say what would break it.
4. Explain why merging code an agent wrote is a claim about that code, using the Software Engineering Code of Ethics.
5. Raise a concern about a product so that it gets acted on: the claim, the evidence, a tracked record, and the person who owns the decision.

## 2. Where it fits

- **Prerequisites:** [Professionalism](professionalism.md), which handles problems inside your team; this module handles problems your software causes for people outside it. [Testing](testing.md) and [Observability and Debugging](observability.md) supply the evidence a concern is built from.
- **Leads into:** your MVP demo, where your client starts trusting what your software says, and your first job, where the decision to speak up will be yours.
- **How it's taught:** on your own. There is no lecture on it this fall: read this module and its [slides](../slides/ethics.html) during week 14. **It is required for the final exam.**
- **About the examples:** the Project Pulse code is pinned to commit [`494bf01`](https://github.com/Washingtonwei/project-pulse/tree/494bf010cb1719c92fffa00888d084d75dea985b) (November 29, 2026).
- **Course outcome it delivers:** [act as a professional teammate: team contract, conflict resolution, accountability, ethics](../syllabus.md#learning-outcomes) (outcome 9).

## 3. Motivation

From 1999, every Post Office branch in the United Kingdom kept its accounts on **Horizon**, a system built by ICL Pathway, a Fujitsu company. The people who run those branches are called subpostmasters. When Horizon showed a shortfall, the branch owed the money. Many paid it from their own savings. Many were prosecuted for theft or false accounting, with Horizon's numbers as the evidence. The Post Office has identified about 700 convictions in cases it brought between 1999 and 2015 where Horizon evidence might have featured.

Horizon was wrong. A lot of the shortfalls were not real. The public inquiry's first report (July 2025) found that "many hundreds of people have been convicted, wrongly," and that at least 13 people may have taken their own lives because of the scandal. In 2024 Parliament passed a law that quashed the convictions all at once, instead of one appeal at a time.

This is a software engineering case for three reasons:

- **The defects were known.** Paul Patterson, Fujitsu's head in Europe, told the inquiry in January 2024 that "right from the very start of the deployment of this system, there were bugs and errors and defects which were well known to all parties." The inquiry found that Fujitsu staff knew before rollout that Horizon could show losses that were not real.
- **Engineers made statements about the software.** Fujitsu staff gave witness statements in court about Horizon's reliability. Patterson said he had seen evidence that those statements were edited, and called it "shameful and appalling."
- **Every person in that chain could have said one true sentence:** "the system can produce this shortfall on its own." Most did not.

The inquiry's second report, on causes and who is responsible, has not been published as of November 2026. Check the news before you rely on the details.

Horizon's bugs are not the lesson. All software has bugs. The lesson is that **your obligation covers what you say about your software, not only the software.**

## 4. Core concepts

### 4.1 Your software makes claims about people

Some numbers on a screen are about a person: a balance, a grade, a risk score, "not submitted." The person reading that number treats it as a fact, and the person it is about lives with it. So when your code turns data into such a number, the code is making a claim about that person, and you wrote the claim.

The most dangerous case is the empty one: no data, shown as if it were data. Project Pulse has one. `EvaluationService.getPeerEvaluationAverage` computes a student's weekly peer evaluation average ([at `494bf01`, line 191](https://github.com/Washingtonwei/project-pulse/blob/494bf010cb1719c92fffa00888d084d75dea985b/backend/src/main/java/team/projectpulse/evaluation/EvaluationService.java#L191)):

```java
peerEvaluationAverage.setAverageTotalScore(evaluations.stream()
        .mapToDouble(PeerEvaluation::getTotalScore).average().orElse(0.0));
```

If nobody evaluated the student that week, there is nothing to average, and `.orElse(0.0)` reports `0.0`. On the instructor's report, that looks exactly like a student every teammate rated zero. One is "we have no information." The other is "your whole team thinks you did nothing." The code cannot tell them apart, so neither can the instructor, and the number feeds a grade.

The fix is a decision, not a line of code: what *should* the report say when nobody evaluated a student? That is a business rule, and the client owns it ([Requirements](spec-driven-requirements.md)). The engineer's job is to notice the case and ask.

Two questions find these claims in any codebase:

1. Where does my software show a number or a status about a person?
2. For each one, what does it show when the data is missing, late, or wrong?

### 4.2 A privacy promise lives in one line

Project Pulse promises students that a private comment goes to the instructor only, never to the student it is about. The promise is kept by one line in `generateWeeklyPeerEvaluationSummaryForStudent` ([line 243](https://github.com/Washingtonwei/project-pulse/blob/494bf010cb1719c92fffa00888d084d75dea985b/backend/src/main/java/team/projectpulse/evaluation/EvaluationService.java#L243)):

```java
peerEvaluationAverage.setPrivateComments(null); // Do not include private comments in the summary.
```

Delete that line, or add a new endpoint that skips this method, and every student can read what their teammates wrote about them in confidence. No test fails unless someone wrote one for it. An agent "simplifying" this method has no idea the line is a promise unless something tells it.

Telemetry is the same kind of promise. In the [observability lab](observability.md#42-three-kinds-of-telemetry) you read production logs from a system that holds real students' evaluations, and the rule there was identifiers, not content: a log line names section 2, never a student's email address or comment. Logs are copied, kept, and searched by more people than the database is.

**What to do:** name each privacy promise in your specification, put a test on the line that keeps it, and write it into the context your agent reads.

### 4.3 "The agent wrote it" is a claim too

The [Software Engineering Code of Ethics and Professional Practice](https://www.acm.org/code-of-ethics/software-engineering-code) (ACM and IEEE Computer Society, version 5.2) is short. Two clauses do most of the work in an AI-native team:

- **1.01** "Accept full responsibility for their own work."
- **6.07** "Be accurate in stating the characteristics of software on which they work, avoiding not only false claims but also claims that might reasonably be supposed to be speculative, vacuous, deceptive, misleading, or doubtful."

When you approve and merge a pull request, you are saying "this does what it says." If an agent wrote it and you did not read it, that statement is a guess. It is the Horizon witness statement at much lower stakes: a claim about software made by someone who did not check. Clause 1.01 does not have an exception for generated code, and [Professionalism](professionalism.md) already says it plainly: "the agent wrote it" is not available as a defense.

The same goes for your demo. "It handles every case" in front of a client is a 6.07 claim. "It handles these three cases; we have not tested the fourth" is the accurate one, and clients trust it more.

### 4.4 Raising a concern so it gets acted on

At some point in your first job you will see a problem nobody else seems worried about. Clause 1.04 asks you to "disclose to appropriate persons or authorities any actual or potential danger to the user, the public, or the environment." Here is what that looks like for a junior engineer:

1. **State the claim and the case where it is wrong.** "The report shows 0.0 for a student with no evaluations, which reads as a rating of zero."
2. **Bring the evidence.** A failing test, a log line, a query result, a screenshot. Evidence turns an opinion into a defect.
3. **Put it somewhere tracked.** An issue, or a row in your debt register. A chat message or a hallway comment disappears.
4. **Tell the person who owns the decision,** and say who is affected and how badly.
5. **If nothing happens, escalate once,** with the same written record. Most concerns end at step 4.

If people are being harmed now, skip the waiting, the same way [Professionalism 4.9](professionalism.md#49-escalation-and-the-two-exceptions) skips the protocol for safety.

The hard part is not the steps. It is believing that a junior engineer is allowed to say "I think this is wrong." You are. Horizon is what happens when everyone assumes someone else will.

## 5. The AI-native lens

- **Delegate to AI:** sweeping a codebase for claims about people ("list every place that shows a score or status for a user, and what it shows when the data is empty"), and drafting the issue once you have the evidence.
- **Keep human:** deciding what the software should say about a person when data is missing, which is a business rule for the client; deciding that something is wrong enough to raise; and signing your name to it.
- **Context to supply:** your privacy promises and the lines that keep them, written where the agent reads them, so a refactor does not "simplify" one away.
- **How to verify:** a test for each empty case and each privacy promise; read the diff of any change that touches them.

## 6. Risks & mitigations

| Risk (classic + AI-introduced) | Human judgment that catches it | Mitigation |
|---|---|---|
| Missing data shown as a fact about a person (`.orElse(0.0)`) | "What does this show when nobody has data?" | Ask the client for the rule; write it as a business rule; test the empty case |
| An agent's refactor removes the line that keeps a privacy promise | Knowing which lines are promises | Name the promise in the specification and the agent's context; test it |
| A claim about software made without checking ("it works", "the agent tested it") | "Did I see it work?" | Say what you tested and what you did not |

## 7. Hands-on (studio + optional individual assignment)

**Studio (team, own project)**

- **Goal:** know what your software says about people before your client relies on it in the spring.
- **In a team meeting (15 minutes):** run the two questions from [4.1](#41-your-software-makes-claims-about-people) on your own project, then list the privacy promises your client expects, and check that each one has a line that keeps it.
- **Deliverable & assessment:** an issue for each problem you find. Not graded on its own.

**Individual assignment (Project Pulse)**: none. [Assignment 5](../assignments/hunt-the-bug.md), cancelled this fall, describes a bug of the same shape, worth reading with this module in mind.

## 8. Summary / key takeaways

- Your obligation covers what you say about your software, not only the code.
- When software shows a number about a person, it is making a claim about them. The empty case is the dangerous one.
- A privacy promise is usually one line. Name it, test it, and tell your agent about it.
- Merging code you did not read is a claim you did not check. "The agent wrote it" is not a defense.
- Raise a concern with the claim, the evidence, a tracked record, and the person who decides.

## 9. Key papers & further reading

- ACM and IEEE Computer Society, [*Software Engineering Code of Ethics and Professional Practice*](https://www.acm.org/code-of-ethics/software-engineering-code), version 5.2. Eight principles, readable in ten minutes.
- Sir Wyn Williams, [*Post Office Horizon IT Inquiry, Final Report, Volume 1*](https://www.postofficehorizoninquiry.org.uk/sites/default/files/2025-07/Post%20Office%20Horizon%20IT%20Inquiry%20Final%20Report%20Volume%201_0.pdf), HC 1119, July 2025. The human impact, and what Fujitsu and the Post Office knew.
- Computer Weekly, ["Post Office Horizon scandal explained: everything you need to know"](https://www.computerweekly.com/feature/Post-Office-Horizon-scandal-explained-everything-you-need-to-know). The paper that broke the story in 2009 and kept covering it.
- Paul Patterson's evidence to the inquiry, January 19, 2024, reported by the [Irish Times](https://www.irishtimes.com/world/uk/2024/01/19/uk-post-office-scandal-fujitsu-boss-condemns-shameful-editing-of-witness-statements).

## 10. Self-check

1. Horizon had bugs, and so does every system. What made Horizon an ethics failure and not only a quality failure?
2. In `getPeerEvaluationAverage`, what does `.orElse(0.0)` claim about a student nobody evaluated? Who should decide what it says instead, and why is it not the engineer?
3. Your agent proposes removing `setPrivateComments(null)` from `generateWeeklyPeerEvaluationSummaryForStudent` because "the field is unused by the frontend." What do you say, and what would have stopped the proposal?
4. A teammate approves an agent's 600-line pull request after reading the summary. Which clause of the Code of Ethics does that strain, and what single question in review fixes it?
5. In your internship, you notice a dashboard counts a customer with no orders as a customer who cancelled every order. Write the first two sentences of the issue you file.
6. In your own project, name one number or status your software shows about a person. What does it show when the data is missing?

## Related

- [Professionalism](professionalism.md): problems inside your team, and the escalation levels.
- [Observability and Debugging](observability.md): what goes in a log line, and what never does.
- [Requirements as the Contract](spec-driven-requirements.md): business rules, which is where the empty case belongs.
- [Senior Design Project](../project.md): the MVP demo.
- [Schedule](../schedule.md): when this is taught.
