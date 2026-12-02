# Premium Services page: influenceboard.com/premium-services

The page Influence Board's CEO sends to technology companies that may be a fit for
Premium Services. Its job is to say what the service is, who it's for, and how to ask
to be considered, at a high level. The detail lives in a conversation, not on the page.

**Live:** link only (hidden from search and kept out of the site menu)
**Shipped:** December 2, 2026

---

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The canonical page. Full standalone document, with `PASTE-INTO-WORDPRESS` markers around the fragment that goes into the CMS. |
| `README.md` | This file. |

---

## How it deploys

A **new page** with the slug `premium-services`, Full-Width Content layout, and a
**single Custom HTML block**. No PHP, no plugin changes. Theme integration is CSS inside
the file. The page keeps the site header and nav and hides only the theme's page-title
banner. It is set to noindex and isn't in the site menu; prospects reach it from a
direct link.

Only the fragment **between the `PASTE-INTO-WORDPRESS` markers** goes into the CMS.

The page title, description, noindex setting and social share image live in the SEO
plugin, not in this file. The `<title>`, meta description and robots tag in the file's
`<head>` are for standalone preview only.

### Two things that will bite you

Built on the proSapient page shell, so it carries the same rules:

**Keep the theme header's clearance.** Never zero `margin-top` on `.site-inner`. The
fixed header needs it.

**Clip, don't hide, the wrapper's sideways overflow.** The wrapper uses
`overflow-x: clip`, with `hidden` only as the fallback for older browsers.

The page has no inline scripts. If one is ever added, keep ampersands out of it:
WordPress's content filter rewrites `&` inside anything it reads as an HTML tag.

---

## Build notes

**Sections:** hero (white) with a "Who it's for" card; "What sets it apart" (light gray,
three cards in the homepage card style); client quotes on a navy band; a short white
close.

**Hero.** Eyebrow "Premium Services," then the headline "For a special category of
technology companies, we provide a unique service," with the lead phrase in tangerine.

**Calls to action.** Both "Request to be considered" buttons open a 30-minute call with
the CEO.

**Quotes.** Two client quotes, attributed by role and company type only.

**No scripts, no images.** Fonts load from Google Fonts. Line breaks were checked for
widows at 1280, 1024, 768 and 390px wide.

---

## Rolling back

This is a new page with nothing to restore. To take it down, switch the page to Draft
in WordPress.
