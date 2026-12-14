# ranbarmaoz.github.io

Portfolio site of **Ran Bar Maoz (רן בר מעוז)**, software engineer and product builder.

**Live site:** https://ranbarmaoz.github.io/

## Projects on the site

| Project | What it is | Links |
| --- | --- | --- |
| MindDrop | Hebrew-first Android task capture with local-first storage and native alarms | [Page](https://ranbarmaoz.github.io/projects/minddrop.html) · [Code](https://github.com/ranbarmaoz/MindDrop-Android) |
| TipatMazal | Weather decision support for short outdoor activity windows (TypeScript, Supabase, Web Push) | [Page](https://ranbarmaoz.github.io/projects/tipatmazal.html) · [Live app](https://tipatmazal.pages.dev/) · [Code](https://github.com/ranbarmaoz/TipatMazal) |
| ClassRadar | AI-assisted early-warning analytics for educators (organizational project, code not public) | [Page](https://ranbarmaoz.github.io/projects/classradar.html) |
| MyTzadik | React web client with location search, maps and route planning | [Page](https://ranbarmaoz.github.io/projects/mytzadik.html) · [Code](https://github.com/ranbarmaoz/MyTzadikClientWeb) |

## How the site is built

Plain static HTML and one shared stylesheet (`projects/assets/portfolio.css`), served by GitHub Pages. No build step and no third-party scripts.

- `index.html`: homepage, with an English section and a Hebrew section, and `Person` structured data
- `projects/*.html`: one page per project, with `SoftwareApplication` and `BreadcrumbList` structured data
- `sitemap.xml`, `robots.txt`: for search engines
- `projects/assets/screens/`: screenshots (WebP), privacy-checked before publication

## Working on this repository

Work is tracked in [`TASKS.md`](TASKS.md). The rules for AI agents working here are in [`AGENTS.md`](AGENTS.md).
