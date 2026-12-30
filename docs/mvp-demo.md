# MVP Demo

*All 13 teams gave their demos on December 2, 4, and 7, 2026. These are the instructions they worked from.*

**When:** in class, Wednesday Dec 2, Friday Dec 4, and Monday Dec 7, four or five teams each day. Your team already knows its day.
**Length:** about 10 minutes per team, questions included: about 8 minutes to present, 2 for questions. A timer runs, so rehearse with one.
**Audience:** your client (invite them, in person or on Zoom), your TA, the instructor, and your classmates.

This is the first time your client sees working software, and it is the halfway point of a real delivery, not the end of one. Show what works, be honest about what does not yet, and leave your client confident about the spring.

## Before your day

- [ ] **Invite your client** now, with the date, the time, the room (SWR LH3), and a Zoom link if they join remotely.
- [ ] **Tag the release.** Demo from a tagged `v1.0.0` with release notes written for your client, the same way as `v0.2.0` at [Checkpoint 3](project.md#checkpoint-3-checklist). Not from someone's laptop branch.
- [ ] **Make sure your client can test it** after the demo: a URL they can open and an account they can sign in with. The MVP is working software the client can actually test ([Project](project.md#what-you-deliver-this-fall)).
- [ ] **Rehearse with a timer,** at least once, all the way through, on the laptop you will present from.
- [ ] **Record a backup** of the demo the day before. Live demos fail in front of an audience for reasons no test catches.
- [ ] **Decide who does what:** who presents each part, who drives the demo, and who answers which kind of question.
- [ ] **Arrive before class** and test your laptop with the projector during the switch, not during your 10 minutes.

## The five parts

| Part | What to cover | About |
|---|---|---|
| **1. Recap** | Team members and their roles. Your client. The problem you are solving, in one or two sentences. | 1 min |
| **2. The plan** | Your release plan from the start of the project to the April 2027 delivery, and what `v1.0.0` set out to deliver. | 1 min |
| **3. The demo** | The working software, use case by use case. | 5 min |
| **4. Looking back and ahead** | One or two lessons learned this fall, and your plan for winter break. | 1 min |
| **5. Questions** | From your client first, then the audience. | 2 min |

Most of your time is part 3. Parts 1, 2, and 4 are a few slides. If your slides take five minutes, you have built a lecture, not a demo.

## Part 3: the demo

- **Use case by use case, from the user's point of view.** "A student opens this page and sees their weekly scores" beats "this calls our REST endpoint." Your client cares what a user can do, not how it is built.
- **Use real-looking data.** A page full of `test123` and `asdf` makes working software look broken.
- **Say what is not done.** If a goal for `v1.0.0` was not met, say so plainly, say why, and say whether it comes over winter break or in the spring. "It handles these three cases; we have not tested the fourth" earns more trust than "it handles everything" followed by a crash.
- **If the live demo fails,** do not debug in front of the room. Say "let me show you the recording," and switch.

## Part 5: questions

- **Your client asks first.** Write down what they ask; it is your first spring backlog.
- **If you do not know the answer,** "we'll check and follow up by Friday" is a good answer. Making something up is not.
- **Expect the question about the feature you did not build.** Have a one-sentence answer ready from your release plan.

## Slides

Keep them few and readable from the back row: large text, one idea each, screenshots only where the live demo cannot show something. Put your team number and name on the first slide.

!!! danger "The MVP is not optional"
    Working software with limited features **must** be available for your client to test at the end of the fall semester. Failing to do so results in a letter grade reduction for the entire team ([Project](project.md#what-you-deliver-this-fall)).

## Related

- [Senior Design Project](project.md): what you deliver this fall, and the Checkpoint 3 release steps.
- [Teams](teams.md): your team and client.
- [Schedule](schedule.md): the rest of the term.
