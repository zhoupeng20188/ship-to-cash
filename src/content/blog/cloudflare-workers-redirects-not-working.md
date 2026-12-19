---
title: "Cloudflare Workers _redirects Not Working: 6 Causes and Fixes"
description: "Your Cloudflare Workers _redirects file ships, but rules are ignored or dropped. Six causes ranked, including the 100-rule cut-off, with a local lab."
pubDate: 2026-12-19
category: deploy
difficulty: intermediate
author: "Peng Zhou"
image: /og-cloudflare-workers-redirects-not-working.jpg
faq:
  - question: "Why do some _redirects rules work and others are silently dropped on Cloudflare Workers?"
    answer: "Rule order decides which budget a line is counted against. The first rule containing a splat (*) or a placeholder (:name) switches the parser out of static mode permanently. Every rule below that line, including exact paths, then counts against the 100-rule dynamic budget, and once that budget is exceeded the rest of the file is skipped."
  - question: "What is the difference between static and dynamic redirects in _redirects?"
    answer: "A static rule has a fixed source path, such as /old /new 301. A dynamic rule uses a splat (wildcard) or a placeholder, such as /blog/* /articles/:splat or /products/:slug /items/:slug. The documented limit is 2,000 static rules plus 100 dynamic rules, for 2,100 total, and the docs say static redirects should appear before dynamic redirects."
  - question: "How many redirects can a Cloudflare _redirects file hold?"
    answer: "Cloudflare's documentation lists 2,000 static redirects and 100 dynamic redirects, a combined maximum of 2,100. A local run against the Wrangler 4.86.0 parser confirmed 2,000 exact rules are accepted when no splat or placeholder appears, and that only 99 exact rules survive below a wildcard placed on line one. Beyond the limits, Cloudflare points to Bulk Redirects."
  - question: "Do _redirects rules apply to requests served by my Worker script?"
    answer: "No. Cloudflare's documentation states that redirects in _redirects are not applied to requests served by your Worker code, even when the URL matches a rule. If your Worker handles the path, return a redirect from the Worker, or forward the request to the assets binding and let the assets layer handle it."
  - question: "Can I open /_redirects on my deployed site to confirm the file shipped?"
    answer: "No. Cloudflare's documentation says the _redirects file is not itself served as a static asset. Requesting /_redirects returns the same not-found response as any other missing path, so a 404 there tells you nothing about whether the file shipped. Check the build output directory and the deployed configuration instead."
  - question: "Why does a rule match /old but not /old/?"
    answer: "The source path is matched as written, and Workers applies HTML handling (auto-trailing-slash by default) when serving HTML files. A rule for /old does not automatically cover /old/. Add a separate rule for each form you receive, or use a splat or placeholder if you want one rule to cover a family of paths."
  - question: "Which status codes are valid in a _redirects line?"
    answer: "The supported codes are 200, 301, 302, 303, 307 and 308, with 302 as the default when the status is omitted. In a local run against Wrangler 4.86.0, a line using 418 was rejected as invalid and an omitted status became 302. A 200 entry is a proxy, so its destination must be a relative path."
  - question: "My site is a single-page app. Should I use /* /index.html 200 in _redirects on Workers?"
    answer: "Workers static assets has a dedicated setting for this: assets.not_found_handling set to single-page-application serves index.html for navigation requests that do not match a file. Cloudflare's SPA routing guide documents that option. Use it rather than a wildcard rewrite rule, and keep _redirects for actual one-URL-to-another redirects."
---

You added a redirect to `_redirects`, deployed the Worker, requested the old URL, and got a 404. Or the first few rules work and the ones further down the file do nothing. Nothing in the build log is red, and the file is sitting right there in `dist/`.

On Cloudflare Workers static assets, that combination points to a specific mechanism. `_redirects` is read by a parser with two separate rule budgets, and which budget a line lands in depends on its position in the file. A wildcard near the top can quietly push every exact rule below it into a small "dynamic" bucket. When that bucket fills, the parser stops reading and the rest of the file is gone.

> Note on evidence: the rule counts below come from a local lab that extracted `parseRedirects()` verbatim from the installed Wrangler 4.86.0 bundle (`wrangler-dist/cli.js`, SHA-256 `71ffe53e…dcd198`, lines 62113–62475), ran it on Node 22.23.4 against six synthetic `_redirects` files, and recorded every accepted and rejected line. The source and evidence are in the [`workers-redirects-lab`](https://github.com/zhoupeng20188/shiptocash-verification-labs/tree/e9e6e009cad4737954d31b2e7c3f555cddcc3999/workers-redirects-lab) project. That lab tests the parser only: the pinned workerd binary needs macOS 13.5 and this machine runs 13.0.1, so no local HTTP server or deploy was run. Runtime behaviour — Worker responses, 404 handling, `run_worker_first` — is taken from Cloudflare's docs and the linked issue, not from the lab. I have kept the two kinds of claim separate.

## Find your symptom first

"Redirects not working" is four or five different failures. Match what you see before editing anything.

| What you see | Most likely cause | Go to |
|---|---|---|
| The first rules fire, rules lower in the file do nothing | An early wildcard or placeholder collapsed the budget | Cause 1 |
| Every rule is ignored, including a simple exact path | A Worker script serves the request, or the file is not in the asset directory | Cause 2, Cause 3 |
| The wrong rule wins, or `/old` works but `/old/` does not | Matching and precedence | Cause 4 |
| A line is simply never applied | The line was rejected as invalid | Cause 5 |
| The old URL shows a bare 404 instead of redirecting or showing your 404 page | 404 handling is not configured | Cause 6 |

## Cause 1 (most common): a wildcard early in the file pushes exact rules into the 100-rule budget

Cloudflare's redirects documentation gives the headline limits: a `_redirects` file is limited to **2,000 static redirects and 100 dynamic redirects**, a combined total of 2,100. It also says static redirects should appear before dynamic redirects.

What the docs only imply, and what the parser actually does, is the part that bites. In `parseRedirects.ts`, a flag starts as `true` and is permanently set to `false` the first time a rule's source contains a splat (`*`) or a placeholder (`:name`). From that line onward, **every** later rule — including plain exact paths — is counted against the 100-rule dynamic budget. When the count exceeds 100, the parser breaks out of the loop and skips the remainder of the file, including any catch-all at the bottom.

This is tracked as [workers-sdk issue #14694](https://github.com/cloudflare/workers-sdk/issues/14694), opened on 14 July 2026 and still open when this was written. The issue reports that the overflow is recorded internally but was not surfaced in `wrangler deploy` output, so a large file can lose its tail without a visible error. Docs are being updated to make the ordering rule explicit ([cloudflare-docs PR #32083](https://github.com/cloudflare/cloudflare-docs/pull/32083)). Until the parser changes, assume the order-dependent behaviour is what your file gets.

Here is what the lab measured. All files use only exact paths plus one splat or placeholder; the only variable is order.

| `_redirects` layout | Rules in file | Rules accepted |
|---|---|---|
| 1 exact rule, then 1 splat and 1 placeholder | 3 | 3 |
| Splat first, then 100 exact rules | 101 | **100** (exact rule #100 dropped) |
| 100 exact rules first, then the same splat | 101 | **101** |
| Placeholder first, then 100 exact rules | 101 | **100** (exact rule #100 dropped) |
| 2,001 exact rules, no splat or placeholder | 2,001 | **2,000** |

Read rows two and three together. Same 101 rules. In one order the last exact rule is gone; in the other all 101 survive. And a placeholder triggers the same switch as a splat — a single pattern like `/products/:slug` near the top of a file is enough.

The parser's own message for the overflow is `Maximum number of dynamic rules supported is 100`, followed by how many remaining lines it skipped. The fix is structural, not a syntax tweak:

```text
# Good: exact rules first, dynamic rules last, and <= 100 rules from the first dynamic line down
/old-pricing /pricing/ 301
/old-about /about/ 301
/blog/* /articles/:splat 302
/products/:slug /items/:slug 301

# Bad: the wildcard on line 1 turns every exact rule below it into a dynamic rule
/blog/* /articles/:splat 302
/old-pricing /pricing/ 301
/old-about /about/ 301
... 98 more exact rules ...
```

Three practical rules follow:

1. **Sort the file static-first.** Exact paths at the top; splats and placeholders below them.
2. **Count from the first dynamic line.** That line plus everything under it must be 100 rules or fewer. Exact rules above it use the separate 2,000 budget.
3. **Move bulk-location redirects out of the file when you outgrow it.** Cloudflare's [Bulk Redirects](https://developers.cloudflare.com/rules/url-forwarding/bulk-redirects/) run in front of the Worker and are not bound by these file limits.

## Cause 2: your Worker script is answering the request

Cloudflare's [redirects documentation](https://developers.cloudflare.com/workers/static-assets/redirects/) carries a caution that surprises people who moved from Pages: redirects defined in `_redirects` **are not applied to requests served by your Worker code**, even when the URL matches a rule.

That matters whenever a Worker script is in the path. With `assets.run_worker_first: true`, every request reaches your `fetch()` handler before assets, so a redirect rule never gets the chance to fire for paths the Worker answers. With selective setup, only the listed patterns do that — but if a route is served by code, `_redirects` is not in the chain. The [Worker script routing guide](https://developers.cloudflare.com/workers/static-assets/routing/worker-script/) covers `run_worker_first` and the assets binding in full.

Two clean fixes:

- **Return the redirect from the Worker.** `return Response.redirect(new URL('/new-path/', request.url), 301)` for the paths the Worker owns, or read the mapping from a config object.
- **Let assets handle it.** If the Worker only needs to inspect some routes, scope `run_worker_first` to an array of patterns, or forward the request to `env.ASSETS.fetch(request)` and return that response so the assets layer applies its own routing.

The symptom is distinct from Cause 1: not "later rules missing" but "no rule fires for this path at all", usually with a response that looks like your Worker's output rather than Cloudflare's plain 404.

## Cause 3: the file is not in the directory you deployed

The parser reads `_redirects` from the static asset directory. In `wrangler.jsonc` that is whatever `assets.directory` points at:

```jsonc
{
  "name": "my-site",
  "compatibility_date": "2025-07-08",
  "assets": {
    "directory": "./dist"
  }
}
```

With Astro, Vite and most frameworks, files in `public/` are copied into the output directory at build time. A `_redirects` created at the project root is not copied. A build that cleans `dist/` and then fails to copy `public/` leaves you deploying a site without the file. The same class of failure hits images and other emitted assets — I wrote about the [build-path version of this for Astro images](/deploy/astro-images-not-loading-after-deploy/) — and the check is the same: look at the file in the output directory, not the source directory.

And here is a check that does **not** work. A common tip is to open `https://your-site/_redirects` after deploy to see whether the file shipped. On Workers static assets the docs state plainly that the file is not itself served as a static asset. Requesting it returns a not-found response whether the file is present or not, so treat that 404 as expected and inspect `dist/_redirects` or the deployment's uploaded files instead.

If you are comparing this against Cloudflare Pages behaviour, remember that Pages and Workers read the same file format but differ in surrounding configuration, much like their [environment variable rules differ between Pages and Workers](/deploy/cloudflare-pages-environment-variables-not-working/).

## Cause 4: the rule matches, but another line wins or the path differs

Cloudflare evaluates the rules top to bottom and the **top-most match wins**. Duplicate rules for the same source are not merged. The lab confirmed that a second rule for an existing path is rejected with `Ignoring duplicate rule for path /dup.` and the first rule keeps its status.

Other matching details that look like "the rule is broken":

- **Trailing slash.** `/old` and `/old/` are different source strings. Workers' `html_handling` defaults to `auto-trailing-slash`, which affects how HTML files are served, but it does not rewrite your source patterns. If visitors hit both forms, write both rules, or use a splat that covers the family.
- **Fragments.** Anything after `#` is evaluated by the browser, not by Cloudflare, so a fragment in a source path is not part of the match.
- **One splat per source.** A source like `/a/*/b/*` is not supported; one wildcard, placed where you need it.
- **A catch-all above everything else.** `/* /something 302` placed at the top wins over every rule below it. Put broad rules last.
- **Redirect loops.** A rule whose destination matches its own source, or a chain that circles back, produces `ERR_TOO_MANY_REDIRECTS` instead of a 404. If the cycle involves SSL mode or a proxy in front, the [redirect-loop walkthrough](/deploy/vercel-custom-domain-ssl-not-working/#redirect-loop) covers the diagnosis.

## Cause 5: the line was rejected as invalid

Each non-comment line must be exactly two or three whitespace-separated tokens: `source destination [status]`. Lines that fail validation are dropped, and whether you see anything about them depends on where the file is parsed.

Supported status codes are **200, 301, 302, 303, 307 and 308**. The default is 302 when you leave the code out. In the lab, a line with `418` was rejected with a message naming the valid codes, and a two-token line produced a 302 rule. A `200` entry is a proxy (rewrite), not a redirect, and its destination must be a relative path. A redirect to another host needs an absolute `https://` destination.

A small typo is easy to miss in a long file: a missing leading slash, an extra column, a status code from another system. Re-read the lines around the ones that fail, or run the file through the lab's `verify` script, which prints which lines were accepted and which were rejected.

## Cause 6: it is not a redirect failure at all

If an old URL has no rule, or the rule's destination does not exist, what the visitor sees is decided by `not_found_handling`. On Workers static assets the default is `none`, which means an unmatched path gets a bare 404. Nothing in `_redirects` changes that.

- **`"404-page"`** serves the nearest `404.html` from your asset directory with a `404` status. This is the setting to use when you have a designed 404 page — and unlike Pages, which finds a `404.html` automatically, Workers needs it configured explicitly.
- **`"single-page-application"`** serves `index.html` for navigation requests that do not match a file. That is the documented approach for an SPA; if refresh on a deep link is the actual problem, the [cross-host routing guide](/deploy/client-side-routing-404-vercel-netlify-cloudflare/) covers that failure separately.

The [SSG and custom 404 page guide](https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/) and the [SPA routing guide](https://developers.cloudflare.com/workers/static-assets/routing/single-page-application/) show the exact `wrangler.jsonc` shapes.

## How to verify before and after deploy

1. **Open the built file.** Read `dist/_redirects`, not `public/_redirects`. If it is not in the output, stop — solve that first.
2. **Find the first `*` or `:`.** Count that line and everything below it. If the total is over 100, move exact rules above it or split the file.
3. **Check for duplicates and bad status codes.** First rule for a path wins; 200 proxies must point inside the site.
4. **Deploy, then request the old path without following redirects.** `curl -sI https://example.com/old-path | head -5` — you want a `301` or `302` and a `location` header, not a 404 and not a full page.
5. **Request a deliberately missing path.** Confirm whether you get your 404 page or a bare 404, and adjust `not_found_handling` if it matters.
6. **If you need to see which rules the parser keeps,** clone the lab and run `npm ci && npm run verify`; replace the synthetic rules in `scripts/verify.mjs` with your own file and read the output.

## When to use which tool

| Need | Best fit |
|---|---|
| A curated list of old-to-new paths for a static site | `_redirects` in the asset directory, static rules first |
| Thousands of migrated URLs, or changing rules without redeploying | [Bulk Redirects](https://developers.cloudflare.com/rules/url-forwarding/bulk-redirects/) |
| Redirects that depend on auth, headers, cookies or request logic | Worker code — `_redirects` never runs for responses your Worker returns |
| SPA deep links falling through to 404 | `not_found_handling: "single-page-application"`, not another redirect line |

## Official references

- [Cloudflare Workers static assets: Redirects](https://developers.cloudflare.com/workers/static-assets/redirects/) — limits, ordering, Worker caution
- [workers-sdk issue #14694](https://github.com/cloudflare/workers-sdk/issues/14694) — order-dependent static/dynamic classification and dropped tail
- [cloudflare-docs PR #32083](https://github.com/cloudflare/cloudflare-docs/pull/32083) — documentation update for the ordering rule
- [SSG and custom 404 pages](https://developers.cloudflare.com/workers/static-assets/routing/static-site-generation/) — `not_found_handling: "404-page"` and `html_handling`
- [Worker script routing](https://developers.cloudflare.com/workers/static-assets/routing/worker-script/) — `run_worker_first` and the assets binding
- [SPA routing](https://developers.cloudflare.com/workers/static-assets/routing/single-page-application/) — `single-page-application` fallback
- [Bulk Redirects](https://developers.cloudflare.com/rules/url-forwarding/bulk-redirects/) — redirects that outgrow the file limits

A redirect file that loses its tail is not a mystery. It is a parser with an order-dependent budget, and the fix is usually moving ten lines above a wildcard.
