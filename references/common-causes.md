# Common causes, by symptom

Check the boring causes first. Most bugs in AI-built apps are one of these, not something deep.

## The usual suspects (check these first)

1. **An environment variable** is missing, misspelt, set in the wrong file, not set on the host, or set for the wrong environment (preview vs production). Browser-exposed variables (`NEXT_PUBLIC_*`, `VITE_*`) are baked in at build time, so they need a rebuild.
2. **The server needs restarting** after changing env files, config or installing packages.
3. **An access rule** (row level security) returns nothing instead of an error, so lists come back empty.
4. **A package isn't installed**, or two versions conflict (`npm install`, check the lockfile).
5. **Data the code expects doesn't exist**: an empty list, a signed-out user, a record created before a new column existed (`null` where the code expects a value).
6. **An outdated way of doing something**: the agent wrote code for an older version of the framework or library (check the installed version in `package.json` against the docs).
7. **A typo** in a table, column, route, file path, import or environment variable name.
8. **A file in the wrong place**: a route outside the routes folder, a server-only module imported into client code.

## By symptom

**White screen / "Application error"**
- A crash while rendering: the browser console has it. Often reading a property of `undefined` (data not loaded yet, or empty).
- A server component threw: the dev server terminal has it.

**Works locally, broken live**
- Environment variables not set on the host, or set only for preview.
- The database: production has a different schema (a migration wasn't run there) or different data.
- Auth redirect URLs or allowed origins still point at localhost.
- Case-sensitive file names (works on Windows/macOS, fails on Linux servers).
- Build-time vs runtime: a value read at build time is stale, or a page was rendered statically when it needed to be dynamic.

**Hydration error / "Text content does not match"**
- Something differs between the server and the browser: dates and times, random values, `window`/`localStorage` used during render, browser extensions changing the page, invalid nesting (a `<div>` inside a `<p>`).

**401 / signed out unexpectedly**
- The session isn't reaching the server: cookies not set or not sent, the wrong domain, middleware not refreshing the session.
- Using a check that reads an unverified session where a verified one is needed (or the reverse).

**403 / "permission denied" / "violates row-level security policy"**
- A policy doesn't allow this action for this user, an insert's `with check` fails (the row's owner doesn't match the signed-in user), or the request isn't signed in at all.

**"Module not found" / "Cannot find module" / "Could not find the Next.js package"**
- A package isn't installed, an import path is wrong, a path alias isn't configured, or a server-only package is imported in browser code.
- `node_modules` is a link (symlink or junction) pointing outside the project folder, common in copied worktrees and monorepos. Bundlers such as Turbopack won't read files outside the project root, even though the files exist. Install the dependencies inside the folder, or set the bundler's root.

**CORS error**
- The browser is calling a different origin that doesn't allow it. Usually the call should go through your own server instead, or the other service's allowed origins need the app's address.

**Changes don't show up**
- Server not restarted, browser cache, a cached page or data that needs revalidating, the wrong environment or branch deployed, editing a file the app doesn't use.

**Intermittent**
- Timing (two requests racing, something not awaited), caching, a flaky outside service, rate limits, data that only some users have.

**Payments, emails or webhooks "not working"**
- Test vs live keys mixed up, webhook URL pointing at the wrong address or environment, signature check failing because the body was parsed before checking, emails going to spam or the sender domain not verified.

**Slow or timing out**
- A query without an index, fetching far more data than needed, calls made one after another that could run together, an outside service that's slow, a serverless function hitting its time limit.
