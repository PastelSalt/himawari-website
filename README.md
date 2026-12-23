<div align="center">

<a href="https://himawari-moekoworks.vercel.app/"><img src="public/og/home-en.png" alt="Himawari Studio: write your story and play it as you type" width="100%"></a>

# Himawari website · ひまわり

**🌻 The public website for Himawari Studio, a free visual novel maker, in English and Japanese.**<br>
物語を書いたそばから、ゲームで遊べる。<br>
<sub>By Moeko Works</sub>

[![Live site](https://img.shields.io/badge/live-himawari--moekoworks.vercel.app-e8b94a?style=for-the-badge&logo=vercel&logoColor=white)](https://himawari-moekoworks.vercel.app/)
[![The engine](https://img.shields.io/badge/the%20engine-himawari--c-4f6f8f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/PastelSalt/himawari-c)

![Astro](https://img.shields.io/badge/Astro-static%20first-bc52ee?logo=astro&logoColor=white)
![Neon Postgres](https://img.shields.io/badge/Neon-Postgres-00e599?logo=postgresql&logoColor=white)
![No cookies](https://img.shields.io/badge/visit%20counts-cookieless-8ed1b2)
![WCAG AA](https://img.shields.io/badge/contrast-WCAG%20AA-6c8f5a)

[Screenshots](#screenshots) · [Highlights](#highlights) · [Run it](#working-on-it) · [How the build works](#how-the-build-works) · [Where things are](#where-things-are)

</div>

---

## About

The website introduces [Himawari Studio](https://github.com/PastelSalt/himawari-c), the free, open-source visual novel engine and editor: what it does, where to download it, how to make a first game, and what is new. The plan is `planning/WEBSITE.md` in the engine repository, and the look is its approved mockup in `planning/website-mockup/`.

## Screenshots

| English (`/`)                                                   | 日本語 (`/ja`)                                                   |
| --------------------------------------------------------------- | ---------------------------------------------------------------- |
| <img src="docs/images/home-en.png" alt="The English home page"> | <img src="docs/images/home-ja.png" alt="The Japanese home page"> |

## Highlights

- 🌐 **Two languages,** English and Japanese, with one set of components.
- 📦 **Always current:** every build reads the engine's latest release (version, date, installer size, SHA-256) and its screenshots and docs.
- 🍪 **No cookies and no third-party requests** for visitors. Visits are counted without cookies.
- ♿ **Checked:** colour contrast against WCAG AA, and axe on every page of the built site.
- 🪶 **Light:** each page loads under 40 KB of JavaScript (gzip), enforced by a check.
- 🛡️ **Strict content security policy,** with inline script hashes written by the build.

## Working on it

Node 24.

```bash
npm install
```

```bash
npm run dev
```

```bash
npm run build
```

| Command               | What it does                                                                                                                                                     |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `npm run lint`        | ESLint and Prettier                                                                                                                                              |
| `npm run contrast`    | Checks every text colour pair in `src/styles/tokens.css` against WCAG AA                                                                                         |
| `npm test`            | Unit tests, and the visit counter against PGlite with the real migrations                                                                                        |
| `npm run budget`      | Checks the JavaScript budget, after a build                                                                                                                      |
| `npm run test:e2e`    | Playwright with axe on the built site, served with the `vercel.json` headers: no errors, no CSP violations, no third-party requests, no cookies, no broken links |
| `npm run preview`     | Serves the built site the same way, at http://localhost:4321                                                                                                     |
| `npm run og`          | Remakes the share images and icons in `public/`; commit what it writes                                                                                           |
| `npm run db:generate` | Writes a migration after a change to `src/server/db/schema.ts`                                                                                                   |

## How the build works

```mermaid
flowchart LR
  rel["Latest engine release<br/>on GitHub"] --> read["Version, screenshots, docs"]
  read --> mig["Database migrations"]
  mig --> build["Type-check and build"]
  build --> csp["Hashes into the<br/>security policy"]
```

1. Reads the engine's latest release into `src/data/release.json`: the version, date, installer size, SHA-256, and every earlier version.
2. Copies that release's screenshots into `src/assets/shots` and its `docs/` folder into `src/content/docs`, with the links turned into site URLs. If GitHub can't be reached, the last known files stay.
3. Applies the database migrations, when `DATABASE_URL_UNPOOLED` is set. On Vercel each preview has its own Neon branch.
4. Type-checks and builds.
5. Writes the hashes of the inline scripts into the content security policy in `vercel.json`.

<details>
<summary><b>The admin panel (for maintainers)</b></summary>

`/admin` is where the news is written, in English and Japanese.

- **First sign-in:** set `ADMIN_USERNAME` and `ADMIN_TEMP_PASSWORD` in Vercel. The first sign-in with them creates the owner account and asks for a new password. After that they are ignored, and you can delete them.
- **Publishing:** the pages stay static. Publishing, editing a published post, moving it back to drafts, or deleting it calls `VERCEL_DEPLOY_HOOK_URL` (a deploy hook for `main`). The site rebuilds with the news from the database, and the change is live in about two minutes.
- **Offline:** without a database (local builds, CI), the news comes from the Markdown files in `src/content/news`.
- **Safety:** passwords are hashed with Argon2id and checked against known breaches; sessions are stored as hashes behind a `__Host-` cookie and end after 2 idle hours or 7 days; 5 wrong passwords lock the account for 15 minutes; everything done is logged.

</details>

## Where things are

| Path                     | What's there                                                                                                   |
| ------------------------ | -------------------------------------------------------------------------------------------------------------- |
| `src/pages/`             | Pages; `ja/` holds the Japanese ones, `admin/` the admin panel. `api/` is the visit counter and the daily cron |
| `src/components/home/`   | The home page's sections                                                                                       |
| `src/components/pages/`  | Download, news, privacy, about and docs pages, shared by both languages                                        |
| `src/components/chrome/` | Header, navigation, news bar, footer and the icon sprite                                                       |
| `src/components/ui/`     | Buttons, window frames, pill titles, flowers, icons                                                            |
| `src/i18n/`              | The words, one file per language                                                                               |
| `src/content/`           | The privacy and about pages and offline copies of the news, in Markdown; `docs/` is copied by the build        |
| `src/scripts/`           | The Motion switch, the typing hero, reveals, confetti and the visit count                                      |
| `src/server/`            | Database schema, cookieless counter, rate limits, daily housekeeping, admin sign-in and news                   |
| `src/styles/`            | Tokens, base, components, sections and motion                                                                  |
| `db/migrations/`         | Database migrations (Drizzle)                                                                                  |
| `scripts/`               | The release reader, the migrations runner, the share images and the checks                                     |

Work on `dev`; `main` deploys production. Secrets live only in Vercel and `.env.local` (see `.env.example`).

## Licences

No open-source licence for the site, so all rights are reserved. The Himawari and Moeko Works names and logos in `src/assets/brand/` and `public/` belong to Moeko Works. The engine has its own licences.

---

<div align="center">

🌻 <sub>Made by <a href="https://moekoworks.vercel.app/">Moeko Works</a>.</sub>

</div>
