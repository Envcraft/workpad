---
title: "I built a Software Factory"
source: "https://medium.com/@thomas.reitzfeld/i-built-a-software-factory-cf4026f37ca0"
author:
  - "[[Thomas Reitzfeld]]"
published: 2026-10-29
created: 2026-11-20
description: "Last year I caught myself doing something absurd. I was paying for the best coding models money could buy, and I was still the bottleneck. N"
tags:
  - "clippings"
---
![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*bxuaEab7ni9UueW9QheKCw.jpeg)

Last year I caught myself doing something absurd. I was paying for the best coding models money could buy, and I was still the bottleneck. Not because the models were slow. Because I was the one carrying the context: copying the issue into the chat, pasting the error back, checking the diff, asking for the tests again, remembering which repository we were even talking about.

The model could write the code. I was doing the logistics.

So I stopped asking “which model is best?” and started asking a different question: **what would it take for me to only show up twice?**

Once, to say yes to a plan. Once, to merge.

That question became my own Software Factory.

**What it is**

A card lands in Linear. An agent triages it: reads the issue, inspects the repository, classifies it. Another writes a plan, concrete, with files and checks, and stops. A human reads that plan and approves it. Only then does a third agent get a sandbox with the code and permission to build. It opens a pull request. A reviewer agent reads the diff, runs the checks, and returns a verdict. A human merges.

Two gates. Everything between them is the machine’s problem.

The part I’m proudest of isn’t the agents. It’s the gates. The plan approval is bound to a specific commit, a specific approver and a specific list of protected paths. If the agent tries to push a change to a file that needs a second pair of eyes, the push is refused before it leaves the sandbox. If the approval can’t be verified, the system doesn’t guess. It fails closed.

I didn’t build this because I distrust the models. I built it because I *\*trust them just enough\** to want the trust to be structural instead of emotional.

**Why that matters**

Most “AI coding” setups have a hidden assumption: the human is the glue. Smart autocomplete, a chat window, an agent in the terminal. They all work, and they all depend on you being present, attentive, and consistent at 4pm on a Friday.

You aren’t. Neither am I.

A factory moves the discipline out of your head and into the system. The plan is written down before the code. The code is checked against the plan. The review is done by something that didn’t write the code. The permissions are narrow by default. Secrets exist only inside the one session that needs them. None of this is clever. It’s what good engineering teams already do, made impossible to skip.

And once it was strict enough to trust, I did the thing that actually changed my week: I pointed it at *\*other\** repositories. Each project carries a small file, \`factory.yml\`, that tells the factory how that codebase works: what’s protected, who may approve, how to verify, which toolchain to use. The factory stopped being “my tool for my repo” and became infrastructure.

## Get Thomas Reitzfeld’s stories in your inbox

Join Medium for free to get updates from this writer.

**What it’s doing**

I’ve been running it on real work for a few weeks. Some numbers, from my own board:

- **~70% of small and medium cards** (bugs, refactors, endpoints, test gaps) reach a mergeable pull request without me touching the code.
- **Median time from card to PR: 38 minutes**, against roughly a day of calendar time when I did it myself between meetings.
- **About 1 in 5 plans comes back to me with a question** or a correction at the approval gate. That’s the gate working. Those are the cards where I’d have wasted an afternoon going in the wrong direction.
- **Cost per merged card: a few dollars** in model usage. The usage page shows it per project, so there are no surprises at the end of the month.
- **Zero unreviewed merges.** Not because I’m disciplined. Because the system won’t let me be lazy.

The number I care about most isn’t on that list. It’s that I now open Linear in the morning and there are pull requests waiting. I used to open it and find a to-do list.

**What I got wrong**

It’s not magic. Early versions were too trusting: an agent could rewrite its own guardrails if you let it, so now protected paths can only change with a human gate owner involved. Plans were vague until I forced them to name files and checks. Reviews were rubber stamps until I made the reviewer run the verification commands instead of reading the diff and nodding.

Each of those was a failure of *\*process\**, not of the model. That’s the lesson. The leverage isn’t in the prompt. It’s in the structure around it.

**Where this goes**

Here is the part that makes me optimistic, and a little impatient.

Everything I described is built around the ‘*limits’* of today’s models: plans because they lose the thread, gates because they’re sometimes confidently wrong, narrow sandboxes because they occasionally do something creative with a credential. Every one of those limits is shrinking.

When the models get better, the factory doesn’t get replaced. It gets more productive. Plans get sharper. First-pass pull requests need fewer corrections. The share of cards that go from idea to merge without a question goes up. The gates stay, because accountability doesn’t improve with intelligence, but they get cheaper to pass, because what arrives at them is better.

A weak model in a good factory is already useful. A strong model in a good factory is a different category of tool. And a strong model with no factory is still just a very fast intern with no one checking its work.

I’m not building for the models of today. I’m building the place where the next ones will work.

Two yeses a card. Everything else is the factory’s job.