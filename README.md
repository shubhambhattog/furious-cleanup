# Furious cleanup

A skill for coding agents such as Claude Code and Codex. It is a set of ten clean-up jobs that you can repeat every few months, with numbers before and after.

## What it does

The agent works through ten jobs, one at a time:

1. Keep the chat history of your agents
2. Use less processor and memory
3. Make slow tool calls faster
4. Clean up old PRs and issues
5. Make CI faster
6. Lower the bills and the waiting time
7. Hunt for one very big speed win
8. Find code that nobody needs (report only)
9. Remove useless tests
10. Turn repeated agent mistakes into evals

A light round is jobs 1 to 6. A full round is all ten. You can also ask for one job.

The rules for every job:

- Measure first. A job without numbers does not start.
- Another agent argues against each idea before it is built.
- One win is one small PR (job 9 makes a single PR), with your normal review and green CI.
- Nothing is closed, bought or deleted before you say yes.
- The agent stops when two searches in a row bring no new win.

These are instructions for an agent, not a program that enforces them. Read the PRs before you merge them.

## Install

**Claude Code**

```sh
git clone https://github.com/shubhambhattog/furious-cleanup.git ~/.claude/skills/furious-cleanup
```

**Codex**

```sh
git clone https://github.com/shubhambhattog/furious-cleanup.git ~/.agents/skills/furious-cleanup
```

You can also download the folder and copy it to the same place. Other agents that read `SKILL.md` files work too: use the skills folder of that agent.

Where this comes from: [Claude Code skills](https://code.claude.com/docs/en/skills), [Codex skills](https://learn.chatgpt.com/docs/build-skills).

## Run

Open your project and ask for it.

| | Claude Code | Codex |
|---|---|---|
| Light round | `/furious-cleanup light round` | `$furious-cleanup light round` |
| Full round | `/furious-cleanup full round` | `$furious-cleanup full round` |
| One job | `/furious-cleanup only job 5` | `$furious-cleanup only job 5` |

The agent first shows you its plan and the settings it will use, for example the review rule and the number of open PRs. Change them there. Your own `AGENTS.md` or `CLAUDE.md` always wins.

## What it costs

There is no fixed number. It depends on the size of your repo and your history.

- **Small:** job 1.
- **Medium:** jobs 2, 3 and 5. They read a lot of history and logs.
- **Large:** jobs 4, 6, 7, 8, 9 and 10. They can use many tokens. Job 4 reads every open PR and issue. Job 8 reads every source file. Job 10 runs an agent again and again.

Start with one job if you have a small plan. Set a limit for each job. More PRs also mean more CI minutes and more reviews for you.

## The note it leaves behind

Each round writes one note into `runs/`, so that the next round can compare. Git ignores these notes, because they can hold private numbers. The empty form is [runs/TEMPLATE.md](runs/TEMPLATE.md).

This is an **invented example**, not a real result:

> **Cleanup: example-shop, March 2027**
>
> | What | Before | After |
> |---|---|---|
> | CI | 412 s | 268 s |
> | Full test run | 95 s, 640 tests, 6 false alarms | 71 s, 588 tests, 1 false alarm |
> | Open PRs and issues | 34 and 81 | 9 and 40 |
> | Hosting bill | $48 a month | $39 a month |
>
> **Built:** cache for CI packages (low risk), one database query in place of twelve on the order page (medium risk).
>
> **Dropped:** a faster paid CI runner. It saves 40 s, but it needs access to our secrets.
>
> **Left to do:** the search page is slow for very large shops.
>
> **Next time:** do job 9 when fewer PRs are open.

## Credit

The idea and the list of ten jobs come from a post by **Theo** ([t3.gg](https://t3.gg), [@theo on X](https://x.com/theo)) in December 2026. Thank you, Theo. The prompts and all other text in this repo are written fresh. This repo is not made or approved by him.

## Licence

[MIT](LICENSE), for everything in this repo.
