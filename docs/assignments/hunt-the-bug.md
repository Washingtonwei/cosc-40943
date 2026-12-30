# 5. Hunt the bug

!!! note "Cancelled for Fall 2026: everyone receives full credit"
    This assignment is cancelled this fall so you can put your time into your MVP demo. Everyone receives the full 4% of their grade, and there is nothing to submit. The class repository it describes was not published. The page stays up for reference: the way it hunts a bug, from the evidence to the failing test, is how you will debug at work.

A bug report has come in. Your copy of Project Pulse has a bug the real one does not, and nobody has found it yet. Your job is to find it the way you would at work: reproduce it, collect the evidence, give the agent that evidence instead of the symptom, show the bug with a failing test, and fix it.

Finding the line that is wrong is the smallest part of this assignment. The grade is for the evidence trail that leads to it and the test that makes sure it never comes back.

## The bug report

> **From:** Woody Allen, Team2, course section 2023-2024
>
> I submitted my peer evaluations for last week on Sunday night, all four of them, myself included. Monday morning my instructor sent the class a reminder, and I got it, saying I have not submitted my peer evaluation. Did my evaluations save? Amanda says the same thing happened to her.

Woody's instructor adds one line: the instructor's own submission-status page also lists Woody as not having submitted.

## Before you start

Read [Observability](../modules/observability.md), especially [4.4](../modules/observability.md#44-logs-in-production) (logs, trace IDs, and changing a log level while the app runs), [4.6](../modules/observability.md#46-traces-following-one-request) (traces), and [4.8](../modules/observability.md#48-debugging-from-evidence-with-an-agent) (debugging from evidence, with an agent). This assignment is 4.8, done by you on a bug nobody has explained to you.

Assignment 2 asked you to specify this reminder, and Project Pulse built it from that use case. You already know what it is supposed to do. Its business rule is `BR-submission-owed` in your fork's `docs/requirements/business-rules.md`.

## Your assignment repository

You would have forked `tcu-cosc-40943/hunt-the-bug`, which was not published because the assignment was cancelled.

!!! warning "1. Turn Issues on in your fork"
    A new fork has its **Issues tab disabled**. Switch it on: **Settings → General → Features → Issues**.

!!! warning "2. Point your pull request at your own fork"
    GitHub sets the **base repository** to `tcu-cosc-40943/hunt-the-bug`. Change it to **your own fork**, base branch `main`.

!!! warning "3. Turn GitHub Actions on in your fork"
    Open your fork's **Actions** tab and enable workflows. Your pull request's checks are part of what you submit. The backend job takes about ten minutes, because the integration tests start a MySQL container.

Run it locally with the README in your fork, with the Docker Compose services up (MySQL, Mailpit, Prometheus, Grafana, Zipkin). The README names the test logins. In development Project Pulse's clock is fixed at Sunday, August 20, 2023, 11:30 pm, so "last week" is always week `2023-W32`.

## What you submit

In **your own fork**:

| | What it is |
|---|---|
| **One issue** | The bug report, rewritten as a well-formed issue: what happens, what should happen, and the steps that reproduce it. |
| **One pull request**, left open | The failing test, the fix, your log line, and the template filled in. Its checks must be green. |

**Submit the pull request's URL to TCU Online** by the beginning of class on Monday, December 7. **Leave it open. Do not merge it.**

## Part 1: Reproduce it

Make Woody's report happen on your laptop before you read any code. Log in as Woody and submit his evaluations for last week. Log in as his instructor and send the peer evaluation reminder for his course section. Then open Mailpit (`localhost:8025`) and write down who got a reminder and who did not.

Check the instructor's submission-status page too. Then ask the next question yourself: is Woody the only student it gets wrong, and in which direction? A bug report describes the one case someone noticed.

Do not change any code in this part.

## Part 2: Collect the evidence

Follow the reminder request through the system.

1. **The request.** Find the `POST` that sent the reminders and its trace ID. To see its trace in Zipkin (`localhost:9411`), raise tracing's sampling to `1.0` first ([4.6](../modules/observability.md#46-traces-following-one-request)); at 10%, most requests are not kept.
2. **Its log lines.** Collect every line that request wrote, by its trace ID. If there are almost none, that is a finding, not a dead end: write down what a line here would have needed to say.
3. **Its queries.** Turn on SQL logging while the app runs, through `/actuator/loggers` ([4.4](../modules/observability.md#44-logs-in-production)): `org.hibernate.SQL` at `DEBUG`, and `org.hibernate.orm.jdbc.bind` at `TRACE` to see each query's parameters. Send the reminder again and read the queries that ran under that trace ID. Turn both loggers back off when you are done.
4. **The data.** Check what Woody's submission actually saved, in MySQL or through the API. Evidence that his evaluations exist is not the same as evidence that the reminder read them correctly.

Keep the exact lines, IDs, and queries. They go in the pull request.

## Part 3: Give the agent the evidence

Ask your agent about the bug **twice**, and keep both answers:

1. **With the symptom alone**, in a fresh session: paste the bug report and nothing else.
2. **With your evidence**, in another fresh session: the reproduction, the trace ID, the log lines, the queries, and what Mailpit showed.

Compare them. For each hypothesis the agent offered, write down whether the evidence supports it, and which line, query, or result says so. A fluent wrong explanation that you rejected, and why, is worth more in this assignment than a right one you accepted on faith.

## Part 4: Red, then green

1. **The test, first commit.** Write a test that fails on the bug. Run it, watch it fail, and commit it alone, so the history shows it red.
2. **The fix, second commit.** Fix the cause, not the symptom. The test goes green, and every other test stays green.
3. **The log line, third commit.** Add the one log line that would have made Part 2 short: at `DEBUG`, in the place you wished you had a line, with IDs and counts but never names or email addresses (`CO-ferpa`; [Implementation 4.9](../modules/implementation.md#49-log-what-the-person-at-2-am-will-need)).
4. **Confirm.** Repeat Part 1. Mailpit shows the right students this time.

**Make the test an invariant, not one more example.** "Woody is not reminded" checks one case. A rule says what must hold for every student: a student owes a peer evaluation exactly when *their own* evaluations miss an active teammate, whatever their teammates have submitted. A test that checks the rule over data where who-evaluated-whom is lopsided in both directions catches this bug and its relatives ([Testing](../modules/testing.md)).

**Then answer the question every bug fix owes the team: why did the existing tests pass?** Project Pulse has unit and integration tests for this feature, and they were green with the bug in. Name what they could not see.

## Part 5: The pull request

Use the template that opens with your pull request. Its sections:

- **Reproduction:** the steps, and who was and was not reminded, before the fix.
- **Evidence:** the trace ID, the log lines, the queries, and the data check from Part 2.
- **The agent:** both prompts, the hypotheses from each, and your verdict on each with the evidence behind it.
- **Root cause:** the file and line, what it does wrong, and every behavior it affects.
- **Why the tests missed it:** what the existing tests could not see.
- **The test:** the invariant it checks, the red commit, the green commit.
- **The log line:** what it says and why there.
- **Not verified:** what you did not check. An honest answer here is never penalized.

## How it is graded

| | Points |
|---|---|
| **The evidence.** Is there a real trace from your own run (trace ID, log lines, queries, the data check), and does each step of your explanation point at a piece of it? | 25 |
| **The test.** Red before the fix and green after, in that order in the history; does it state the rule rather than one case, and would it catch the bug in both directions? | 25 |
| **Root cause and the missing test.** Is the cause the right one, are all its effects named, and is the account of why the existing tests passed right? | 20 |
| **The agent.** Both answers kept, and each hypothesis judged against evidence rather than accepted or dismissed on tone. | 10 |
| **The fix and the log line.** The smallest change that fixes the cause, every test green, and a log line an operator could use that leaks nothing. | 10 |
| **Mechanics.** The issue, the pull request in your fork, readable commits and writing. | 10 |

!!! important "Not the bar: finding the line"
    There are faster ways to find a changed line than reading logs, and an agent can guess this one from the symptom often enough. Either way, that earns little here. The grade is for the trace from your own run, the hypothesis you rejected with evidence, and the test that would have stopped this bug before it reached Woody. Expect to be asked in class how your evidence led you to the cause.

Your fork is public, and so is everyone else's. Read their work if you want, after you have filed your own. What you cannot do is submit evidence you did not collect. That is the [explanation test](../ai.md), and it is asked in class.

Late work takes a 15% penalty per day and is not accepted more than two days late. See the [syllabus](../syllabus.md#late-work).

## Related

- [Observability](../modules/observability.md): trace IDs, `/actuator/loggers`, Zipkin, and debugging from evidence.
- [Testing](../modules/testing.md): writing the test that fails first.
- [Implementation 4.9](../modules/implementation.md#49-log-what-the-person-at-2-am-will-need): what a log line may and may not say.
- [All five Project Pulse assignments](../assignments.md)
- [Working with AI](../ai.md), which governs what individual work means when you have an agent.
