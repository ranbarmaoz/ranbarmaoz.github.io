# TASKS.md — Central task list

Rules are in [`AGENTS.md`](AGENTS.md). Claude executes and merges; Ran approves anything published under his name outside GitHub. GPT comments are advisory.

## Goals and KPIs

**Project goal:** when someone searches for "Ran Bar Maoz" or "רן בר מעוז", they find a software engineer and product builder, with real projects as proof.

**Target dates:** core work done by **2027-01-03** (3 weeks). Google results measured until **2027-01-31**, because indexing takes time.

| # | KPI | How measured | Baseline 2026-12-13 | Target | Due |
| --- | --- | --- | --- | --- | --- |
| K1 | Portfolio or GitHub in the top 3 Google results for "Ran Bar Maoz" | Manual search, logged-out browser | Not found | Top 3 | 2027-01-31 |
| K2 | Same for "רן בר מעוז" | Manual search | Not found | Top 3 | 2027-01-31 |
| K3 | Site pages indexed by Google | Search Console → Pages | 0 / 5 | 5 / 5 | 2027-01-10 |
| K4 | Search impressions for name queries | Search Console → Performance | 0 | > 0 and rising | 2027-01-31 |
| K5 | Public project repos with a full README, About, topics and website link | Repo audit (T-05) | 2 / 4 | 4 / 4 | 2026-12-27 |
| K6 | Exposed secrets in current code of public repos | Secret scan (T-04, T-05) | 1 (Google Maps key) | 0 (old Maps key in MyTzadik history is a known risk: owner unreachable) | 2026-12-20 |
| K7 | Projects with a page plus a live demo or public code | Site check | 3 / 4 (TipatMazal code not public) | 4 / 4 | 2027-01-03 |
| K8 | LinkedIn aligned with the site (headline, About, Projects, links) | Checklist (T-09) | No | Yes | 2026-12-27 |
| K9 | Technical articles published | Links (T-10) | 0 | 2 | 2027-01-03 |
| K10 | Daily runs that produce real progress (a PR or a concrete finding) | Daily email | — | ≥ 90% | ongoing |

The daily email to Ran includes this table with current values, completed and remaining tasks, and what is needed from Ran.

## Tasks

| ID | Task | Owner | Reviewer | Priority | Status | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Set up coordination: `AGENTS.md`, `TASKS.md`, daily schedule | Claude | Ran | P0 | done | PR #1, daily scheduled run |
| T-02 | Google Search Console: verification file, sitemap, request indexing | Claude | Ran | P0 | done | Property verified, sitemap submitted, indexing requested for all 5 pages on 2026-12-13. Results tracked in K3/K4. |
| T-03 | Technical SEO for the site: titles, descriptions, structured data, internal links | Claude | Ran | P1 | done | 2026-12-13: Open Graph and Twitter tags with a 1200x630 social card on every page; SoftwareApplication and BreadcrumbList JSON-LD on project pages linked to the homepage Person (@id); sitemap with lastmod. |
| T-04 | Google Maps API key in MyTzadik: move out of source code | Claude | Ran | P0 | done | Key moved to env var (MyTzadikClientWeb PR #1). Old key is not in Ran's Google Cloud projects; belongs to the project partner. 2026-12-15: Ran has no contact with the partner, so the key cannot be revoked from our side. Current code is clean; the key stays in git history only (rewriting history would not help, since the key has been public). Treated as a known, accepted risk outside our control. |
| T-05 | Audit all public repositories (quality, secrets, READMEs, About fields) | Claude | Ran | P1 | in progress | 2026-12-13: fixed 2 broken project links (profile README, MyTzadik README); About description, website and topics set for TipatMazal, MindDrop-Android, MyTzadikClientWeb. 2026-12-14: campus.gov.il link checked (200, page title "רן בר מעוז · מרצה"); site repo README rewritten (PR #14). New findings needing Ran (the daily run cannot change repo settings): MyTzadikClientWeb website field is `ahttps://...` (typo, broken link); `ranbarmaoz.github.io` repo has no website field and no topics. 2026-12-15: re-tried the MyTzadikClientWeb website fix through the API: refused ("Repository settings writes are not permitted"), so it needs Ran in the repo's About settings. Secret scan of the site, profile and MyTzadik repos: current code clean; the old Maps key is still in MyTzadik git history until its owner deletes it. MindDrop-Android is not attached to the daily run, so it was not scanned. 2026-12-15: Ran fixed the MyTzadikClientWeb website field; checked via API (`https://ranbarmaoz.github.io/projects/mytzadik.html`, HTTP 200). Ran also set website and topics for the `ranbarmaoz.github.io` repo (API check: `https://ranbarmaoz.github.io/`; android, portfolio, react, software-engineering). License decision (Ran, 2026-12-15): no open-source license; others may not use the code without permission. Remaining: add a short "All rights reserved, use only with permission" note to the MindDrop-Android README once that repo is attached to the daily run. |
| T-06 | Publish TipatMazal source as a public repository | Claude | Ran | P1 | done | Public since 2026-12-13 with Ran's approval: full-history secret scan clean, tsc clean, 6/6 test suites, build passes. https://github.com/ranbarmaoz/TipatMazal |
| T-07 | Decide what to do with the old `my_repo` | Ran | Claude | P1 | done | Made private on 2026-12-13 (Ran approved). |
| T-08 | Visual upgrade of the portfolio site, with screenshots | Claude | Ran | P1 | done | PR #3, #7, #8. 2026-12-14 visual check, all 5 pages at 375px and 1366px (Playwright): no horizontal overflow, all images load and have alt text, no console or 404 errors, one h1 per page; Hebrew section renders RTL correctly (one line-break fix in PR #14). |
| T-09 | LinkedIn profile upgrade | Claude | Ran | P1 | done | Headline, About, Projects (4), skills (4 added), Featured link to the portfolio with social card - 2026-12-13. |
| T-10 | Technical articles (one per project) | Claude | Ran | P2 | todo | |
| T-12 | LinkedIn: add ClassRadar to the Experience section | Claude | Ran | P1 | in review | The Magshimim role description on LinkedIn already describes ClassRadar ("Conceived, created, and currently manage ClassRadar..."). Waiting for Ran: is that enough, or a separate entry? |
| T-13 | Polish the three Hebrew articles, then translate to English | Claude | Ran | P1 | blocked | Drafts: https://claude.ai/artifact/99boFB1TNv578sw11XZJZx. 2026-12-14: the draft has 6 `[להשלים]` gaps only Ran can fill (a student's name and story, where he records personal details, another student example, an industry guest, a parents' evening). The draft itself says translation starts after Ran approves the Hebrew. **Needs from Ran:** fill the gaps in the doc (or tell Claude to drop them) and approve the Hebrew. Fallback: Claude rewrites the gaps out and sends a version without them. |
| T-14 | Viral launch plan for the post: honest research, English vs Hebrew, audience and keywords, LinkedIn paid promotion costs | Claude | Ran | P1 | in review | Research and plan: https://claude.ai/artifact/CuMk2Zc75j177zAwAkohbs (2026-12-13). Waiting for Ran. |
| T-15 | Rework the MindDrop launch video: smooth images, close-up how-to, unique value vs an alarm clock, beta-group call to action | Claude | Ran | P0 | on hold | Put aside by Ran on 2026-12-13. |
| T-11 | Full portfolio review | Claude | Ran | P2 | in progress | 2026-12-14 (PR #14): homepage meta and social description now lead with "software engineer and product builder" (the project goal) instead of lecturer; each project page description names "Ran Bar Maoz (רן בר מעוז)" to tie the projects to the name in search; site README rewritten with project table; sitemap lastmod. 2026-12-15: GPT's PR #3 notes checked (only a minor lazy-loading note, no action needed). MyTzadik page rewritten from the repo's real features (map, closest site, search, multi-stop routes, Tehilim reader, AI assistant, accounts), with an engineering, user-feedback and security section; homepage card and meta/JSON-LD descriptions updated; checked at 375px and 1366px (no overflow, 1 h1, valid JSON-LD, no console or 404 errors). Profile README MyTzadik section aligned (ranbarmaoz PR #2). All profile README links checked (200; GitHub/LinkedIn block bots). Next: the same depth for ClassRadar and MindDrop pages. |

## Details

### T-01 — Coordination infrastructure
Create `AGENTS.md`, `TASKS.md` and a daily scheduled run for Claude with a daily progress email to Ran.

### T-02 — Google Search Console
Ran adds the property `https://ranbarmaoz.github.io/` in Search Console and picks the *HTML file* verification method. Claude commits the verification file and updates the deploy workflow to publish it. Ran then submits `sitemap.xml` and requests indexing for the homepage and the four project pages. **Needs from Ran:** the verification file name. **Done when:** the property is verified and the sitemap shows "Success".

### T-03 — Technical SEO
Unique `<title>`, description and canonical tags for each page, `Person` and project structured data, links from every project page back to the homepage and GitHub, and an up-to-date `sitemap.xml`. Do together with T-08.

### T-04 — Google Maps key
`src/Components/MapComponent.js` in `MyTzadikClientWeb` contains a hard-coded Google Maps API key. Claude moves it to an environment variable and updates `.env.example`. **Needs from Ran:** in Google Cloud Console, restrict the key to the app's domains (HTTP referrers) and to the Maps APIs, or rotate it. The old key stays in git history, so restricting or rotating it is required.

### T-05 — Repository audit
For each public repository: secret scan, README quality, About description, topics and website link, license, and anything that hurts the professional image. Output: one issue or PR per finding.

### T-06 — TipatMazal source
**Blocked:** the TipatMazal repository is not connected yet. **Needs from Ran:** create or select the repository and add it to the Claude GitHub App. Claude then prepares a public version without keys or private data.

### T-07 — `my_repo`
A 2018 learning exercise (unsafe `gets()`, placeholder README, garbled Hebrew file). Recommended: make it private or delete it. **Ran decides; no agent deletes it.**

### T-08 — Visual upgrade and screenshots
**Needs from Ran:** the 11 screenshots, attached in the Claude chat. Use the 11 existing screenshots from MindDrop, TipatMazal and ClassRadar. Skip MyTzadik for now. ClassRadar screenshots need a privacy check (no student or staff names or data) and Ran's written permission before publication.

### T-09 — LinkedIn
Claude drafts the texts and, after Ran approves each one, updates the profile in Ran's browser. Headline, About and Projects aligned with the site: "Software Engineer & Product Builder" first, with education and teaching second. Link to the portfolio and GitHub.

### T-10 — Technical articles
One article per project about real engineering decisions. Published on LinkedIn or dev.to and linked from the site.

### T-11 — Portfolio review
After T-03 and T-08, Claude reviews the whole site and both READMEs, also against any GPT suggestions, and fixes findings.
