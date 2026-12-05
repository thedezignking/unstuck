# unstuck

A Claude skill for when building with an AI coding agent goes round in circles: the same bug "fixed" three times, each fix breaking something new, a white screen at 11pm, "it worked an hour ago". It stops the guessing and debugs with a method instead.

> **Evidence first, one change at a time.** It never hides an error, deletes a test or rewrites half your app to make a bug go away.

## Why

When an agent's fix fails twice, a third try in the same session rarely works: it's now reasoning from its own wrong guesses, and each guess adds new changes on top of the last. That's how one bug becomes three.

The people who ship don't have fewer bugs. They debug with a method.

## The method

1. **Stop.** No more fixes until there's evidence. It writes down what you expected, what happens, what's been tried and what changed recently.
2. **Find the real error.** The message on screen is the symptom. It looks where errors actually go (the dev server terminal, the browser console and network tab, hosting and database logs) and takes the **first** error, not the last.
3. **Make it happen on demand.** Exact numbered steps that cause it every time, or the pattern if it's only sometimes.
4. **Narrow it down.**
   - **Which layer?** Browser, server, database, an outside service, the build.
   - **Which change?** Compared with the last version that worked, without touching your current work.
   - **Which part?** Shrink the input, call the API directly, halve the feature.
5. **Explain before fixing.** The two or three most likely causes, each with the cheapest check that proves or rules it out, boring causes first: a missing environment variable, a server not restarted, an access rule quietly returning nothing.
6. **Fix one thing.** The smallest fix for the proven cause, then:
   - the same steps that failed now pass
   - your checks still pass
   - a **guard** is added so it can't come back quietly (a test, a check, a clearer error)
   - debug leftovers are cleaned up
7. **Still stuck?** Go back to the last working version and re-apply changes one at a time, or write a clean summary for a fresh session (or a human) that starts from the evidence, not the guesses.

If your **live site** broke after a deploy, it has you roll back first and debug second, and never experiments on production.

## What you get

A short write-up at the end:

- **Cause**: what was actually wrong, in plain words.
- **Why it looked the way it did**: how the cause produced the symptom.
- **Fix**: what changed, and the guard added.
- **Proof**: the steps that failed now pass, and the checks it ran.
- **Ruled out**: so nobody chases those again.
- **To prevent it**: the rule, test or check worth adding to your project.

## What it never does

- Stack guesses. Each change tests one idea and is undone if it didn't help.
- Hide the problem with empty `catch` blocks, `@ts-ignore`, `any`, disabled lint rules, deleted or skipped tests, or loosened checks.
- Rewrite large parts of the app to make a bug disappear.
- Debug by pushing guesses to production, or experiment on the live database or real customers' data.

## Install

Install with the [Skills CLI](https://skills.sh/), which works with Claude Code and the other agents that support skills.

### Everywhere (recommended)

Installs globally, so the skill is available in every project:

```bash
npx skills add thedezignking/unstuck -g
```

### One project only

Run from the project's root folder. The skill is added to that project and can be committed with it, so your team gets it too:

```bash
npx skills add thedezignking/unstuck
```

### Manual install (Claude Code)

If you'd rather not use the CLI, clone the repository into your skills folder.

macOS or Linux:

```bash
git clone https://github.com/thedezignking/unstuck.git ~/.claude/skills/unstuck
```

Windows (PowerShell):

```powershell
git clone https://github.com/thedezignking/unstuck.git "$env:USERPROFILE\.claude\skills\unstuck"
```

### Claude apps (web and desktop)

Download this repository as a ZIP (green **Code** button → **Download ZIP**) and upload it as a custom skill in Claude's settings.

### Update

```bash
npx skills update
```

Start a new session after installing or updating so the agent picks up the skill.

## Use

When you're stuck, say so in your own words, for example:

- "I'm stuck. It's still not working."
- "You've tried that three times. Unstuck."
- "The page is white and I don't know why."
- "It worked an hour ago."
- "It works locally but not on Vercel."
- "The live site is down."

Works well with [ship-check](https://github.com/thedezignking/ship-check) (catch problems at the end of each task, before they pile up) and [prd-writer](https://github.com/thedezignking/prd-writer) (a clear plan means fewer surprises).

## Files

```
unstuck/
├── SKILL.md                     # the method, the rules and the write-up
└── references/
    ├── where-errors-hide.md     # where to find the real error, status codes, silent failures
    ├── common-causes.md         # the usual suspects, and causes by symptom
    └── narrowing.md             # comparing with the last working version, shrinking, probes, production, handing over
```
