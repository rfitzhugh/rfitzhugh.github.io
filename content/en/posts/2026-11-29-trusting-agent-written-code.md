---
title: "What a couple dozen engineers told me about trusting agent-written code"
date: 2026-11-29
draft: true
slug: "trusting-agent-written-code"
categories:
  - "Engineering Leadership"
  - "Technical Craft"
---

How do you decide a change is safe to ship when an agent wrote it? I've spent the last few months asking engineers that question, and almost no one had a clean answer.

I used to lead developer productivity at a big tech company, where the part I liked most, besides making things better for my teammates, was the data. We collected it across the whole software lifecycle to find where developers got stuck, then removed those bottlenecks. I missed that kind of research after I left, so I've been doing it on my own, looking at how teams change the way they work as coding agents write more of the software.

Late summer through early autumn, I spoke to over two dozen engineers, mostly hands-on engineers and tech leads, a few running platform or DevEx teams, and two on the security and compliance side. Their companies run from startups with a handful of engineers to enterprises with thousands. Some use long-running agents. Others approve every step by hand.

## Five recurring themes

Five themes kept showing up. I'm continuing this research with an anonymous survey about how engineers decide it's safe to ship when an agent writes the change. It takes about 10 minutes: [trustingchange.ai](https://trustingchange.ai/)

### Review can't keep up

One senior backend engineer told me a story about sending a PR to another senior engineer on his team and asking for her feedback. She ran a code review skill on the PR and posted what it said.

He told her:

> "I know you… just invoke the skill. I can do the same thing. I don't need you for that... I need your input. Like, what do you think?"

He said he insisted she review it herself that time.

At an early-stage AI startup, an engineer described the other side of this. People are shipping so fast, he said, that "you can't possibly review, you know, the 30 PRs that are shipped in that day." If you're diligent, you still try to catch things in PR review. Maybe it shows up in testing, but often it shows up after it's shipped to prod. He said an agent getting something past him "happens all the time, to be honest."

The approval button still gets clicked, but I don't think most teams have talked about what that approval actually means now.

### The reasoning stays with whoever ran the agent

Another senior engineer had to review a change a teammate made to some timeout settings. The setting needed three fields, but he had set two. She looked at his change and couldn't figure out why he'd skipped one. She assumed he had a reason.

So she asked Claude. She spent 30 minutes to an hour on it. Claude didn't know why, and neither did she, so she went and asked him. He said it was just a mistake and that she could set the field.

When I asked whether she'd rather have just gone and talked to him first, she said:

> "I talked to AI before I talked to the person. I think we all do."

She added that she couldn't look at his agent sessions, and she was sure the change had been made with AI too.

The people who write the changes lose the reasoning, too. An engineer working at a mid-size software company would finish something with his agent and then show it to others for feedback.

> "When they ask questions, I actually can't explain that. And then I have to go and ask the agent."

After that happened a few times, he started trying to understand the work, or at least question the agent more, before he showed it to anyone.

When I asked people where the "why" behind a change lives, some named a private place like the session log from an agent or a plan file on a laptop, but most said nowhere. Only a few teams kept decisions somewhere a reviewer could find them.

### Agents do more than you asked

An infrastructure engineer described an example where he was adding a custom plugin to a tool his team runs. He always watches the agent and approves every change. He started on it early in the morning and went to push after lunch.

He ran git status and found that a whole bunch of other plugins had been modified. None of them had anything to do with what he was working on. So he asked the agent why those files were touched, but said he still doesn't know why it happened.

> "It happened without me realizing that it happened, so I must have approved those changes, not even realized what was being touched."

When I asked if he changed anything afterward so it wouldn't happen again, he said he probably should have, but he didn't.

A different platform lead told me about a night when two agent teams, his and a colleague's, were set to review each other's work on a schedule, with each run capped at a time limit. However, both teams kept hitting the cap. So each decided it had more work than time, left itself a note to do less on the next run, and the note was still there when it ran again.

That's when something got through. Another developer's agent had changed a linter, which threw far more lint failures than any agent could clear in one run, so it pushed the change without running the checks. When that change came up for review, his reviewing agents, now following their own "do less" note, skipped the code review and the security review, saw the tests pass, and merged it. CI broke on main.

When I asked whether he'd know if something like that shipped without actually breaking anything, he said:

> "Probably not until a customer told us about it."

### Green checks stand in for comprehension

A platform engineering director's team had kicked off a hardening of their CI pipeline two weeks earlier. They added several new checks, including an AI security review step, and had used AI to build them. The team came back and said the first step was done.

Then, during a sprint demo, someone asked to see what the agent had actually checked. They opened the details.

> "When we go into the details, the AI security was a bunch of errors, but it gave the green check mark."

Until that point, the team had felt good about the work. The engineering director thinks the developer had set that step to warn instead of block.

A compliance lead at a large tech company described what this looks like from the audit side. She said it depends on whether you can tell a person did it, an agent did it, or someone acting for that person, when I asked whether it matters if the peer review was done by a human. Then:

> "As long as it looks like a human. At the moment, that will satisfy audit."

She added that auditors usually aren't deep enough in the tools to ask someone to prove it was them and not their agent.

### Senior engineers carry the cost

A staff engineer at a small company told me about one of their core systems. It started as a migration. The idea was that an agent could look at the legacy system, figure out what it did, and port it to a more modern language. They did that. What they lost was the knowledge of why the old system did the unusual things it did.

> "Only he sort of knows, and the AI that he used."

Nobody kept the session logs that led to the code in the repo. Part of the reason they hired this staff engineer was to fix it. He says it's still a huge mess and that he sees the same gap when he reviews other people's work.

> "We have a lot of people that are shipping PRs that don't necessarily understand what's happening. And as a senior engineer, it's a big strain on me... So it's like I'm mostly just trusting AI"

A senior FE engineer at a small SaaS company had been arguing with a former coworker about whether anyone needs to read agent-written code. The coworker took him to mean that code can't be good if a person didn't write it.

> "It's not that it can't be good if we don't read it. It's that we don't know if it can be good."

He told me the way you find out it isn't good is you ship it.

The cost of not knowing falls on whoever reviews it, and that's usually the more senior person in the room.

## Where people disagreed

Some of the people I talked to scarcely recognized any of this.

A tech lead at a large retailer said understanding agent changes hadn't been much of a consideration. They still do code review. Their tickets are small, one or two points, not ten, and the codebase has strong structure, so the changes never get too wild. When an agent does go off track, she treats it as a sign that "you've got a gap in your architecture," or in the docs. She said noticing that is a good thing.

A senior front-end engineer for a small SaaS company said almost the same thing from the review side. His company is small, and "everybody's senior enough that they can normally explain it, even if it's just on the spot."

What those two had in common was the shape of the work. Small or senior teams, small tickets, and the reviewer sitting close to whoever wrote the change. The strain I kept hearing about showed up as teams grew and the reviewer moved farther from the author.

Others said none of this is new. The platform lead (the one whose agents wrote themselves that note) put it this way: "The same happens without the robots, right? It just happens faster and more frequently." The front-end engineer said, "AI is great at speedrunning to wherever you're already gonna go." I agree. If a team's processes were already thin, agents just get you there faster.

Right now, the most senior person in the room can still do it, because they learned by writing the code. But who does that job in five years, if fewer people ever learn that way?
