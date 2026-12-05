# Where errors hide

The message on the page ("Something went wrong", a white screen) is the symptom. The real error is usually somewhere else. Take the **first** error in time; later ones are usually fallout from it.

| Where | What you'll find | How to get it |
|---|---|---|
| **Dev server terminal** | Server errors, build and compile errors, failed database or API calls made on the server | The window running `npm run dev` (or the project's dev command). If you started it, read its output; otherwise ask the person to copy the first red block. |
| **Browser console** | Errors in the page itself: crashes, hydration errors, failed imports, CORS | Right-click → Inspect → Console. With browser tools, read the console messages directly. |
| **Browser network tab** | Failed requests and their status codes and response bodies | Inspect → Network, reload, click the red request, read the response. |
| **Hosting logs** (Vercel, Netlify, Render…) | Errors on the live or preview site, function crashes, timeouts | The project's dashboard → Logs (or the provider's CLI, read-only). Filter by the time it broke. |
| **Build logs** | Why a deploy failed | The failed deployment's build output. |
| **Database logs** (Supabase, etc.) | Query errors, auth errors, policy denials | The project's dashboard → Logs. For a local Supabase, the local Studio. |
| **Payment and email providers** | Failed webhooks, rejected requests | Paystack / Stripe dashboard webhook logs, the email provider's activity log. |
| **Test output** | The assertion that failed and where | Re-run the one failing test with the runner's verbose flag. |

## Reading status codes

- **400**: the request was wrong (missing or invalid input). Look at what was sent.
- **401**: not signed in, or the session didn't reach the server (cookies, headers, expired session).
- **403**: signed in but not allowed (permissions, access rules, CSRF/origin checks).
- **404**: wrong address, a route in the wrong folder, a record that doesn't exist (or that access rules hide).
- **405**: wrong method (GET vs POST) for the route.
- **409 / 422**: a conflict or a validation rule refused it; the response body usually says why.
- **429**: rate limited.
- **500**: the server crashed; the real error is in the server logs, not the browser.
- **502 / 503 / 504**: an outside service or the function itself failed or timed out.

## When there's no error

Silence is a clue:

- **Empty list, no error**: often an access rule (row level security) returning nothing, a filter on the wrong column, or data that doesn't exist for this user.
- **Button does nothing**: an error swallowed in a `catch`, a form that isn't submitting, an event handler on the wrong element. Check the console and network tab for a request at all.
- **Old content after a change**: caching, a stale build, a server that needs restarting, the wrong environment.

## Getting it from the person

If you can't see an error yourself, ask for exactly one thing at a time:

> Open the terminal where the app is running and copy the first red error, plus the five lines above it.

> In the browser, right-click → Inspect → Console. Reload the page and copy the first red line.

Never ask them to paste secret keys or full environment files; ask whether a variable is set, not what it is.
