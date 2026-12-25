---
name: furious-cleanup
description: "A planned clean-up of a codebase and of the way coding agents work on it. Ten jobs: keep agent history, use less compute, faster tool calls, close old PRs and issues, faster CI, lower bills, a hunt for big speed wins, a slop audit, useless tests, evals from past failures. Use for 'furious cleanup', 'quarterly cleanup', 'yearly cleanup', 'big cleanup of this repo', or when the user asks for one of these jobs by name. Not for one bug, one PR or one slow page."
---

# Furious cleanup

Make a product, and the work on it, faster, cheaper and smaller **without breaking anything**.

The ten prompts are in [prompts.md](prompts.md). They are inspired by a list by Theo (t3.gg). This file holds the order, the limits and the rules. Where the project's own rules differ, the project's rules win.

## When

- **Light round:** jobs 1 to 6, about every three months.
- **Full round:** all ten jobs, about once a year.
- **One job:** when the user names it. Measure only what that job needs.
- A good time is when few agents run, few PRs are open and no launch is close.
- Never start because this file exists. The user starts a round. A round can last for many chats: the run note says where it stands.

## Set this for your project

Read the project's rules first (`AGENTS.md`, `CLAUDE.md` or similar). Use these defaults for everything they do not answer. Write the values into the run note, so that the next round can copy them.

| Setting | Default |
|---|---|
| Who says yes | The user who started the round |
| Models | Your strongest model for plans, code and checks. A cheaper one for reading and sorting |
| Before a merge | Green CI and one review by an agent or person who did not write the change. The user merges, unless they said that agents may |
| Heavy tasks at once (tests, builds, browsers) | 1 |
| Open cleanup PRs at once | 5 |
| Always ask first | Sign-in, payments, database structure, deleting data, CI workflows, paid services, settings outside the repo |
| Agent history to keep | At least 6 months, better a year |
| Limit for each job | Agree on a time or token limit with the user |
| Place for run notes | `runs/` in this skill folder. Git ignores them there. Use another private folder if you may not write here |

## Start

1. Read the project's rules.
2. Open the newest run note of this project. Copy [runs/TEMPLATE.md](runs/TEMPLATE.md) to `<year>-<month>-<project>.md` and take over the settings, the last numbers and the open ideas.
3. Measure the **scoreboard** before anything changes. A job starts only when its own numbers are in the note.
4. Tell the user in a few lines: which jobs, in what order, what it can cost and what needs an answer. Start when they agree.

**Scoreboard:**

- Oldest saved chat of each agent
- Hours that agents waited for slow commands (last 30 days)
- Full test run: seconds, number of tests, false alarms
- CI and deploy: seconds
- Open PRs and issues
- Each monthly bill
- Slowest pages and API answers: the median and the slowest 5 in 100
- Lines of source and lines of tests

## The ten jobs

Do one job at a time, in this order. Early jobs make the later ones faster. Give each job a fresh agent or a fresh chat, with the shared part and its prompt from [prompts.md](prompts.md), its row in this table and the rules below.

| # | Job | What it hands over | Keep in mind |
|---|---|---|---|
| 1 | **Keep the history** | Every agent keeps its chats long enough | Show the change first and back up the settings file. Claude Code: `cleanupPeriodDays`. Codex: `history.persistence`. Say that saved chats need disk space and can hold secrets |
| 2 | **Compute wins** | Where work waited for processor or memory, with minutes lost | Read the history first, build later. A better script or way of working counts too |
| 3 | **Tool call wins** | The slowest calls, how often they run, what makes them 10 times faster | Keep a separate list from job 2. Do not count a win twice |
| 4 | **PRs and issues** | A list: close, keep, look at first, with a reason for each | Close nothing until the user has seen the counts, a sample with the doubtful cases and the comments, and said yes. Before a close: file every fault that only this PR fixes, and save work that was never committed |
| 5 | **Faster CI** | Time before and after, minutes and money saved in 30 days, risk | Only compare paid runners: price, and access to code and secrets. Buying needs a yes |
| 6 | **Money and speed** | A small PR for each win, with old and new numbers | Start from the newest bills and cost reports. Do not measure the same thing twice |
| 7 | **10x hunt** | Ranked wins with numbers | The 10x win is an assumption, not a fact. Do not push the agent with a made-up story. Send it back at most twice |
| 8 | **Slop audit** | Types, places, lines, risk, real bugs found | Report only, no code changes. A second agent defends every line |
| 9 | **Useless tests** | A single PR with old and new numbers | Do it after job 8 and when few PRs are open, because it touches many files. Never remove a test that once caught a mistake, or one about money, sign-in, privacy or access |
| 10 | **Evals from failures** | A small, scored test set made from your own repeated mistakes | Do it last, because it can use the most tokens. Take private data out of every case |

No subagents in your tool? Do the job yourself, and do each check in a fresh chat.

## Rules for every job

- **The computer comes first.** Agents that only read may run side by side. Start only as many as the computer can carry. Tests, builds and browsers run one at a time, each with a time limit. Do not repeat the full test run to find unstable tests: take those numbers from the CI history.
- **Prove it wrong first.** Before a win is built, another agent tries to show that it is wrong, not worth it, or breaks something for somebody.
- **No change without a check.** Each change needs a test or a measurement that would fail if the change broke something. No check possible? Write the idea down and do not build it.
- **One win, one small PR.** Only job 9 puts all its changes into a single PR. Put the label of the job on top. Measure before and after under the same conditions. Give the size of the win and the risk: high, medium or low.
- **Normal reviews.** Every PR goes through the project's reviews and green CI. An easy win is no exception.
- **Do not flood the queue.** Keep to the limit for open PRs. Wins that are not built yet stay in the run note, best first.
- **Bad conditions count:** a very large account, a slow network, an old phone, a lost connection.
- **History is private.** It can hold secrets and personal data. Read it on the user's computer. Do not upload it anywhere, quote a secret, or put a chat into a PR.

**Stop when:**

- two searches in a row bring no new win. "Nothing found" is a good result.
- the job reaches its limit. Write down where it stands and ask.
- a change broke something. Undo it first, then find out why.

## Finish

1. Measure the scoreboard again, in the same way.
2. Complete the run note: before and after, what was built, what was dropped and why, what is left, and what to do differently next time.
3. Tell the user the result in a short table: what got faster, cheaper or smaller, what it cost, and what needs an answer. Compare it with the last round.
