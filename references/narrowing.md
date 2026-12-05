# Narrowing it down

## Compare with the last version that worked

If the project uses Git, the fastest question is often "what changed?".

- `git log --oneline -15` and `git diff <last-good>..HEAD --stat` show what changed since it last worked.
- To check an old version **without touching the person's work**, open it in a separate folder:
  ```bash
  git worktree add ../app-last-good <commit>
  # install the dependencies there (npm ci; don't link node_modules from the main folder),
  # run it, confirm it works
  git worktree remove ../app-last-good
  ```
  Don't `git stash` or `git checkout` over uncommitted work; it can lose or tangle it.
- With several commits in between, find the first bad one: try the middle commit, then the middle of the half that's broken (by hand, or `git bisect start`, `git bisect bad`, `git bisect good <commit>`, then test each step it picks; `git bisect reset` when done, in a separate folder if there's uncommitted work).
- Uncommitted changes since the last commit: read `git diff` carefully; the bug is usually in there.
- **Read the diff, not the commit message.** A commit called "tidy constants" or "small cleanup" can carry the change that broke everything.

## Shrink it

- **Smaller input**: one item instead of a hundred, a short name instead of a long one, a fresh test user.
- **One layer at a time**: call the API route directly (`curl`, the browser network tab's "copy as fetch") to separate the page from the server; run the database query directly (local Studio or SQL) to separate the server from the database.
- **Halve it**: comment out half the feature or the component. Still broken? The bug is in the other half. Repeat. Put everything back afterwards.
- **Minimal reproduction**: a tiny script or test that shows the bug on its own. It's also the guard test once fixed.

## Probes, not fixes

A probe answers one question and changes nothing about behaviour:

- Log the one value you're unsure of, at the one place it matters (and remove it afterwards).
- Check whether an environment variable is set, without printing it: `console.log("KEY set:", Boolean(process.env.KEY))`.
- Run the query the code runs, as the same user, and see what comes back.
- Read the installed version of a library and the docs for that version.

## Production is broken

1. **Is it everyone or just one person?** Another phone, another network, a private window.
2. **Did a deploy just happen?** Check the latest deployment and when the errors started.
3. **If a deploy broke it, roll back first.** Most hosts can promote the previous working deployment back to production in a few clicks. Users get the working version while you debug calmly. The person does this, or confirms it.
4. **Read the logs** around the time it started (hosting, database, payment provider).
5. **Reproduce it locally or on a preview** with test data, then use the method. Never experiment on production or its database.

## Handing over

When three likely causes are ruled out, or the session is long, write this and start fresh (a new session, another agent, or a human):

```markdown
# Stuck: <the problem in one line>

## Expected vs actual
- Expected: ...
- Actual: ...

## Steps to reproduce
1. ...

## The first error (exact)
<error text and a few lines around it> — seen in <terminal / console / logs>

## Environment
Local / preview / production · framework and key library versions · what changed recently

## Ruled out (and how)
- <cause> — <the check that ruled it out>

## Best remaining guesses
- ...

## Relevant files
- path/to/file.ts — why it matters
```

Paste only the relevant files into the fresh session, not the whole project. Never include secret values.
