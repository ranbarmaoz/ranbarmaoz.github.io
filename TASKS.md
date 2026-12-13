# TASKS.md — Central task list

Owner and reviewer rules are in [`AGENTS.md`](AGENTS.md). Only Ran merges to `main`.

**Goal:** a Google search for "Ran Bar Maoz" / "רן בר מעוז" shows a software engineer and product builder, with real projects as proof.

| ID | Task | Owner | Reviewer | Priority | Status | Evidence |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Set up coordination: `AGENTS.md`, `TASKS.md`, daily schedule | Claude | GPT | P0 | in review | This PR |
| T-02 | Google Search Console: verification file, sitemap, request indexing | Claude | GPT | P0 | todo | |
| T-03 | Technical SEO for the site: titles, descriptions, structured data, internal links | Claude | GPT | P1 | todo | |
| T-04 | Google Maps API key in MyTzadik: move out of source code | Claude | GPT | P0 | todo | |
| T-05 | Audit all public repositories (quality, secrets, READMEs, About fields) | Claude | GPT | P1 | todo | |
| T-06 | Publish TipatMazal source as a public repository | Claude | GPT | P1 | blocked | |
| T-07 | Decide what to do with the old `my_repo` | Ran | Claude | P1 | todo | |
| T-08 | Visual upgrade of the portfolio site, with screenshots | GPT | Claude | P1 | in progress | Shared stylesheet and project identity (this PR); screenshots pending |
| T-09 | LinkedIn profile upgrade | GPT | Claude | P1 | todo | |
| T-10 | Technical articles (one per project) | GPT | Claude | P2 | todo | |
| T-11 | Full portfolio review | Claude + GPT | Each other | P2 | todo | |

## Details

### T-01 — Coordination infrastructure
Create `AGENTS.md` and `TASKS.md` and a daily scheduled run for Claude. GPT sets up its own schedule. **Done when:** this PR is merged and both schedules exist.

### T-02 — Google Search Console
Ran adds the property `https://ranbarmaoz.github.io/` in Search Console and picks the *HTML file* verification method. Claude commits the verification file and updates the deploy workflow to publish it. Ran then submits `sitemap.xml` and requests indexing for the homepage and the four project pages. **Needs from Ran:** the verification file name. **Done when:** the property is verified and the sitemap shows "Success".

### T-03 — Technical SEO
Unique `<title>`, description and canonical tags for each page, `Person` and project structured data, links from every project page back to the homepage and GitHub, and an up-to-date `sitemap.xml`. Coordinate with T-08: GPT owns visual layout and CSS, Claude owns `<head>` metadata, structured data and the sitemap.

### T-04 — Google Maps key
`src/Components/MapComponent.js` in `MyTzadikClientWeb` contains a hard-coded Google Maps API key. Claude moves it to an environment variable and updates `.env.example`. **Needs from Ran:** in Google Cloud Console, restrict the key to the app's domains (HTTP referrers) and to the Maps APIs, or rotate it. The old key stays in git history, so restricting or rotating it is required.

### T-05 — Repository audit
For each public repository: secret scan, README quality, About description, topics and website link, license, and anything that hurts the professional image. Output: one issue or PR per finding.

### T-06 — TipatMazal source
**Blocked:** the TipatMazal repository is not connected yet. **Needs from Ran:** create or select the repository and add it to the Claude GitHub App. Claude then prepares a public version without keys or private data.

### T-07 — `my_repo`
A 2018 learning exercise (unsafe `gets()`, placeholder README, garbled Hebrew file). Recommended: make it private or delete it. **Ran decides; no agent deletes it.**

### T-08 — Visual upgrade and screenshots
Use the 11 existing screenshots from MindDrop, TipatMazal and ClassRadar. Skip MyTzadik for now. ClassRadar screenshots need a privacy check (no student or staff names or data) and Ran's written permission before publication.

### T-09 — LinkedIn
Headline, About and Projects aligned with the site: "Software Engineer & Product Builder" first, with education and teaching second. Link to the portfolio and GitHub.

### T-10 — Technical articles
One article per project about real engineering decisions. Published on LinkedIn or dev.to and linked from the site.

### T-11 — Portfolio review
After T-03 and T-08, each agent reviews the whole site and both READMEs and opens issues for findings.
