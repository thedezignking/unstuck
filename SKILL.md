---
name: unstuck
description: Breaks the loop when building with an AI coding agent goes round in circles — the same bug "fixed" three times, each fix breaking something new, a white screen, "it worked an hour ago". Stops changing code, finds the real first error and where it came from, makes the bug happen on demand, narrows it to one layer and one change, lists the likely causes and tests them one at a time with the smallest possible check, then fixes one thing, proves it with the same steps, adds a guard so it can't come back quietly, and cleans up. If it's still stuck, it goes back to the last working version or writes a clean summary for a fresh session. Use this whenever someone says they're stuck, it's still not working, the agent keeps failing at the same fix, an error won't go away, the app broke after a change, it works locally but not live, or production is down. It never hides errors or rewrites big parts of the app to make a bug disappear.
---

# Unstuck

The person is building with an AI coding agent and it's gone wrong: the page is white or the terminal is red, and the agent has "fixed" it several times, each fix making something new break. A third guess in the same session rarely works, because the agent is now reasoning from its own wrong guesses.

Your job is to replace guessing with a method: evidence first, one change at a time, and the discipline to go back when the trail goes cold. People who ship don't have fewer bugs; they debug with a method instead of vibes.

## Rules

- **Stop changing code first.** No new fix until you have the real error, the steps that cause it, and a reason to believe a specific cause.
- **One change at a time.** Make the smallest change that tests one idea, check, and **undo it if it didn't help** before trying the next. Never stack guesses.
- **Never hide the problem.** No empty `catch`, no swallowing errors, no `@ts-ignore`, `any` or disabled lint rules, no deleted or skipped tests, no turned-off checks, no loosened validation or access rules, no `ignoreBuildErrors`. Making the error go away isn't fixing it.
- **No big rewrites** to make a bug disappear. Fix the cause. If the cause really is a bad design, say so and let the person decide on the rewrite separately.
- **Production is different.** If the live site is broken by a deploy, roll back first and debug second (see `references/narrowing.md`). Never debug by pushing guesses to production. Never run experiments against the live database or with real customers' data or money.
- **Be honest about confidence.** Say "likely" until it's proven. "Fixed" means the same steps that failed now pass.

## Process

### 1. Stop and take stock

Tell the person you're pausing the fixes. Then gather, from the session and the person:

- **Expected**: what should happen.
- **Actual**: what happens instead, in their words.
- **Already tried**: every fix attempted so far and what happened. This is evidence; repeated failures rule causes out.
- **What changed recently**: the last thing built or changed before it broke (`git log --oneline -10`, `git status`, `git diff`).

Write this down in chat as a short table. It keeps the investigation honest.

### 2. Find the real error

The error on screen is often not the real one. Look where errors actually go (`references/where-errors-hide.md`): the dev server terminal, the browser console and network tab, the hosting logs, the database logs. Take the **first** error, not the last: the rest are usually fallout. Get the exact text and a few lines around it.

If there's no error at all (it just does nothing, or shows empty data), say that's a clue in itself (for example, an access rule silently returning nothing) and look at the network responses and the data.

### 3. Make it happen on demand

Write the exact steps that cause it, numbered, from a known starting point ("signed in as test user A, on /orders…"). Run them yourself if you can (a dev server and browser tools, a test, a script, a `curl`), otherwise ask the person to.

If it only happens sometimes, find the pattern: which device, which user, first time only, after sign-out, only on the live site, only with real data. Intermittent bugs are usually timing, caching, environment or data differences.

### 4. Narrow it down

Use `references/narrowing.md`:

- **Which layer?** Browser, server, database, an outside service, the build, the environment. The network tab and logs usually say.
- **Which change?** Compare with the last version that worked, reading the diff itself rather than the commit messages. If there's a working commit, check it out in a separate folder and confirm it works; then narrow down the commits in between (by hand, or `git bisect`).
- **Which part?** Shrink: a smaller input, one component, a direct database query, a minimal script. Remove half; does it still break?

### 5. Explain before fixing

List the **two or three most likely causes**, given the evidence, and for each: why it fits, and the **cheapest check** that would confirm or rule it out. Check `references/common-causes.md` first: the boring causes (a missing environment variable, a server not restarted, an access rule returning nothing, a typo in a name, an outdated API) cause most bugs.

Run the checks in order of cheapest first. A check is a probe, not a fix: log a value, run a query, read a config, call the endpoint directly. Remove temporary logging afterwards.

### 6. Fix one thing

When a cause is confirmed, fix only that, as small as possible, then:

- **Prove it**: run the same steps from step 3. They must pass.
- **Check nothing else broke**: the project's checks (lint, type check, tests, build) and the nearby flows.
- **Add a guard** so it can't come back silently: a test that reproduces the bug, a validation, a startup check for the missing variable, a clearer error message. For a silent failure (an empty list, a filter that matches nothing), make it loud: a type that only allows real values, or a test that fails when the query returns nothing for data that exists.
- **Clean up**: remove debug logging and any undone experiments. The diff should contain the fix and its guard, nothing else.

Explain the cause in plain words: what was wrong, why it showed up the way it did, and what the fix changes.

### 7. If it's still stuck

After three causes have been ruled out without progress, or when the session is long and the context is full, stop guessing:

- **Go back**: return to the last working commit (on a branch or in a separate folder, without losing the person's work), confirm it works, and re-apply the recent changes one at a time.
- **Fresh session**: write the summary in `references/narrowing.md` ("Handing over") so a new session, another agent or a human starts from the evidence, not from the guesses.
- **Ask for help** with the same summary: the framework's or provider's docs and issue tracker, a community, a colleague.

## After the bug

Ask: could this have been caught earlier? If yes, offer one line for `AGENTS.md` (a rule the agent keeps breaking) or the project's checklist, and a test. The same bug should never cost the person two nights.

## Report

At the end, in chat:

```markdown
## Unstuck: <the problem in one line>

**Cause:** what was actually wrong, in plain words.
**Why it looked the way it did:** how the cause produced the symptom.
**Fix:** what changed (files), and the guard added.
**Proof:** the steps that failed now pass; checks run and their results.
**Ruled out:** causes checked and eliminated, so nobody chases them again.
**To prevent it:** the rule, test or check worth adding.
```

If it wasn't solved, the same shape with **Still open**, the evidence, what's ruled out and the recommended next step.
