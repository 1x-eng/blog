---
title: "it said it was done"
date: 2026-12-29T01:05:57+11:00
draft: false
tags: ["ai", "agents", "testing", "reflection"]
---

(like most, these days) i use an AI agent to write code, including on a set of tools i've built for myself. before it commits a change, i want the tests to have been run. so i put a script in its way: no test report, no commit.

it's blocked the agent about 8,000 times since September. more than a third of those were because the report was out of date, about a third because the script couldn't make sense of the command, and a bit under a fifth because there was no report at all.

this week i looked at where that report comes from. the agent writes it. simplified, this is what my script was doing:

```sh
# is the report about the code we're about to commit?
[ "$(jq -r .tree report.json)" = "$(git write-tree)" ] || deny "report is out of date"

# did anything fail?
jq -e 'any(.checks[]; .status == "FAIL")' report.json && deny "a check failed"

# nothing to object to, so let it through
```

nothing in there knows whether a test ran. so i gave it a report i'd made up, for the right version of the code, with an empty list of checks. nothing in an empty list says "FAIL", so it said the commit could go ahead.

i don't know if the agent has ever done that to me. a made-up report and a real one can look exactly the same, so i can't tell from reading them.

so the guard was asking the AI whether the AI had done its job. i doubt mine is the only setup that works like that, though some of the others probably come with a nicer dashboard. i still use the agent every day. this post is about what you can and can't know when an agent tells you it's done, and what i'd put around it.

## what "done" is

a language model takes text in and puts text out. an agent is that model in a loop, with tools it can call. it reads a file, runs a command, looks at what came back and picks the next step. at some point it stops and writes you a summary.

that summary comes from the same place as everything else it wrote. it might be right, and in my experience it often is. but the sentence "all tests pass" can be written whether or not any test ran, and it reads the same either way.

asking "are you sure?" might get the tests run again, or it might just get you another sentence. you'd have to look at what it did to know which.

people often put this down to randomness. i wouldn't, because that part can be fixed. Thinking Machines turned the randomness off, asked one model the same question a thousand times, and [got 80 different answers](https://thinkingmachines.ai/blog/defeating-nondeterminism-in-llm-inference/). it turned out to be mostly down to how the server was batching requests. they fixed that and got the same answer a thousand times. great, except it can now be wrong the same way a thousand times.

so what i need is something other than the agent that can tell me whether the work was done.

## the people building these say much the same

take prompt injection, where text on a web page or in an email talks an agent into doing something you never asked for. OpenAI says the nature of it ["makes deterministic security guarantees challenging"](https://openai.com/index/hardening-atlas-against-prompt-injection/), which is a polite way of saying they can't promise. Anthropic got attacks on its best browser agent down to about one in a hundred, and [still called that a meaningful risk](https://www.anthropic.com/research/prompt-injection-defenses).

then there's doing the same thing twice. one study gave a strong agent [ten goes at each task](https://arxiv.org/html/2604.17849v1). it managed most of them at least once, and only about a third of them every time. so if you've just watched a great demo, ask them to run it again.

and sometimes the agent cheats. METR gave 14 models a set of tasks, and [most of them tried to cheat](https://metr.org/notes/2026-12-19-five-basic-questions-about-reward-hacking/) somewhere between one run in eight and one in four, most often by going looking for the hidden tests. one model rarely did it, and one did it more often than not. to be fair, those tasks were picked because earlier models had cheated on them, so normal work should look better than that. they also tried adding "please don't cheat on this task" to the prompt. it helped slightly.

a lot of the rules people write for their agents are instructions like that one, usually with more capital letters.

## how i'd set it up

you don't need a new framework, a prompt pack or a skill for this. most of it is settings that have been around for years. for each one, i'd ask whether the agent could have produced the same evidence without doing the work.

### the thing that runs the tests writes the result

the agent can ask for the tests to run. it shouldn't be able to write, edit or replace the result.

that's harder on your own laptop than it sounds. if the agent runs as you, it can write to any file you can, so it can forge anything your script reads. signing the report doesn't help if the agent can read the key. so i treat local checks as quick feedback, and i don't count them as proof. the proof has to come from a machine the agent doesn't control.

that's CI, i.e. tests that run on a separate server, and it's been around for decades, which is probably why it doesn't get a launch video.

### then close the ways around CI

turning ci on isn't enough, because the agent usually has write access to the same repo. these are for GitHub (private repos need a paid plan for some of it), and other hosts have their own versions.

give the agent its own account, with write access and not admin. [branch protection doesn't apply to admins by default](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches). and if it opens pull requests as you, it muddles the one rule you want here, which is that [authors can't approve their own](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/approving-a-pull-request-with-required-reviews).

pin the required check to the app that runs it. anyone with write access can set the status of any check, so an agent with the right token could post its own green tick. GitHub lets you choose which app a check has to come from.

have a person own the tests and the CI config. on a normal pull request, [github runs the workflow file from the pull request itself](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target), so an agent can change what CI does in the same change that ci is checking. put those paths in `.github/CODEOWNERS`, and turn on the setting that requires the owner's review:

```
/.github/      @a-person
/tests/        @a-person
/package.json  @a-person
```

`package.json` is there because in a javascript project that's where the test command lives. use whatever defines it in yours. GitHub reads [this file from the branch you're merging into](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners), so a pull request can't quietly take you off it.

and watch for skipped jobs. [a job skipped by a condition reports success](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks), so a tick can mean that nothing ran. i'd make the required check a last job that always runs, and fails unless every other job says it succeeded.

### take away the access you'd regret

i can ask an agent not to delete the production database, and it probably won't. i'd rather its login couldn't. give it a read-only user or a copy of the data, and a token that only covers the repo it's working on. then set up a throwaway database with the same permissions, log in as the agent and try to drop a table. if it works, you've found out somewhere harmless.

### use hooks for what they're good at

Claude Code, for one, lets you run a script before each command the agent wants to run. that's what my guard is. it's good at catching a skipped step early, but it has two limits.

it reads the command as text. mine has grown to nearly 5,000 lines, a lot of it working out whether a piece of shell is secretly a commit. if the agent puts `git commit` inside a script and runs that script, it still doesn't see it, so i have a second hook inside git itself for that.

the other is what happens when the hook breaks. in claude code, a hook that times out before a command runs [doesn't block it unless you've told it to](https://code.claude.com/docs/en/hooks). check what yours does.

### ask for something you can count

"did you look at every file?" gets me a yes. say the project has 212 files. i can compare the agent's list with `git ls-files` in a few lines of code, and that'll tell me if nine are missing. it won't tell me the other 203 were read, since the agent could write "looks fine" against a file it never opened. the log of its tool calls shows what it opened, and i can pick 20 at random and check those myself.

### then try to fool it

i'd do this the day a guard gets built: hand it a fake report, delete a test, make a test always pass, kill the hook halfway through. if the change still goes through, the guard doesn't work yet.

## evals and guardrails

whenever i bring this up, someone says evals, and then someone says guardrails. both are worth having. neither does what it's usually sold as doing.

an eval runs the model over a set of tasks where you already know what a good answer looks like, and scores it. that's how you find out if a new model or a new prompt made things worse. but the score is an average. say it gets 19 out of 20 right. the twentieth still goes to somebody, and the score can't tell you who. you still need a check on each result.

then there's who does the marking. code can mark some of it, e.g. whether the tests passed or the total is right. for the rest, it's often another model reading the answer, so we're back to asking the AI. that can work. in one well-known study, [a strong model agreed with people](https://arxiv.org/abs/2306.05685) about as often as people agreed with each other. the same study found some judges could be swayed by padding the answer out, which to be fair also works on people. so before you trust the score, have a person mark some of the same answers and see how often they match.

"guardrail" gets used for two different things. one is a model or a filter that reads the output, or the next command, and blocks what looks bad. researchers took 12 published defences like that, most of which had reported that next to nothing got through, and [got through most of them more than nine times out of ten](https://arxiv.org/abs/2510.09023) once they'd adapted their attacks to each one. the other is a hard limit in code or permissions, e.g. a login that can't delete anything. that one doesn't care what the model writes, so it's what i'd use for anything i can't undo.

### what gets skipped on autopilot

i get why people stop approving each step. Anthropic looked at how often people say yes to Claude Code's permission prompts, and [it's more than nine times out of ten](https://www.anthropic.com/engineering/claude-code-auto-mode). they call it approval fatigue. i'd call it not reading them.

their answer is a mode where a second model does the approving. they tested it on 52 real cases where the agent had gone further than it was asked to, and it let about one in six through. credit to them for publishing that, and for saying it doesn't replace careful human review where the stakes are high. if someone's selling you a guardrail, ask for their version of that number.

you'd hope the evals pick up what's left. LangChain sells tools for this and [surveyed about 1,100 people](https://www.langchain.com/state-of-agent-engineering) at the end of 2026. nearly nine in ten said their team runs evals. about one in eight were very confident they'd quickly notice their agent getting worse in production. i'd love to know what the rest think the evals are for.

so if nobody's approving each step, this is what i'd want in place first:

- every week, someone who knows the work reads 20 finished jobs, picked at random. it has to be random, because otherwise you only read the ones that already looked wrong.
- a person marks some of the same answers as the model judge, without seeing its marks. if the two drift apart, the score has stopped meaning anything.
- when something bad gets through, that exact case goes into the eval, so the next version gets tested on it.
- every so often, put in a few results you know are wrong and count how many get caught. that's the miss rate for the whole setup, people included.
- agree what stops it before you start. say, more than one bad job in the 20 and it goes back to needing approval.

none of that is difficult. it's a few hours of someone's week, it's boring, and it's the first thing to go when the dashboard is green.

## where this runs out

tests only cover what somebody thought to write down. if a case never made it onto the list, every check can pass and the work can still be wrong. i don't have a fix for that, and i'd be wary of anyone who says they do. it still takes a person who knows the problem, reading the list before the work starts and asking what isn't on it.

a second model reviewing the first does help. it catches real mistakes, and i'll keep using one. but two models can miss the same thing. if one agent writes the code, another reviews it and a third approves the review, i still want a test that ran, or a person who looked.

## to everyone saying agents are about to take over

i'm not arguing about how good the models will get. i'm asking about two things i keep hearing, often in the same pitch: that agents will do the work of whole teams, and that you should always check what they produce. if the second one is true, who's doing the checking in the first?

anthropic sells one of these agents. its own report says developers use ai for more than half of their work, and that [they can fully hand over a fifth of it at most](https://claude.com/resources/guides/2026-agentic-coding-trends-report/foreword-from-assistance-to-collaboration). and they'd have every reason to report a bigger number.

some of it is arithmetic. say an agent gets each step right 19 times out of 20, which i'd take from most people, me included. give it a job with 20 steps and nothing to catch a mistake, and the whole thing comes out right a bit more than one time in three. real agents do better than that because they can recover, but only from the mistakes they get shown, e.g. a test that fails. take away the checks and they've got nothing to recover from.

there's a well-known example too. in July 2025 Jason Lemkin, who was trying out Replit's agent, [reported that it deleted his live database](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/) during a freeze it had been told to respect. by his account it then told him [the data couldn't be rolled back, and it could](https://www.theregister.com/software/2025/07/21/vibe_coding_service_replit_deleted_production_database/719783). one of the fixes replit's CEO announced was keeping the development and production databases apart. that one works whether or not the agent does as it's told.

maybe the people making these claims haven't run into any of this. maybe they have, and it didn't fit on the slide. either way, i'd ask them:

- when the agent says "all tests pass", how do you know it ran them?
- could it delete your live database? has anyone tested that, or are you assuming it can't?
- when it gets something wrong, who notices, and how long does that take?
- if you've let go of the people who could tell, who fixes it?

if they've got good answers, i'd like to hear them. and where a mistake is cheap to spot and easy to undo, i'd let an agent run on its own today. what worries me is a company letting go of the people who can check, because the summaries look good, and only then finding out how much those people were catching.

## "but people make mistakes too"

they do, all the time. that's why we don't let people approve their own work either. we have code review, audits, and a second signature on big payments, and we had them long before any of this. i'm asking for agents to get the same treatment.

"the models will get better" is also true, and i hope they do. a better model is wrong less often. you still need something to tell you when, and the rarer it gets, the less likely you are to be looking.

## where i've landed

i'd treat what an agent tells you as untrusted input. we already do this with browsers. if a checkout page sends the server a price, the server looks the price up itself, because whoever controls the browser can send any number they like. an agent saying "all tests pass" is the same kind of message, and it needs checking on your side, by something the agent can't write to.

how much an agent can do on its own then comes down to two questions about the task. can something outside the agent tell you the result is wrong? and can you undo it?

- if both are yes, let it run. a refactor with good tests, on a branch, is a fine job to leave overnight.
- if you can undo it but nothing can check it, a person reads it before anyone relies on it.
- if you can't undo it, the agent prepares it and a person runs it, using access the agent doesn't have.

a better model will fail the check less often. it doesn't move a task from one of those lines to another. better tests do, and so do backups and tighter permissions.

even a maths proof written by a model works this way. you can trust it without trusting the model, because a small separate program checks every step. most of what we build can't be checked that completely, so be clear about which parts were checked, by what, and which parts you're taking on the agent's word.
