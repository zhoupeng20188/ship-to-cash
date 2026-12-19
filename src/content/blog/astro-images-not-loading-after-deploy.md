---
title: "Astro Images Work Locally but 404 in Production: 7 Fixes"
description: "Astro images load in dev but 404 after deploy. Here's the build-path mechanism, Vercel and Cloudflare fixes, and a verification table that catches it."
pubDate: 2026-12-15
category: deploy
difficulty: intermediate
author: "Peng Zhou"
image: /og-astro-images-not-loading-after-deploy.jpg
faq:
  - question: "Why do my Astro images work in dev but 404 after deploy?"
    answer: "The dev server transforms images on request from source files. A production build resolves and optimizes them ahead of time into hashed files under dist/_astro/. If the deployed HTML points at a path that does not match where those files landed, you get a 404 even though the same code worked locally."
  - question: "Does Astro add the base path to image URLs automatically?"
    answer: "For images emitted through the Image component or getImage().src, yes: with base set to /blog/, a local build renders /blog/_astro/<name>.<hash>.webp. For an image in public/ referenced as a literal string such as /cover.jpg, no: the string is copied as written, so it still points at the domain root and breaks on a subpath deploy."
  - question: "Do I need imageService: true on Vercel?"
    answer: "It depends on your output mode. A high-voted Stack Overflow answer fixes locally-working, Vercel-broken astro:assets images with adapter: vercel({ imageService: true }) plus output: 'server'. For a fully static build, images are optimized at build time and the endpoint is not involved. Check your output mode before copying that config."
  - question: "Do I need to enable image resizing on Cloudflare?"
    answer: "Only if you use imageService: 'cloudflare'. An adapter issue reports 404 links from that service, and a maintainer's reply asks whether image resizing is enabled in the Cloudflare zone. If you do not want to enable it, use imageService: 'passthrough' and let the build emit optimized files instead."
  - question: "Why is my og:image meta tag empty?"
    answer: "getImage() is asynchronous in Astro 5. In a local build I confirmed that calling it without await produces an empty content attribute on the meta tag. Await getImage(), then use the resolved .src. An empty og:image is different from a 404 and will not show up in a link-checker."
  - question: "Should I put images in src/ or public/?"
    answer: "Put images you want Astro to optimize in src/ and import them, or load them through a content-collection image field. Put files that must keep an exact name and path in public/. The two are not interchangeable: only the first gets hashed and optimized."
  - question: "Can I use a relative path for a public/ image?"
    answer: "Reference public/ files with an absolute path from the site root, then let your deployment platform or base setting supply the prefix. A hand-written relative path can resolve correctly in dev and incorrectly on a subpath deploy, which is one reason the same markup behaves differently in production."
  - question: "What is the fastest way to confirm an image path is wrong?"
    answer: "Open the built HTML in dist/, copy the exact src value, and request it against your deployed domain with curl -I. A 200 with the right content type means the path is fine. A 404 means either the file was never emitted or the URL prefix is wrong. Then compare that path with the file's real location in dist/."
---

Your images are sharp in `astro dev`. You build, deploy, open the live page — and every `<Image />` is a broken-image icon. The console shows 404s for files with names you have never seen, something like `/_astro/sample.BuxhAcim_Z1RLTbv.webp`. Nothing in the build log is red.

That combination — correct in dev, 404 in production, hashed filenames — means you are looking at a path problem, not a broken component. The image exists. Your HTML is asking for it in the wrong place, or the file was never written where you think it was.

> Note on evidence: the path and hash values below come from a local lab I ran on **Astro 5.18.2** with `sharp`, `site: https://example.com`, static output, and a 64 kB JPEG. I built twice, once with `base: '/'` and once with `base: '/blog/'`, then read the emitted `dist/index.html` and the files on disk. The source and a reproducible verifier are in the [`astro-image-path-lab`](https://github.com/zhoupeng20188/shiptocash-verification-labs/tree/c3148af0775be2e32f6ceb2dac0b13b120112caf/astro-image-path-lab) project of the `shiptocash-verification-labs` repository. Platform-specific config for Vercel and Cloudflare is documented from their docs and linked issues, not from a live deploy on those platforms. I have kept the two kinds of claim separate.

## The mental model: dev transforms, build emits

In dev, Astro serves your source images through a transform endpoint. It can find `src/assets/sample.jpg` because that file is right there in your project. The URL in the browser is a development artifact.

In a production build, `astro:assets` resolves every image at build time, runs it through an image service, writes an optimized copy into `dist/_astro/`, and replaces your component with a plain `<img>` tag pointing at that output. There is no runtime lookup of your source tree. If the path in the emitted HTML and the location of the emitted file disagree, the browser gets a 404 and there is nothing left to "fix" at runtime.

This is why a green build proves so little. The build succeeded; it just wrote the file to a different URL than the one it advertised.

## What the lab actually produced

Same source file, two `base` settings. These are the values read out of the built HTML:

| Referenced as | `base: '/'` | `base: '/blog/'` |
|---|---|---|
| `<Image src={import} />` | `/_astro/sample.BuxhAcim_Z1RLTbv.webp` | `/blog/_astro/sample.BuxhAcim_24jMWG.webp` |
| `await getImage().src` in `og:image` | `/_astro/sample.BuxhAcim_Z1RLTbv.webp` | `/blog/_astro/sample.BuxhAcim_24jMWG.webp` |
| `public/public-sample.jpg` as a string | `/public-sample.jpg` | `/public-sample.jpg` |

Three things follow from this table.

First, Astro **does** prepend `base` to images that go through the assets pipeline. You do not add it yourself. If you do, you will get `/blog/blog/_astro/...`.

Second, the hash is not stable across configurations. The same JPEG produced `Z1RLTbv` under one `base` and `24jMWG` under the other. Never hardcode a hashed image URL, and never copy one from a build made with different settings.

Third — and this is the one that catches people — a file in `public/` referenced as a literal string **keeps its path exactly as written**. `base` did nothing to it. On a site deployed at `https://example.com/blog/`, that `src="/public-sample.jpg"` still resolves to `https://example.com/public-sample.jpg`, which is outside the site root. It works in dev, it works on a root deploy, and it 404s the moment you move the site to a subdirectory.

## Fix 1: tell the two image locations apart

The most common wrong turn is treating `public/` and `src/` as the same folder with different names.

Put an image in `src/assets/` and import it when you want Astro to optimize, resize, and hash it:

```astro
---
import { Image } from 'astro:assets';
import cover from '../assets/sample.jpg';
---
<Image src={cover} alt="Cover" width={640} />
```

Put a file in `public/` only when it must keep its exact name and URL — a favicon, an `og` fallback, a downloadable PDF. Reference it from the root, and be aware that `base` will not be applied for you:

```astro
<img src="/downloads/price-list.pdf" alt="Price list" />
```

If you are deploying under a subpath and you need that public file to work, include the prefix in the reference yourself, or move the image into `src/` and let the assets pipeline handle it. Do not assume the framework will paper over the difference.

For a fuller treatment of how a path that works in dev fails on a static host, see [client-side routing 404s on Vercel, Netlify and Cloudflare](/deploy/client-side-routing-404-vercel-netlify-cloudflare/). The routing case is about document requests; this one is about asset requests, but the diagnostic habit is the same — compare the requested URL with the file that was actually emitted.

## Fix 2: check `base` before you touch the image code

If your whole site lives under a subdirectory — GitHub Pages project sites, a docs section, an app mounted at `/app/` — set `base` in `astro.config.mjs`:

```js
export default defineConfig({
  site: 'https://example.com',
  base: '/blog/',
});
```

With that set, `<Image>` and `getImage()` emit prefixed paths automatically, as the lab table shows. What you must audit is the set of URLs Astro does **not** touch: literal `src` strings for public assets, links inside Markdown content, and absolute URLs you wrote by hand.

The failure is easy to misread. You see `/_astro/name.hash.webp` in the 404 log, conclude the assets pipeline is broken, and start changing image settings. But the real request was `/blog/_astro/name.hash.webp` and the platform stripped the prefix — or the opposite, the request had no prefix while the site was mounted under one. Read the full path, not the filename.

## Fix 3: match `imageService` to your output mode on Vercel

A widely-referenced [Stack Overflow thread](https://stackoverflow.com/questions/76588673/astrojs-image-works-locally-but-not-on-vercel/) records images working in dev and failing on Vercel, with `/_image?...` URLs returning errors. The accepted fix in that thread is to enable the image service in the adapter:

```js
import vercel from '@astrojs/vercel/serverless';

export default defineConfig({
  output: 'server',
  adapter: vercel({ imageService: true }),
});
```

That config is for on-demand rendering, where images are transformed at request time through an endpoint. It is not a universal switch. If your site is a static build — `output: 'static'`, which is Astro's default and what this site uses — the images are already optimized during `astro build` and there is no `/_image` endpoint to enable. Adding a server adapter to a static site to "fix" a 404 just changes the failure mode.

Before you copy the snippet, answer one question: does your build output contain a `dist/_astro/*.webp` file for the image in question? If yes, your problem is the path, not the service. The Vercel adapter's [image service documentation](https://docs.astro.build/en/guides/integrations-guide/vercel/#imageservice) states that it supports static and serverless output, so check which one you are actually running.

Related build-time failures — where the deploy never produces an usable bundle at all — are covered in [Vercel build failed: 5 causes matched to your error log](/deploy/vercel-build-failed/). If the deploy itself is green and only images are missing, that article is the wrong tool.

## Fix 4: on Cloudflare, know which image service you asked for

The [`@astrojs/cloudflare` adapter](https://docs.astro.build/en/guides/integrations-guide/cloudflare/) can be configured with different image services, and they have different prerequisites.

With `imageService: 'cloudflare'`, image URLs are rewritten to Cloudflare's image-resizing path. An [adapter issue](https://github.com/withastro/adapters/issues/161) reports links that 404 after deployment; a maintainer's reply asks whether image resizing is enabled for the zone, and points out that the reported site worked with `imageService: 'passthrough'`. In other words, the config was valid but the platform feature behind it was off.

A second [issue](https://github.com/withastro/adapters/issues/164) is about images in `public/` referenced with relative paths. The maintainer's answer is direct: that behaviour is intentional and documented, because `public/` files are neither ESM imports nor remote-image URLs. The suggested workaround is an absolute full URL.

So the decision tree on Cloudflare is short:

- Want Astro to emit optimized files at build time and serve them as static assets? Use `passthrough` (or stay on static output) and check `dist/_astro/`.
- Want Cloudflare to resize images at the edge? Use `'cloudflare'` and confirm image resizing is enabled in the zone first.
- Referencing a file in `public/`? Use an absolute URL, and account for your `base` yourself.

Do not read these two issues as "the adapter is broken." Both were closed with an explanation of expected behaviour. They are useful because they show exactly which assumption was wrong in each case.

Environment variables on Cloudflare have their own separate failure mode — a config value present in dev and absent in the deployed worker. That is a different kind of "works locally, breaks in production" and is covered in [Cloudflare Pages environment variables not working](/deploy/cloudflare-pages-environment-variables-not-working/).

## Fix 5: `og:image` has two distinct failure modes

Social preview images are where path bugs hide longest, because nothing on the page looks broken.

The first mode is an empty tag. `getImage()` is asynchronous in Astro 5. In the lab, calling it without `await` produced this in the built HTML:

```html
<meta property="og:image">
```

No `content` attribute at all. A link checker will not flag it, and the page still renders. The fix is one keyword:

```astro
---
import { getImage } from 'astro:assets';
import cover from '../assets/sample.jpg';
const og = await getImage({ src: cover, width: 1200 });
---
<meta property="og:image" content={og.src} />
```

With `base: '/blog/'`, that resolved to `/blog/_astro/sample.<hash>.webp` in the lab. Note that `og:image` is usually expected to be an absolute URL by social scrapers. If your `site` is configured, prefer constructing the full URL from `Astro.site` and the returned `.src` rather than shipping a root-relative path.

The second mode is a 404 on a URL that was once valid. One [developer blog](https://zengliangyi.com/blog/astro-cloudflare-compile-webp-images) describes a Cloudflare `compile` mode build that deletes the untransformed original `image.src` from `dist/client/_astro/` at the end of the build, leaving `og:image` and sitemap entries pointing at a file that no longer exists. Their fix is to call `getImage()` on the cover in the layout so the transformed variant is registered in the static compile queue, and to stop comparing `ogImageAlt` against the raw `image?.src`.

That is a single author's report, not documentation, and I did not reproduce Cloudflare's compile mode in this lab. Treat it as a thing to check if your symptom is specifically "the OG URL 404s while the visible images on the page load fine." The general principle is sound and matches what the lab did show: only registered, emitted files survive into `dist/`.

## Fix 6: content-collection covers need the image field

If your cover path comes from frontmatter, a plain string is just a string. Astro has an `image()` schema helper for content collections that resolves the path relative to the content entry and gives you an image object you can pass to `<Image />` or `getImage()`.

Without it, a value like `../../assets/sample.jpg` is resolved relative to whatever component happens to render it. That works in dev when your file layout is stable and breaks in a build where the content entry and the page component sit at different depths. With it, resolution happens at content-load time against a known base.

I could not exercise the `image()` helper in this lab because the helper did not resolve through the lab's symlinked dependencies; that is a limitation of the test setup, not a finding about Astro. Check the [content collections image documentation](https://docs.astro.build/en/guides/images/#images-in-content-collections) for the current import path and schema shape for your version, then verify with a build rather than trusting the dev server.

## Fix 7: a verification table that catches this before deploy

The whole class of bug is visible in the built HTML. You do not need to guess.

| Layer | Command or check | Pass condition |
|---|---|---|
| Build output | `ls dist/_astro/` | An optimized file exists for each imported image |
| Referenced URL | Read `dist/**/*.html`, copy an image `src` | Path matches where the file actually sits in `dist/` |
| Prefix | Compare `base` in config with the emitted path | Prefixed once for pipeline images; prefix added by you for public strings |
| OG tag | Inspect `<meta property="og:image">` | `content` is present and is an absolute URL |
| Deployed file | `curl -I https://your.domain/<emitted path>` | 200 and an image content type |
| Subpath | Repeat the curl with the site mounted at its real path | No double prefix, no missing prefix |
| Cache | Hard-refresh in a clean browser profile | Old hashed URL is not being served from cache |

Two rows deserve emphasis. The `curl -I` row is the only one that tests the deployed reality; everything before it tests your build. And the cache row matters because hashed filenames are designed to be cached forever — after a config change, a browser holding an old HTML document will request an old hash that genuinely no longer exists. That looks exactly like a broken deploy until you test in a clean profile.

For the related case where the document itself fails to load on refresh rather than an asset, see [the view-transitions script lifecycle guide](/monetize/astro-view-transitions-script-not-running/). Both problems are "works on first load, breaks in a specific navigation or deployment state," and both are diagnosed by reading the built artifact instead of the source.

## What this article does not claim

It does not claim that `imageService: true` fixes every Vercel image problem; that config belongs to on-demand rendering. It does not claim Cloudflare image resizing is enabled on any account — you must check your own zone. It does not report a live deploy to either platform; the measured paths come from local builds on Astro 5.18.2. It does not treat a build-time `ls` as proof of runtime behaviour, and it does not present the Cloudflare compile-mode report as documented fact.

Image URLs also change between Astro releases. Re-run the lab table against your own version and config before hardcoding any path.

## What I'd do in your position

1. Open `dist/_astro/` and confirm the optimized file exists. If it does not, the problem is the import or the image field, not the path.
2. Copy the exact `src` from the built HTML and compare it with the file's real location in `dist/`. Read the whole path, including any `base` prefix.
3. If the file is in `public/`, accept that you own the URL. Add the prefix yourself or move the image into `src/`.
4. Check `output` mode before adding an adapter option. Static builds do not use a runtime image endpoint.
5. On Cloudflare, confirm which image service you selected and whether its platform prerequisite is enabled.
6. Await `getImage()` and make `og:image` absolute.
7. Request the emitted path with `curl -I` against the real domain, in a clean browser profile.

A broken image after deploy is rarely a broken image. It is a valid file at an invalid address, and the built HTML tells you both addresses if you look at it. The same "check what the build actually emitted" habit applies to redirect files: on Cloudflare Workers, [a `_redirects` file can copy cleanly and still lose rules by line order](/deploy/cloudflare-workers-redirects-not-working/) without any build error.
