---
title: "Astro View Transitions: Script Not Running After Navigation"
description: "Astro script works on first load, then dies after navigation? Here's why bundled scripts run only once, and which of the four fixes fits your case."
pubDate: 2026-12-11
category: monetize
difficulty: intermediate
author: "Peng Zhou"
image: /og-astro-view-transitions-script-not-running.jpg
faq:
  - question: "Does adding ClientRouter stop all my scripts from working?"
    answer: "No. Astro's view transitions guide says bundled module scripts, the default, are only ever executed once and are ignored after initial execution even if the script exists on the new page. Inline scripts have the potential to be re-executed if they exist on a page visited multiple times. Which script breaks depends on how Astro processed it and what it does."
  - question: "What is the difference between astro:page-load and astro:after-swap?"
    answer: "astro:page-load fires at the end of navigation, after the new page is visible and blocking styles and scripts are loaded, on both initial load and subsequent navigation. astro:after-swap fires immediately after the new page replaces the old one, before the new page's DOM elements render and scripts run. Use page-load to set up listeners; use after-swap when an action must happen before the new page renders."
  - question: "Can I add data-astro-rerun to any script to make it run again?"
    answer: "No. Astro's documentation says adding any attribute to a script implicitly adds is:inline, so data-astro-rerun is only available for scripts that are not bundled and processed by Astro. The documented form is a script with both is:inline and data-astro-rerun. A bundled module script cannot be made to re-run this way."
  - question: "Why does my button work on the first page but not after I navigate?"
    answer: "A bundled module script runs once. If its listener was attached to elements in the old body, and the router completely replaces the body on navigation, those elements are gone and the script does not run again to attach listeners to the new ones. The documented fix is to run the setup inside astro:page-load, which fires on every navigation."
  - question: "Do I need to rebind a Stripe buy button after a view transition?"
    answer: "Astro's client-side scripts guide says that although a script only runs once, the browser runs a custom element's connectedCallback each time it finds that element on the page. A Stripe buy button is a custom element, so a View Transitions swap generally needs no explicit rebind. Verify by navigating between two pages in your own build rather than assuming."
  - question: "What does data-astro-reload on a form actually do?"
    answer: "It opts that single form out of router transitions and triggers a browser refresh, overriding any ClientRouter on the page. Astro documents it on both a and form tags, and states that the router triggers in-page transitions from form elements for both GET and POST requests. Use it when a real navigation is the behaviour you want."
  - question: "Do view transitions work in browsers without the View Transitions API?"
    answer: "Astro's ClientRouter includes fallback support. The documented options are animate, the default, where Astro simulates transitions with custom attributes; swap, where the old page is replaced immediately with no animation; and none, which gives full page navigation in unsupported browsers. Animations are also disabled when the visitor prefers reduced motion."
  - question: "Should I re-inject my analytics beacon on astro:page-load?"
    answer: "Not by default. A script that owns its own listeners, such as a checkout button, needs a rebind. A beacon injected at the edge is a different object with a different rule. Cloudflare states that only one JS snippet can be rendered and used per page, so duplicating one is a known cause of inflated page views. Check the served HTML first."
---

Your script works when you land on the page. Then you click an internal link, the page changes, and the button does nothing. There is no red error in the console, the build is green, and the script tag is still in the HTML. That combination — silent, navigation-dependent, invisible to a static check — is the signature of a script meeting Astro's view transitions.

Typical reports sound like this:

> `LemonSqueezy.Refresh is not a function` after clicking to a second product page
>
> A copy button that worked on the first article and never works again
>
> `document.getElementById(...)` returning `null` in a handler that ran fine on load
>
> A view counter that renders once, then stays blank on every other article

This is a documentation-based explanation, not a report of a live test on this site. The commands below are checks you run against your own build, and the examples are illustrative shapes, not copied production handlers. Astro changes behaviour between releases, so verify each claim against the [Astro view transitions guide](https://docs.astro.build/en/guides/view-transitions/) and the [client-side scripts guide](https://docs.astro.build/en/guides/client-side-scripts/) before relying on it.

## The one rule that explains most of it

Astro processes a `<script>` tag with no attributes other than `src` into a bundled ES module. The [client-side scripts guide](https://docs.astro.build/en/guides/client-side-scripts/#script-processing) lists what that processing does: TypeScript support, import bundling, conversion to `type="module"`, deduplication, and automatic inlining when small.

The consequence is stated directly in the [view transitions guide](https://docs.astro.build/en/guides/view-transitions/#script-re-execution):

> "Bundled module scripts, which are the default scripts in Astro, are only ever executed once."
>
> "After initial execution they will be ignored, even if the script exists on the new page after a transition."

A regular page load destroys the whole document, so the module runs again. A view transition does not. If your code attached listeners to elements in the old body, those elements are gone and nothing re-runs your setup against the new ones. The script tag being present in the new HTML is not the same as the script executing again.

This is why the bug appears only after navigation, and why checking "is the script in the output?" gives a false all-clear.

## What actually happens during a swap

The [documented navigation process](https://docs.astro.build/en/guides/view-transitions/#client-side-navigation-process) has eight steps. The parts that matter for scripts:

1. A link is clicked and the browser history is updated.
2. The router fetches the new page and parses it into a document.
3. During the swap, Astro **diffs head content** and keeps head scripts that also exist on the new page — "which is not the same as re-running them."
4. The entire `<body>` is replaced by the new one.
5. Persistent elements are moved, scroll is restored, and `astro:after-swap` fires.
6. New scripts added by the page are executed, blocking styles load, and `astro:page-load` fires at the end.

The lifecycle gives you five events on `document`, in order:

| Event | When it fires | Typical use |
|---|---|---|
| `astro:before-preparation` | After navigation starts, before content loads | Loading indicator; change navigation direction |
| `astro:after-preparation` | After new content is loaded and parsed | Stop an indicator |
| `astro:before-swap` | Before the new document replaces the old one, during the transition | Inspect or alter the incoming `newDocument`; override the swap |
| `astro:after-swap` | Immediately after replacement, before new DOM renders and scripts run | Restore DOM state, such as a dark-mode class |
| `astro:page-load` | End of navigation, after the page is visible and blocking scripts are loaded | Set up listeners on every navigation |

The docs draw a useful distinction: "before- events allow you to influence and modify actions that are about to take place, and after- events are notifications that a phase is complete." For almost every "my listener is gone" case, the right hook is the last one.

## Fix 1: put listener setup on `astro:page-load`

[`astro:page-load`](https://docs.astro.build/en/guides/view-transitions/#astropage-load) is the default answer. The docs say it fires "both on initial page navigation for a pre-rendered page and on any subsequent navigation, either forwards or backwards," and recommend it "to set up event listeners that would otherwise be lost during navigation."

```js
// src/scripts/enhance.ts — illustrative pattern
function mountCopyButtons() {
  document.querySelectorAll("pre[data-code]").forEach((pre) => {
    if (pre.dataset.enhanced === "true") return;
    pre.dataset.enhanced = "true";
    const button = document.createElement("button");
    button.textContent = "Copy";
    button.addEventListener("click", () =>
      navigator.clipboard.writeText(pre.textContent ?? "")
    );
    pre.append(button);
  });
}

document.addEventListener("astro:page-load", mountCopyButtons);
```

The `data-enhanced` guard matters. The guide notes that inline scripts can re-execute when a visitor returns to a page they have seen before, and that "window is preserved" — so global state set by a script may be created more than once. A guard makes the setup idempotent instead of appending a second button on every visit.

One caveat from the CSDN reports in the SERP: adding an event listener on every `page-load` without a cleanup path can stack listeners if the same element survives. If your setup binds to long-lived elements, track and remove the previous listener before binding the next one. That is a defensive pattern for your own code, not a documented Astro requirement.

This site already uses this hook in three concrete products. [Lemon.js needs a `Refresh()` call](/payments/lemon-squeezy-checkout-astro-static-site/) after a swap, [an AdSense loader needs its own lifecycle check](/monetize/google-adsense-on-astro/), and [a Stripe buy button relies on custom-element upgrades](/payments/stripe-payment-link-astro-static-site/). Those are applications of the rule above, each with its own API.

## Fix 2: `data-astro-rerun`, with its hard limit

[`data-astro-rerun`](https://docs.astro.build/en/guides/view-transitions/#data-astro-rerun) was added in Astro 4.5.0. The docs describe it as forcing "inline scripts to re-execute after every transition," and give this form:

```astro
<script is:inline data-astro-rerun>
  // runs after every transition
</script>
```

The limit is easy to miss: "Adding any attribute to a script also implicitly adds `is:inline`, so this is only available for scripts that are not bundled and processed by Astro." You cannot bolt `data-astro-rerun` onto a normal bundled script and expect it to work. Once it has the attribute it is no longer processed — no TypeScript, no imports resolved by Astro.

Several Chinese-language posts in the SERP report that `data-astro-rerun` worked in `astro dev` but stopped after `astro build`, with one author suspecting a bug in Astro 5.16.6. That is a community observation on one blog, not a documented behaviour, and I have not reproduced it here. Treat it as a reason to verify in a production build, not as a rule. The documented mechanism is enough to predict most failures: if the script was bundled, the attribute is not the fix.

The docs also warn that a script setting global state "will need to take into account that the script might execute more than once," and suggest checking state conditionally. If you use `data-astro-rerun`, write the body as if it will run ten times.

## Fix 3: `is:inline` for scripts you deliberately do not want processed

External scripts on a CDN or in `public/` need `is:inline`. The [scripts guide](https://docs.astro.build/en/guides/client-side-scripts/#include-javascript-files-on-your-page) says Astro skips processing, bundling and optimisation for those, and renders them "exactly as written."

```astro
<script is:inline src="https://cdn.example.com/widget.js"></script>
```

Under view transitions an unprocessed inline script "has the potential to be re-executed during a user's visit to a site if they exist on a page that is visited multiple times." That is a different lifecycle from a bundled module. For a CDN widget that owns its own DOM, this is usually the behaviour you want. For anything that sets a global flag, add the guard from Fix 1.

Do not confuse `is:inline` with `is:global`. The latter is a style directive. A comment thread on a Chinese Q&A site recommends `is:global` for a nav script; that is the CSS scoping directive and is not what makes a script survive a swap.

## Fix 4: `data-astro-reload` when you want a real page load

Sometimes the correct answer is to opt out. [The router control docs](https://docs.astro.build/en/guides/view-transitions/#preventing-client-side-navigation) list `data-astro-reload` on both `<a>` and `<form>`: "This attribute will override any existing `<ClientRouter />` component and instead trigger a browser refresh during navigation."

```html
<form action="/contact" data-astro-reload>
```

This matters more than it looks. The docs state that `<ClientRouter />` "will trigger in-page transitions from `<form>` elements, supporting both `GET` and `POST` requests." A multi-step form, a payment return, or any flow that relies on a fresh document can behave differently than you expect under that router. If the flow needs a clean load, opt out on that element rather than disabling transitions site-wide.

## The case that needs no fix: custom elements

Astro's [custom-element section](https://docs.astro.build/en/guides/client-side-scripts/#web-components-with-custom-elements) explains why some third-party buttons keep working:

> "Although a `<script>` only runs once, the browser will run our custom element's `connectedCallback()` method each time it finds `<astro-heart>` on the page."

A custom element re-connects when the new body is inserted. Its internal setup runs again without your listener code doing anything. This is why a Stripe buy button generally needs no explicit `astro:page-load` rebind — the custom element upgrades each time it appears. Verify it by navigating between two pages in your built site; if the button still works, leave it alone. Adding a redundant rebind to a custom element is a common way to create double listeners.

## When the problem is not the script

Two lookalikes are worth ruling out before you edit lifecycle code.

**A client-side route that 404s on refresh.** If a deep link fails on a full load but works after navigation, the issue is host routing, not script execution. Static hosts need a rewrite rule; that is a separate fix, covered in [client-side routing 404s on Vercel and Netlify](/deploy/client-side-routing-404-vercel-netlify-cloudflare/).

**An asset that 404s after deploy, not a script that stopped.** If the console shows a missing `/_astro/name.hash.webp`, the file is not stale — its emitted path is wrong. That is a build-output problem, not a navigation lifecycle one; the [image path walkthrough](/deploy/astro-images-not-loading-after-deploy/) covers how `base` and public-asset strings diverge from the pipeline.

**An analytics beacon that is missing, not stale.** If a counter works once and never increments, check the served HTML before reaching for `astro:page-load`. [Cloudflare Web Analytics on Astro](/monetize/cloudflare-web-analytics-not-tracking-astro/) can report zero page views because the beacon was never injected, and duplicating a beacon to "fix" navigation is a documented cause of inflated counts. The same distinction applies to [ad scripts on Astro](/monetize/google-adsense-on-astro/): one loader in the shared layout, then a lifecycle check for navigation.

## How to verify it in your own build

Do not infer the fix from the dev server. Run these against the built output and a real browser.

| Layer | Check | Pass condition |
|---|---|---|
| Build | `grep -c "astro:page-load" dist/_astro/*.js` | Your handler is in the bundled output |
| Script processing | Inspect the emitted HTML | Bundled script is a module under `_astro/`; CDN script has `is:inline` and is written as-is |
| First load | Open a deep page directly | Listener works with no prior navigation |
| Navigation | Click two internal links with the handler active | Setup runs once per navigation, not zero and not twice |
| Back button | Navigate back with browser history | Handler still works |
| Form | Submit a form that needs a full load | `data-astro-reload` present if you opted out |
| Browser support | Open in a non-Chromium browser | Fallback behaves as configured (`animate`, `swap` or `none`) |

"Setup runs once per navigation" is the whole test. Zero means the script was bundled and never rebound. Twice means you have a duplicate listener and need the idempotence guard. Both are visible in a console counter and neither is visible in a green build.

## What this article does not claim

It does not claim that `data-astro-rerun` is broken in Astro 5.16.6; that is one developer's report, not a documented behaviour. It does not claim a specific fix works on your site — it describes which fix matches which cause. It does not report measured results from this site's own build. And it does not treat a build-time grep as proof of runtime behaviour.

## What I'd do in your position

1. Reproduce on a built site, not the dev server. If it only fails after a click, it is a lifecycle problem.
2. Find out how the script was processed. Bundled module → Fix 1. Inline that must re-run → Fix 2. CDN → Fix 3.
3. Put listener setup on `astro:page-load` and add an idempotence guard before adding any other hook.
4. Leave custom elements alone unless a navigation test proves they fail.
5. If the flow needs a clean document, add `data-astro-reload` to that link or form.
6. Verify with the build/browser table above, then add a CI check only for the condition you actually observed.

A silent script is not a broken framework. It is a script whose lifecycle ended before the page it was written for arrived. Once you know which of the four fixes matches your case, the change is usually one listener registration — and the same rule explains every "works on first load, breaks after navigation" report you will meet next.
