# Astro implementation notes

## Pick the rendering

| Content | Use |
| --- | --- |
| Landing, docs, blog, pricing, legal | Static HTML (the default) |
| Interactive widget | Client island, lazy directive |
| One personalized block on a static page | Server island (`server:defer`) |
| A route that needs request data | On-demand route plus an adapter |

Route caching is stable in current Astro; check the docs for the installed major
before relying on `cache` or `routeRules`.

## Content and metadata

- Define collection schemas in the content config; use a loader for local or
  remote content instead of crawling files by hand.
- Import local images and render them with Astro's image components.
- Build canonical URLs from the `site` setting.
- Give each page a title, description, canonical, social tags, `lang` and one `h1`.

## Scripts

- Package imports work in normal `<script>` tags, which Astro bundles. A script
  with `is:inline` is left alone and cannot import packages.

## Forms

Keep a simple contact form static-first: validate on the server again, rate
limit, ask for consent, show pending and error states, and let it submit without
JavaScript when you can.

## Verify

1. `astro check` and the production build.
2. List the emitted routes and assets.
3. Use the project's browser test tool for navigation, forms, breakpoints, focus
   order and reduced motion.
4. Check title, canonical, Open Graph, sitemap, robots and the 404 page.

### When changing link previews

Test the built HTML and the image a crawler fetches. For each locale,
resolve the advertised image URL, check the response type and decode the
dimensions. Compare them with the declared size. Where several metadata
formats describe the same image, check they agree. Inspect the longest
headline at chat size. A correct PNG can still have unreadable text.
Distinguish stale markup, cached image bytes and an old preview saved by
the messaging service before changing URLs.

### When scroll position drives motion

Check the production build. Compare fine scroll increments with a single
wheel step that crosses the whole effect. Sample the rendered positions
between input and rest, then reverse direction before it settles. A scripted
sequence of small steps can hide a jump. If continuity matters, let the
object catch up to the latest target while leaving page scrolling native.
Verify both endpoints after a resize or font load, and check the page with
reduced motion and scripting disabled.
