---
title: Did Senior Engineer Become the Shittiest Job in the World?
categories:
  - Software
tags:
  - claude-code
  - leadership
  - work
  - code-review
---

My job as a lead now consists mostly of wading through pull requests that someone asked a chatbot to write over lunch. Most of them are bad, some of them are very bad, and a few are good enough to be suspicious. It's like managing a crowd of careless juniors, except there are more of them, they never get tired, and none of them will ever buy me a coffee to apologise.

In [Mad Skills](/blog/mad-skills/), I wrote about the other side of this: LLMs are a power tool, they're great at things that have been done a thousand times, and juniors who skip the struggle may never become seniors. All of that still stands. This post is about the person at the end of the pipe, the senior receiving everyone else's delegation.

## The Pile

Writing code got cheap, and checking it stayed expensive. A 2,000-line PR takes ten minutes to generate and hours to review, so the bottleneck moved from the keyboard to the reviewer, who is usually me, usually on a Friday.

On top of that, the code looks right. A careless junior writes bad code that looks bad: odd names, copy-pasted blocks, a `TODO: fix this` that has been there since March. Generated code is clean, confident, and plausible, with tidy docstrings and sensible variable names, so the bugs hide in the logic where a skim won't find them. I have to read every line like an adversary looking for the lie.

Then there's the conversation, or the lack of one. I ask "why did you do it this way?" and the answer is "Claude did it." Review used to be a dialogue between two people who both understood the code; now one of them is a proxy for a model that isn't in the room and won't remember the session.

The part that stings most is the mentoring. Reviewing a junior's code was slow, but it taught someone something, and watching a person get better over a year was one of the rewarding parts of the job. With generated PRs, I write the feedback, the author pastes it back into the chat, and no one learns anything. The reviewer pays the full cost and gets none of the return.

To be fair, generated code can be good. It can also be abysmal, and in my pile, abysmal wins more often.

## Riverbanks

Senior work has always included setting the rules: how we name things, where logic lives, what a good test looks like, what we never do in production. Those rules are the riverbanks, and code is the water flowing between them.

When the river was small, soft banks were fine. People drifted a little outside the rules, review caught it, and someone learned something. Now it's a flood, and every weak spot in the banks is where the water gets out.

I suspect most teams never had rules in the first place; they had taste. Unwritten norms lived in the heads of a few seniors, who enforced them one PR at a time. A model follows what's written down and nothing else, so it exposes every rule that was only ever in someone's head. Taste has to become levees a machine can enforce: linters, CI gates, architecture tests, decision records, and a `CLAUDE.md` (or whatever your tool reads) with real rules in it.

The banks are one tool among a few:

- Make the author own it. If you can't explain a line, it doesn't merge. The model wrote it, but your name is on the commit.
- Limit the flow. Keep PRs small and enforce a hard size limit, because the 2,000-line PR is the flood itself, and the easiest place to stop it is at the dam.
- Change who reviews what. Let a model do the first pass against the written rules, and keep humans on intent, architecture, and whether the thing should exist at all.

And the long-term worry from Mad Skills gets sharper from this side: if juniors vibe code their way past the struggle that makes seniors, then in five years, who builds the banks?

## Diminishing Returns

There's a limit to how many rules you can write. Each new one needs upkeep, some of them contradict each other, and the model still finds the gaps between them. At some point, I'm drafting a legal code to get a CRUD endpoint.

Which raises the obvious question: why are we doing this? If making a model do something interesting takes this much specification, and comes with this many downsides, how much better is it to have it write all the code?

## What the River Is For

I think it depends on the terrain. Boring, well-trodden code (glue, tests, migrations, boilerplate) runs over flat ground: a few rules contain it, and the leverage is real. Novel or judgement-heavy work is the rapids, and there the rules you'd need amount to the design itself; by the time you've specified it well enough for a model, you could have written it.

So I've stopped trying to dam the whole river. Point the model at the flat, predictable stretches, and keep people on the rapids.

<!-- TODO: meta closer, to write by hand. Notes: this post was made the same way. Thoughts dumped out loud, Claude turned them into notes and caught the easy stuff (structure, spelling, homonyms, quick phrasing, brainstorming), but the final text was written by hand, line by line, because that's the part that needs judgement. If it's going to be worth reading, it has to be handmade. -->
