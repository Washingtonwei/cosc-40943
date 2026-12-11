# Final Study Guide

**When:** Monday, December 14, 2026, 8:00 AM, SWR LH3. The exam takes about 70 minutes; leave when you finish.
**Weight:** 15% of your grade
**Format:** a TCU Online quiz, taken on your laptop in Respondus LockDown Browser, like the midterm
**Allowed:** your laptop, running the exam in LockDown Browser. No notes, no other devices, no agent.

**Before Monday:** make sure LockDown Browser still launches on your laptop, and bring it charged. If you have no working laptop, tell the instructor before the exam; a few paper copies will be on hand.

## What the exam looks like

The same shape as the midterm. Short typed answers. Most questions hand you something (a few lines of Project Pulse code, a test, a log line, a pipeline step, a situation on a team) and ask you to judge it: what is wrong, what you would do, and why. A good answer names the specific defect and the specific fix. A paragraph of correct vocabulary that never commits to a judgment earns little.

Expect **seven questions**. Plan on about eight minutes a question, which leaves time to reread.

- About one question draws on weeks 1 to 7.
- About five draw on weeks 8 to 13.
- One is on ethics.
- One of the seven is about your own team's project, answered from what your team has merged: your traceability matrix, your pipeline, your tests, a debt item you wrote down.

The exam is comprehensive, but the back half of the course carries most of it. There is no recall section. You will not be asked to reproduce a definition for its own sake, but you will need the definitions to answer.

## How to study

Every module ends with a **Self-check**. Those questions are the practice set, and they are the shape of the exam.

1. Answer each Self-check question **in writing, without the module open and without an agent**. A sentence or three is enough.
2. Then reread the section the question comes from and mark what you missed.
3. Where a question asks about "your project", answer it about your team's real repository. You built it; use it.

Asking an agent to answer the Self-checks for you is the one way to study that does not work, because the exam is the one room where you will not have it. Use the agent afterward instead: have it argue against your answer.

Your graded midterm is study material too. Read the feedback on the questions you lost points on.

## What to study

**Weeks 1 to 7.** Use the table in the [Midterm Study Guide](midterm.md#what-to-study-week-by-week). Expect about one question, and expect the vocabulary (use cases, business rules, the design-of-record) in every other question.

**Weeks 8 to 14:**

| Week | Topic | Read closely | Practice |
|---|---|---|---|
| 8 | AI-assisted implementation | [Reading](modules/implementation.md): 4.1 to 4.9 (an estimate is a range, recording and calibrating, sizing the step to the review, what the agent may read and run, code you did not write, logging for the person at 2 AM) | [Self-check](modules/implementation.md#10-self-check) |
| 8 | Code review | [Reading](modules/code-review.md): 4.1 to 4.6 (what review finds, the two questions, trunk and leaf, the checklist, writing the review, the author's half) | [Self-check](modules/code-review.md#10-self-check) |
| 9 | Traceability | [Reading](modules/traceability.md): all of section 4 (forward and backward, a requirement with no test, the three kinds of drift, impact analysis, the release plan) | [Self-check](modules/traceability.md#10-self-check) |
| 10 | Testing | [Reading](modules/testing.md): 4.2 to 4.7 (inputs plus an oracle, partitions and boundaries, given/when/then, when not to mock, reading a test the agent wrote, the pyramid) | [Self-check](modules/testing.md#10-self-check) |
| 11 | Static analysis | [Reading](modules/static-analysis.md): 4.1 and 4.4 to 4.7 (what an analyzer can and cannot tell you, triage, making it a gate, baseline then ratchet) | [Self-check](modules/static-analysis.md#10-self-check) |
| 11 | CI/CD | [Reading](modules/ci-cd.md): 4.1, 4.4 to 4.7, and 4.9 (continuous integration, from a check to a gate, delivery and deployment, staging and rolling back, secrets in the pipeline, versions and release notes) | [Self-check](modules/ci-cd.md#10-self-check) |
| 12 | Observability and debugging | [Reading](modules/observability.md): 4.1, 4.2, 4.4 to 4.6, and 4.8 (monitoring and observability, logs, metrics, traces, debugging from evidence) | [Self-check](modules/observability.md#10-self-check) |
| 13 | Maintainability and technical debt | [Reading](modules/maintainability.md): all of section 4 (the cost of the next change, principal and interest, Fowler's quadrant, making debt visible, paying it down with an agent) | [Self-check](modules/maintainability.md#10-self-check) |
| 14 | Ethics and professional responsibility | [Reading](modules/ethics.md): all of section 4. Expect one question. | [Self-check](modules/ethics.md#10-self-check) |

The slides for each week are on the [Schedule](schedule.md). They are the fast review; the readings are what the questions are written from.

## Not on the final

- **Reliability.** It was reading during the observability week and is not examined.
- **The open-source module.**
- **The deeper sections:** implementation 4.10 and 4.11 (several agents, packaging a skill) and static analysis 4.9 and 4.10 (null types, dataflow, dependency and container scanning).
- **Tool syntax.** You will not be asked to write a SpotBugs configuration, a GitHub Actions file, or an Actuator setting from memory.

## Sample questions

These show the shape, not the content, of the real exam. No answers are posted: compare yours with a classmate, in Slack, or in office hours.

1. Project Pulse's `EvaluationService.getWeeksBetween` returns 2027-W03 to 2027-W05 when asked for 2027-W02 to 2027-W04, so every week of 2027 comes back one late. Its tests passed, because they only used weeks in 2026. Which inputs would you add to the test, and why those? Write one of the tests in given/when/then form.
2. On Project Pulse's production site, a student's peer evaluation failed with a `500` on `POST /api/v1/evaluations`: the private comment was longer than the database column's 255 characters, and the student's comment was lost. Which telemetry would show you this happened? What should the system have done instead, and which boundary values would your test use?
3. The night before your team's demo, the pipeline's static-analysis gate fails on one finding in code a teammate merged. The teammate proposes turning the gate off "just for tonight." What do you do, and what do you write down?

## Related

- [Midterm Study Guide](midterm.md): weeks 1 to 7.
- [Assignments](assignments.md): both exams and their scope.
- [Syllabus](syllabus.md#exams): how exams fit the grade, and the academic integrity rule for exams.
- [Modules](modules.md): every reading in one place.
