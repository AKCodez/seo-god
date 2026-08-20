# Baseline — the answer surface: robots, sitemap, head, identity

Goal: verify and repair the layer neither the crawl rows nor the daily loop own — whether search
and AI engines are allowed to fetch the site at all, whether they can discover every page that
matters, and whether each page says what it is in machine-readable form. Fix what lives in the
repo behind the user's own build. Everything else becomes a punch-list item with an exact owner
instruction.

`baseline` is not a phase. It writes no phase state — there is no `phases.baseline` — and the
scheduled `daily` argument never routes here. Run it attended, on demand: after the first audit,
and again whenever robots.txt, the sitemap, a template `<head>`, or the CDN in front of the site
changes.

Everything happens in the USER's project directory — the current working directory. Never edit
anything inside the skill folder.

The honesty rule for this whole file:

> **Retrievability is necessary, never sufficient. Completing every check below makes the site
> fetchable, parseable and attributable. That is not a promise of rankings or AI citations, and no
> summary line in this file is allowed to claim one.**

Discipline is inherited, not restated: `references/audit.md` owns the build gate (its section 2),
the repo-fixable test and the fix loop (section 6), and the punch list (section 7). Every edit
made here runs through those. SKILL.md's hard rules and `references/act.md`'s hard laws outrank
everything below.

## 1. Read state, gate, pick the pages

Read `seo-god.json`. `phases.setup` must be `"done"` — if not, SKILL.md already sent the user to
setup. `build_cmd` follows the audit's rules: if absent, ask once and verify on an untouched tree;
if the user has none, every edit below is reported as **edited, unverified**.

This file does not need the OpenSEO container. If `openseo.status` is `"running"`, crawl rows
(status codes, canonical fields, blocked pages) are evidence for sections 3-5; if it is not, the
live site plus the repo are enough. Never refuse to run because the container is down.

Money pages: the same set the audit used. If none was ever established, ask — one question,
attended — rather than guessing silently.

The shell rule from `references/setup.md` step 5 applies to every command here.

## 2. Retrievability — who may fetch you

Fetch the live file and find its source in the repo:

```
curl -s <site_url>/robots.txt
```

Then locate what emits it (a `robots.txt` in a static/public directory, an `app/robots.*` route, a
plugin config). If live and repo disagree, the live file is what engines read — say so, and treat
the repo as the place the fix goes.

Check, in this order:

1. **Classic search bots.** `Googlebot` and `Bingbot` must not be disallowed from money pages.
   Google's AI features fetch with ordinary Googlebot, and Bing's index feeds several AI
   assistants — blocking either cuts both classic search and AI answers at once.
2. **AI retrieval agents** — the fetchers that ground live AI answers: `OAI-SearchBot` and
   `ChatGPT-User` (ChatGPT search and browsing), `Claude-SearchBot` and `Claude-User` (Claude
   search), `PerplexityBot` and `Perplexity-User`. A site that blocks these cannot be retrieved
   or cited by those engines, and the AI-visibility score has a hard ceiling of zero there no
   matter how good the content is. Report each agent as allowed / blocked / not mentioned (not
   mentioned means allowed).
3. **AI training crawlers** — the user's policy call, never yours: `GPTBot`, `ClaudeBot`, `CCBot`,
   `Google-Extended` (gates Gemini grounding and training; it does not affect Google Search
   rankings), `Applebot-Extended`, `Meta-ExternalAgent`. State the trade in one line each way —
   allowing trades content for possible presence inside future models; blocking protects content
   and costs that presence — then ask, attended, and change nothing until answered. An existing
   `Disallow` the user put there on purpose is treated like a deliberate noindex in the audit:
   never removed silently.
4. **A `Sitemap:` line** pointing at the real sitemap URL (section 3 verifies the target).
5. **Bytespider** (ByteDance) is documented ignoring robots.txt in the wild; if the user wants it
   out, that is server or WAF work — punch list, owner-driven.

**The layer robots.txt cannot show: the WAF/CDN.** Cloudflare has blocked known AI crawlers by
default for new domains since mid-2025, and other CDNs ship similar toggles — a site's robots.txt
can be perfect while the edge 403s every agent above. Evidence to look for: blocked or 403 rows in
the crawl for pages that render fine in a browser, or the user simply knowing they are on
Cloudflare with defaults. The fix is a dashboard setting (on Cloudflare, the AI-crawler / bot
controls), so it is a punch-list item naming the exact agents the user chose to allow in the
previous step. Owner action, never a repo edit, never skipped silently.

**llms.txt, named honestly.** Optional, and oversold elsewhere: no major engine has committed to
reading it, Google is on record that Search does not use it, and crawl-log studies measure
negligible fetches. If the user wants one anyway — the cost is near zero — generate it from real
pages only, and the readout line for it is "published; no confirmed consumer", never
"AI-optimised".

## 3. The sitemap

Locate the live `<site_url>/sitemap.xml` (or the index it points to) and its source in the repo —
a static file or the stack's generator. Verify:

- It exists and returns 200. None and the stack is static → create one in the stack's own
  convention (repo-fixable). None and the pages live in a hosted CMS → punch list.
- robots.txt names it (section 2, check 4).
- Every money page is in it.
- Every URL is canonical in form: the scheme and host of `site_url`, and no URLs that redirect,
  404, or carry noindex. The crawl rows prove each of these when the container is up.
- `lastmod` only where a real date exists. A generator stamping every URL with today's date is
  lying to crawlers — data honesty applies to machine-readable claims exactly as it does to
  readouts. Drop `lastmod` rather than fabricate it.

One optional owner line, offered once and never automated: IndexNow (a self-hosted key file plus a
ping per changed URL) tells Bing-family engines — whose index several AI assistants retrieve
through — about changes quickly. Google does not use it. If the stack has a supported integration
the user can enable it; otherwise punch list, owner-driven. This skill never pings anything
itself.

## 4. The head on money pages — canonical, Open Graph, Twitter

For each money page, from the crawl row when available and always from the template source:

- A self-referencing canonical. The audit's canonical rows own the pathological cases; this check
  owns "missing entirely".
- One `og:title`, one `og:description`, one `og:image` whose URL is absolute and resolves — a
  relative `og:image` is invisible to most scrapers. `twitter:card` alongside.
- Fix in the layout or template once, so every page it renders inherits the fix — the same
  leverage rule the audit applies to titles. Add only what is missing; never rewrite existing
  truthful values. Every value comes from the page's actual content (act.md hard law 1).

## 5. Machine-readable identity — JSON-LD

The entity layer engines and AI assistants use to resolve who the site is. Emit or repair it in
the site's existing mechanism if one exists (a head component, a plugin, front matter — grep
before hand-rolling a new one):

- **Sitewide, once:** `Organization` (or `Person` for a personal site) with `name` — in the one
  spelling `references/ai-visibility.md` item 6.2 enforces — plus `url`, `logo`, and `sameAs`
  listing only profiles that actually exist. And `WebSite` with `name` and `url`.
- **Per page type, only where the type is real:** `Article` with real `datePublished` /
  `dateModified` and the site's real author or organisation; `Product` only with offers and
  prices read from the repo; `BreadcrumbList` where the site has breadcrumbs. Hard law 1 applies
  to markup exactly as to prose: no invented people, credentials, reviews, ratings or dates,
  ever.
- Never mark up anything the page does not visibly say. Do not promise rich results — FAQ rich
  results in particular have been restricted to a narrow set of sites for years, so `FAQPage`
  markup is legal but its benefit is never claimed.
- Validation: the build gate as always, plus one owner line on the punch list — run one money
  page through Google's Rich Results Test and paste the verdict back.

## 6. Page furniture AI answers look for — dated, attributed

On money pages and on any page the daily loop generates: a visible last-updated date that is real
(the repo's own history is acceptable evidence; a date you cannot source is not written), and a
visible author or organisation line exactly as the site states it elsewhere. A fabricated
freshness stamp is the machine-readable version of the zero-fill `references/measure.md` forbids.

## 7. Fix, punt, hand back

Route every finding through the audit's repo-fixable test; make edits in batches through its fix
loop, behind `build_cmd`; failed batches are restored, not shipped. Punts go onto the punch list
exactly as `references/audit.md` section 7 writes it. If anything was edited, append a dated
section to the readout per `references/act.md` section 6's conventions.

Hand back, in order, no embellishment:

- Retrievability: each agent allowed / blocked / not mentioned, and whether any block lives in
  robots.txt (repo) or at the edge (punch list). "Not verified" for anything you could not read.
- Sitemap: present or absent, referenced or not, count of money pages missing from it.
- Head: pages fixed vs punted, per check.
- Identity: what was emitted or repaired, and what awaits the owner's validation line.
- The uncommitted files for review: `git status --short`. This file never commits, like every
  other part of the skill.
- The honesty line, verbatim: **"This makes the site fetchable, parseable and attributable. It
  is not a promise of rankings or AI citations — MEASURE and AI-VISIBILITY are where movement
  shows up, or does not."**

Unattended (`claude -p`) this file makes no edits at all: it reports findings, and the questions
it would have asked (training-crawler policy, deliberate `Disallow` lines) are recorded as open
questions, never answered on the user's behalf.
