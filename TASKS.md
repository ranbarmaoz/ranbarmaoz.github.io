# TASKS.md — Central task list

Rules are in [`AGENTS.md`](AGENTS.md). Claude executes and merges; Ran approves anything published under his name outside GitHub. GPT comments are advisory.

## Goals and KPIs

**Project goal (updated 2026-12-15, Ran's master brief): Closed source, public product, strong personal brand.** Source code of Ran's own products lives in private repos; the products themselves stay public and working; the portfolio, Google and LinkedIn present Ran as a product builder and technology educator. Original goal: when someone searches for "Ran Bar Maoz" or "רן בר מעוז", they find a software engineer and product builder, with real projects as proof.

**Target dates:** core work done by **2027-01-03** (3 weeks). Google results measured until **2027-01-31**, because indexing takes time.

| # | KPI | How measured | Baseline 2026-12-13 | Target | Due |
| --- | --- | --- | --- | --- | --- |
| K1 | Portfolio or GitHub in the top 3 Google results for "Ran Bar Maoz" | Manual search, logged-out browser | Not found | Top 3 | 2027-01-31 |
| K2 | Same for "רן בר מעוז" | Manual search | Not found | Top 3 | 2027-01-31 |
| K3 | Site pages indexed by Google | Search Console → Pages | 0 / 5 | all sitemap pages (6 since Damari was added 2026-12-15) | 2027-01-10 |
| K4 | Search impressions for name queries | Search Console → Performance | 0 | > 0 and rising | 2027-01-31 |
| K5 | Project repos with a full README, About, topics and website link (public or private) | Repo audit (T-05) | 2 / 4 | 4 / 4 | 2026-12-27 |
| K6 | Exposed secrets in current code of public repos | Secret scan (T-04, T-05) | 1 (Google Maps key) | 0 (old Maps key in MyTzadik history is a known risk: owner unreachable) | 2026-12-20 |
| K7 | Public products that work logged-out (site, download or app), linked from the portfolio | Site check | 3 / 4 (ClassRadar is internal) | all public products | 2027-01-03 |
| K8 | LinkedIn aligned with the site (headline, About, Projects, links) | Checklist (T-09) | No | Yes | 2026-12-27 |
| K9 | Technical articles published | Links (T-10) | 0 | 2 | 2027-01-03 |
| K11 | Ran's own product source repos that are private | Logged-out check (raw.githubusercontent 404) | TipatMazal, MindDrop private; MyTzadik is a public fork of a public team repo | 100% of what Ran owns, within rights | 2027-01-03 |
| K12 | Base44 products exported to private GitHub repos | Repo check | 5 / 5 (2026-12-15) | 4 / 4 | 2027-01-03 |
| K13 | Lighthouse (mobile) on the 5 site pages: Performance ≥90, Accessibility ≥95, SEO ≥95 | Lighthouse 12.2.1 | 2026-12-15: Perf 99-100, A11y 100, SEO 100, Best practices 96 | met | ongoing |
| K10 | Daily runs that produce real progress (a PR or a concrete finding) | Daily email | — | ≥ 90% | ongoing |

The daily email to Ran includes this table with current values, completed and remaining tasks, and what is needed from Ran.

## Tasks

| ID | Task | Owner | Reviewer | Priority | Status | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Set up coordination: `AGENTS.md`, `TASKS.md`, daily schedule | Claude | Ran | P0 | done | PR #1, daily scheduled run |
| T-02 | Google Search Console: verification file, sitemap, request indexing | Claude | Ran | P0 | done | Property verified, sitemap submitted, indexing requested for all 5 pages on 2026-12-13. Results tracked in K3/K4. |
| T-03 | Technical SEO for the site: titles, descriptions, structured data, internal links | Claude | Ran | P1 | done | 2026-12-13: Open Graph and Twitter tags with a 1200x630 social card on every page; SoftwareApplication and BreadcrumbList JSON-LD on project pages linked to the homepage Person (@id); sitemap with lastmod. |
| T-04 | Google Maps API key in MyTzadik: move out of source code | Claude | Ran | P0 | done | Key moved to env var (MyTzadikClientWeb PR #1). Old key is not in Ran's Google Cloud projects; belongs to the project partner. 2026-12-15: Ran has no contact with the partner, so the key cannot be revoked from our side. Current code is clean; the key stays in git history only (rewriting history would not help, since the key has been public). Treated as a known, accepted risk outside our control. |
| T-05 | Audit all public repositories (quality, secrets, READMEs, About fields) | Claude | Ran | P1 | done | 2026-12-13/14/15: see earlier evidence in git history of this file (broken links fixed, About fields, secret scans, MyTzadik website fixed by Ran). 2026-12-15 afternoon: MindDrop-Android README now says "All rights reserved, no reuse without written permission" and docs no longer call the repo public (MindDrop-Android PR #5). |
| T-06 | Publish TipatMazal source as a public repository | Claude | Ran | P1 | superseded | Was public on 2026-12-13; Ran made it private again under the closed-source goal (raw README 404 logged-out, 2026-12-15). See T-18. |
| T-07 | Decide what to do with the old `my_repo` | Ran | Claude | P1 | done | Made private on 2026-12-13 (Ran approved). |
| T-08 | Visual upgrade of the portfolio site, with screenshots | Claude | Ran | P1 | done | PR #3, #7, #8. 2026-12-14 visual check, all 5 pages at 375px and 1366px (Playwright): no horizontal overflow, all images load and have alt text, no console or 404 errors, one h1 per page; Hebrew section renders RTL correctly (one line-break fix in PR #14). |
| T-09 | LinkedIn profile upgrade | Claude | Ran | P1 | done | Headline, About, Projects (4), skills (4 added), Featured link to the portfolio with social card - 2026-12-13. |
| T-10 | Technical articles (one per project) | Claude | Ran | P2 | todo | |
| T-12 | LinkedIn: add ClassRadar to the Experience section | Claude | Ran | P1 | in review | The Magshimim role description on LinkedIn already describes ClassRadar ("Conceived, created, and currently manage ClassRadar..."). Waiting for Ran: is that enough, or a separate entry? |
| T-13 | Polish the three Hebrew articles, then translate to English | Claude | Ran | P1 | blocked | Drafts: https://claude.ai/artifact/99boFB1TNv578sw11XZJZx. 2026-12-14: the draft has 6 `[להשלים]` gaps only Ran can fill (a student's name and story, where he records personal details, another student example, an industry guest, a parents' evening). The draft itself says translation starts after Ran approves the Hebrew. **Needs from Ran:** fill the gaps in the doc (or tell Claude to drop them) and approve the Hebrew. Fallback: Claude rewrites the gaps out and sends a version without them. |
| T-14 | Viral launch plan for the post: honest research, English vs Hebrew, audience and keywords, LinkedIn paid promotion costs | Claude | Ran | P1 | in review | Research and plan: https://claude.ai/artifact/CuMk2Zc75j177zAwAkohbs (2026-12-13). Waiting for Ran. |
| T-15 | Rework the MindDrop launch video: smooth images, close-up how-to, unique value vs an alarm clock, beta-group call to action | Claude | Ran | P0 | on hold | Put aside by Ran on 2026-12-13. |
| T-16 | MindDrop public APK distribution while the repo is private | Claude | Ran | P0 | done | 2026-12-15: download chain verified logged-out (is.gd → Supabase function → signed Storage URL → `MindDrop.apk`, 27,199,604 bytes; v3.9.9-beta.12, code 37; release cert SHA-256 `1e06deb3…b18531`). Afternoon, with the repo attached: the in-app updater (`CloudClient.checkUpdate/downloadUpdate`) reads the latest row of Supabase table `minddrop_updates` and downloads from the authenticated Storage bucket `minddrop-updates` (`v<code>/<sha256>/MindDrop.apk`); no GitHub dependency. Before install it checks size, streaming SHA-256, package ID, a higher versionCode and that the APK signers equal the installed app's signers, so a wrongly signed update is refused. `UpdatePackageTest` passes locally; latest CI build, controlled release and release push on main all succeeded (runs 49518075446, 49519846166, 49520088400). Signature continuity: `docs/verified-release-and-push.md` records the original certificate SHA-256 as `1e06deb3…b18531`, the same as the current APK, and the earlier published APK (`dc432451…`) under that certificate. Open (not a bug): the cloud signing secrets are not provisioned, so releases are signed locally with the original key. |
| T-17 | Remove links to private repos from site and profile | Claude | Ran | P0 | verified | 2026-12-15: profile banner loaded from private MindDrop repo (404) → now served from the portfolio (ranbarmaoz PR #3). Site: source links and JSON-LD `sameAs` to private repos removed, MindDrop CTA is the APK (site PR #20). Live link check after deploy: every portfolio and profile link 200, except github.com and LinkedIn which block this sandbox (403/999). |
| T-18 | TipatMazal: private repo, public product | Claude | Ran | P0 | done | 2026-12-15: repo private; https://tipatmazal.pages.dev/ 200 (served by Cloudflare); client bundle has no secret keys. Cloudflare link: no Cloudflare check suite or commit status was ever created on any of the 9 commits in the repo (only Claude's), so the live site is **not** built from this repo by Cloudflare's Git integration; it is deployed separately. The privacy change therefore cannot break it. To redeploy from this repo in future, Ran would need to connect it in the Cloudflare dashboard (Claude has no Cloudflare access). |
| T-19 | MyTzadik: protect Ran's code | Claude | Ran | P1 | in progress | 2026-12-15 facts: fork of public `yossefmori/MyTzadikClientWeb`; no LICENSE in either (all rights reserved by the authors); upstream already contains Ran's v2 work (merged upstream PR #1, 2025-11-20) and the old Maps key, and is owned by the partner. Only 3 doc/config commits of 2026-12-13 are unique to Ran's fork. So a private copy would not hide the code. Security cleanup merged (MyTzadikClientWeb PR #3): untracked `.claude/settings.local.json`, react-router-dom 7.8.2→7.18.7 (clears its high advisories). No live deployment found in code or README. Decision for Ran: keep the public fork (shows his work), or delete it after a private mirror. Deleting is irreversible and Claude will not do it without his explicit OK. |
| T-20 | Export Base44 apps (Cashual, Ka-Ching, Noa Nails, C# Memory Emulator, Damari Pest Control) to private repos | Claude | Ran | P1 | done | 2026-12-15 evening: Ran moved Ka-Ching and Damari to his own Base44 account; Claude exported all 5 as ZIP in the desktop app's built-in browser and imported them via PR #1 in each private repo: cashual (`e72c2a0`), ka-ching (`c1d419a`), noa-nails (`80d7d01`), csharp-memory-emulator (`25a5d10`), damari-pest-control (`00570e6`, new repo for Ran's brother's business, published with permission). Each: README, `.env.example`, `.gitignore`, secret scan of the diff clean, `npm ci` + `npm run build` pass. Fixes: Ka-Ching Google Apps Script endpoint and sheet ID moved to env vars; Cashual owner email moved to env; C# Memory Emulator app ID moved to env, and its build was broken (missing `moment`, `@hello-pangea/dnd`): fixed. **Noa Nails:** the export holds only the sign-in shell (no appointment screens; the Base44 editor shows 404 and asks for an infrastructure update); the real app may be the separate `NailAppointment` app; Ran to confirm. Ka-Ching contains family photos and personal notes: keep it private. |
| T-21 | Security audit of all Ran's repos | Claude | Ran | P1 | done | 2026-12-15 morning: site, profile, MyTzadik (see audit §6). Afternoon, full-history regex scan (all reachable blobs): **TipatMazal** (9 commits): no matches; only `.env.example` (blank). **MindDrop-Android** (127 commits): no keystores, `.env`, `google-services.json` or `local.properties` ever committed; `.gitignore` covers `*.jks/*.keystore/*.p12/*.apk`. Matches: Firebase Android client config (`google_api_key` in `firebase_push.xml`, current and one earlier value) and a Supabase *publishable* key in `cloud-config.json`. Both are client-side by design and ship inside the APK; recommended (Ran, Google Cloud console): restrict the Firebase key to Android app `com.minddrop.reminder.v2` + its certificate. **TipatMazal `npm audit --omit=dev`: 6 (1 critical `next`) → 0** (TipatMazal PR #2: next 16.3.4→16.5.1, zod 3→4, audit fix); all deps 35 → 16 (dev/build tools only). tsc clean, `npm run build` passes, all 6 README test scripts pass, before and after. **MindDrop:** 169/169 Node tests pass, `UpdatePackageTest` passes; Android build not run here (no Android SDK) but CI `assembleDebug` on main succeeded. Branch protection: settings writes still refused. |
| T-22 | Remove unneeded Base44 branding from public products | Claude | Ran | P2 | in progress | 2026-12-15: in all 5 repos removed Base44 README boilerplate, AGENTS.md/CLAUDE.md, the Base44 favicon and "Base44 APP" titles, `base44-app` package name. Remaining by design: the backend SDK (`@base44/sdk`, `@base44/vite-plugin`, `base44/` entity schemas) because the apps run on that backend. Removing it fully means migrating the backend (e.g. to Supabase): Ran to decide. Live sites still run on Base44 and were not changed. |
| T-23 | Portfolio with more projects, Hebrew and English | Claude | Ran | P2 | in progress | 2026-12-15: Damari Pest Control added (project page `/projects/damari.html` with 3 screenshots of the live site, home-page card 05, sitemap); client permission given by Ran. Next: Cashual and C# Memory Emulator, which need their public URLs or screenshots (both require sign-in). Not public: Noa Nails (daughter's studio), Ka-Ching (family photos). Noa Nails repo now holds the real NailAppointment app (noa-nails PR #2). |
| T-24 | LinkedIn and PR kit: headline, About HE/EN, Featured, posts, 30-day plan, 30-second video scripts, UTM | Claude | Ran | P2 | in review | 2026-12-15 drafts: https://claude.ai/artifact/P5ZrFpBdHGXJTsnGkVtXxP (2 headlines, About EN/HE, Featured, 4 posts, 30-day plan, 2 video scripts, UTM links). Nothing posted. Base44 posts wait for T-20. **Needs from Ran:** pick a headline, approve texts, ClassRadar permission. |
| T-25 | Master-brief audit report for GPT | Claude | Ran | P3 | done | `docs/audit/2026-12-15-audit.md` (this PR). |
| T-11 | Full portfolio review | Claude | Ran | P2 | in progress | 2026-12-14 (PR #14): homepage meta and social description now lead with "software engineer and product builder" (the project goal) instead of lecturer; each project page description names "Ran Bar Maoz (רן בר מעוז)" to tie the projects to the name in search; site README rewritten with project table; sitemap lastmod. 2026-12-15: GPT's PR #3 notes checked (only a minor lazy-loading note, no action needed). MyTzadik page rewritten from the repo's real features (map, closest site, search, multi-stop routes, Tehilim reader, AI assistant, accounts), with an engineering, user-feedback and security section; homepage card and meta/JSON-LD descriptions updated; checked at 375px and 1366px (no overflow, 1 h1, valid JSON-LD, no console or 404 errors). Profile README MyTzadik section aligned (ranbarmaoz PR #2). All profile README links checked (200; GitHub/LinkedIn block bots). 2026-12-16 (this PR): MindDrop page gains "Safe in-app updates" (size + SHA-256, package ID, higher version code, same signing certificate; releases served from the app back end so code stays closed) and "Testing and release pipeline" sections, all taken from the verified T-16/T-21 evidence; internal table and bucket names left out on purpose. Checked at 375px and 1366px: no overflow, 1 h1, valid JSON-LD, all images load, no console or 404 errors; sitemap lastmod updated. Next: ClassRadar page at the same depth (needs Ran's privacy OK for any new detail). |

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
