# The ten prompts

One prompt for each job in [SKILL.md](SKILL.md). The list of jobs is inspired by a post by Theo ([t3.gg](https://t3.gg)). The text is our own.

If you use a prompt without the skill, paste the shared part first. Then add the job.

## Shared part, for every job

> Read the project's rules and the last run note. Do only the job below.
>
> Write down today's numbers before you change anything, and how you got them. No number, no change.
>
> Agents that only read may work in parallel, as many as this computer can carry. Run one test suite, build or browser at a time.
>
> Let a fresh agent argue against each idea. Build only what still makes sense after that.
>
> Every win gets its own small PR with the label on top, the old and the new number, and the risk. It goes through our normal review.
>
> Ask me before you close, buy or delete something. Ask me too before you touch sign-in, payments, the database structure or CI workflows.
>
> Finish when two searches in a row bring no new win, or when you reach the limit we agreed on. An empty result is fine. Update the run note and show me the list: the biggest win with the lowest risk comes first.

## Job 1: Keep the history

> Find the coding agents on this computer and look up how long each one saves its chats. Give me a table: agent, current limit, oldest chat that still exists, disk space.
>
> Suggest a new value where chats disappear too early. After my yes, back up the settings file, change that one value and check that the agent still starts.

## Job 2: Compute wins

Label: `Compute win`

> Read the saved agent chats of this project from the last 30 days. Look for moments when work stood still because the processor or the memory was full: killed processes, timeouts, a queue for the test run.
>
> Add up the lost minutes for each cause. Suggest the smallest fix for the biggest causes. It can be in the code, in a script or in the way we work.

## Job 3: Tool call wins

Label: `Tool call win`

> Take the same chats and group the tool calls by command: number of calls, usual time, longest time, total time.
>
> Start with the group that has the largest total. Find out why it is slow. Look for a fix that changes the scale, for example a cache, a narrower command or one call in place of many. Leave out everything that job 2 has counted.

## Job 4: PRs and issues

> Sort the open PRs and issues into three lists: close, keep, needs my eyes. Read the full discussion, then look in the code to see if the problem still exists. Give one line with the reason. If you are not sure, use the third list. Skip items that a maintainer worked on recently.
>
> Protect what would get lost. If a PR holds the only fix for a real fault, open an issue for that fault. Save work that was never committed.
>
> Show me the counts, a sample with the doubtful cases and the comments you want to post. Close nothing yet.
>
> After my yes, look at each item once more just before you close it. Post the reason in a friendly tone and explain how to get the item opened again. Respect the API limits of the host.

## Job 5: Faster CI

Label: `CI win`

> Take the last 30 days from the CI history: time of each step, time in the queue, repeated runs. Show me the longest path from push to green. Only that path decides how long people wait.
>
> Make that path shorter. Run steps side by side, reuse packages and builds, and drop work that is done twice. Keep every check that protects the main branch.
>
> For each win, give me the time before and after, and the minutes and money saved in a month. If a paid runner could help, compare the prices and what it can see of our code and secrets. Do not sign up for anything.

## Job 6: Money and speed

Label: `Cost win`

> Start with the newest bill of every service we pay for. Tell me which bills you cannot see. Beside them, list the slowest pages and API answers.
>
> Trace each large cost and each slow answer back to the code behind it. Look at the database, the data we send to the browser, logs, images, scheduled work and results that we calculate again and again.
>
> Give every idea a number: money in a month or time for one request. Work from the top of the list.

## Job 7: 10x hunt

Label: `Speed win`

> Assume that a 10x win is hiding here. Measure first. This is an assumption and not a fact, so tell me if the numbers say no.
>
> Follow one important user action from the click to the finished screen, and one background task from start to end. Write down where the time goes. Take the largest block and ask why we need it at all.
>
> Measure again with a very large account, a slow network, an old phone and a lost connection.
>
> I may send you back for another look, but not more than twice.

## Job 8: Slop audit

> Change no code in this job. The result is a report.
>
> Make a checklist first. Use the kinds of code that this repo added and removed again later, and add the known bad habits of AI-written code. Then go folder by folder and tick off every file, so that nothing is left out.
>
> For each find, a second agent looks for a reason to keep it: callers, settings, scripts, public interfaces, users outside this repo.
>
> Give me a table: type, place, lines, risk, reason. Count each line once. Put real bugs in their own list.

## Job 9: Useless tests

Label: `Test clean-up`

> Get the starting numbers from the CI history: time of the suite, the slowest files, and tests that failed and then passed with the same code.
>
> Make a protected list before you judge anything. It holds each test that ever caught a real mistake, and all tests about money, sign-in, privacy or access. These stay.
>
> For every other test, ask which mistake would make it fail. No answer: remove it. Same answer as another test: merge the two. Good answer but slow: speed it up.
>
> This job ends in one PR with the time and the number of tests before and after. Prove that it is safe: break the code on purpose in a few places and show that the remaining tests notice.

## Job 10: Evals from failures

> Search the saved chats for mistakes that agents made more than once in this project. Pick five to ten that cost the most time.
>
> Make a small test case from each one: the files at the start, the request, the instructions the agent had, and a check that says pass or fail without a person. Replace names, secrets and customer data with invented ones.
>
> Run each case a few times with today's setup. If it does not fail, repair it or drop it.
>
> Then improve one thing at a time: an instruction, a skill or a tool. Keep a change only if the score goes up and no other case gets worse.
