# hey-its-pranav

Pranav Somalraju's personal site. A single page laid out like a document, with four tabs: Home (bio, recent wins and merged open-source PRs, contact, a live GitHub contribution skyline, and what's been playing on Spotify), Experience (one row per role; each opens like a toggle onto a line about what was done there, with the standout numbers highlighted), and Projects (a network of shared tools feeding into each project, with the project's details underneath; left alone it walks through the projects, and choosing one stops it), and Open source (my public issues, pull requests and comments on other people's projects, as a GitHub-style timeline that keeps itself current).

Live at **https://pranavsomalraju.dev**

Plain HTML, CSS, and vanilla JS. No build step and no dependencies; the only server-side pieces are three Vercel functions, two reading GitHub and one reading Spotify.

## Structure

- `index.html` — page markup, plus the social preview and favicon tags. One tiny inline script in `<head>` applies the saved theme before first paint.
- `css/styles.css` — all styles
- `js/app.js` — page behavior: tabs and routing (`#home`, `#experience`, `#projects`, `#projects/<id>`), theme toggle, the projects network and its readout, the command palette (`/` or ⌘K), letter scrambling, the bio's highlighter, and loading the two live sections
- `js/skyline.js` — the contribution skyline, a dependency-free port of the React `contribution-skyline` component
- `js/squeeze.js` — the listening carousel, a dependency-free port of the React `carousel-squeeze` component
- `api/contributions.js` — Vercel function returning the year's GitHub contribution calendar
- `api/listening.js` — Vercel function returning the current Spotify track and recently played ones, with album art
- `api/opensource.js` — Vercel function returning my public open-source activity for the Open source tab
- `scripts/spotify-token.mjs` — one-time local helper that mints the Spotify refresh token
- `portrait.jpg` — the portrait at the top of the page
- `img/` — the experience marks and `share.png`, the 1200×630 social share card (portrait and name). The marks are transparent and sit straight on the page in a 48px square, with no tile behind them, so each has to read on both the light and the dark background: `caltech-seal.png` is the Caltech seal cut out along its edge (so the white torch inside survives), `duke-d.png` and `duke-d-dark.png` are Duke's D lifted off its navy app icon in navy and a lighter Duke blue, `unchealth.svg` / `unchealth-dark.svg` are UNC Health's stacked lockup and its reversed version, and `atc.svg` and `hms.svg` read on either. A mark that disappears on one background needs a reversed twin, swapped with the `lt`/`dk` classes. `unc.png` is the bio's pop-up logo
- `favicon.svg`, `favicon.ico`, `favicon-32.png`, `apple-touch-icon.png` — the **ps** monogram. The SVG reverses itself in dark browsers; the rasters are the ink tile, and the touch icon is full-bleed because iOS rounds it

`api/` is CommonJS on purpose: with no `package.json` a `.js` file is CJS on Vercel, so an ESM `export default` would fail at runtime. The local helper is `.mjs` and is therefore unambiguously ESM.

Image paths are absolute (`/img/...`) everywhere, including in `url()` inside inline styles, so they mean the same thing from the page and from the stylesheet.

## Running locally

For everything except the two live sections, serve the folder:

```bash
python3 -m http.server 8000
```

That has no `/api` route, so the skyline and the listening carousel stay hidden; both only render when their endpoint returns data. To run the functions too:

```bash
vercel dev            # serves the site and /api together
```

## GitHub contributions

`api/contributions.js` works with no setup: it reads the public contribution calendar GitHub renders on the profile. That page's markup is not a stable API, so for something sturdier set `GITHUB_TOKEN` in the Vercel project (a fine-grained token with no extra permissions is enough) and it switches to the GraphQL API. Responses are edge-cached for ten minutes.

## Open source

`api/opensource.js` asks GitHub's GraphQL API for my pull requests, issues, comments and reviews, and **needs `GITHUB_TOKEN`** in the Vercel project (a fine-grained token with no extra permissions; it only reads public data). Without it the tab shows a link to my GitHub profile instead of the timeline. The same happens when the token expires: make a new one the same way (public repositories, no permissions) and replace `GITHUB_TOKEN` in Vercel. Some orgs refuse fine-grained tokens that live longer than 366 days (`polaris-maps` does); GitHub then answers with everything else, and the function uses that, logging the rest. Those are team repos and filtered out anyway, so nothing is lost. There is no tokenless fallback: the public events feed no longer carries PR titles, merge state or how the author relates to the repo.

What counts as open source is GitHub's own `authorAssociation`: work where I'm an outside contributor (`NONE`, `CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR`, `FIRST_TIMER`). My own repos, and team or hackathon repos where I'm a member or collaborator, drop out on their own, so there's no list to keep. Every comment is its own entry, at the moment it was posted, so coming back to a thread the next day shows up as two entries at their real times; anything from this week shows the time of day. Opening one shows the conversation the way GitHub does, **as it stood at that moment**: who opened the thread and what they wrote, everyone's comments posted up to then (from the latest 30) with their username, avatar and role (Member, Contributor, Author…), and the events up to then (closed, merged, mentioned elsewhere), with my own comments marked and the entry's own comment outlined, the way GitHub marks a comment you followed a link to. Anything that came later is left out, with a link saying the thread continued. The status badge is the thread's state at that moment too, replayed from its close, reopen and merge events. GitHub only serves a comment's current text, so one edited since is marked "edited", as GitHub does. That takes a second GraphQL query for the threads; if it fails, the timeline still renders without them.

Home's "Recently" list reads the same response: merged PRs (by `mergedAt`) are slotted in among the hand-written entries in `index.html` as "Merged a PR in *owner/repo*" linking to the PR, and the list shows only its **three newest entries** of any kind. Older ones, hand-written wins included, are hidden rather than removed, so they come back if a refresh leaves room. Because it uses this response, only outside-contributor PRs appear; team and hackathon repos merge dozens at a time and would crowd out everything else. Change `RECENT_SHOWN` in `js/app.js` to show more or fewer.

Responses are edge-cached for five minutes, and an open tab checks again every five, so a new comment turns up on its own; open dropdowns stay open across the refresh.

Comment text is GitHub markdown written by other people, so the page renders it itself rather than inserting GitHub's HTML: everything is escaped first, and the only tags it ever adds are `p a code pre strong em blockquote ul li br`, with links limited to `http(s)`.

## Spotify

`api/listening.js` needs three environment variables:

| Variable | Where it comes from |
| --- | --- |
| `SPOTIFY_CLIENT_ID` | Spotify app dashboard |
| `SPOTIFY_CLIENT_SECRET` | Spotify app dashboard |
| `SPOTIFY_REFRESH_TOKEN` | `scripts/spotify-token.mjs` |

The token needs the `user-read-currently-playing` and `user-read-recently-played` scopes, which is what the helper asks for. In production these live in the Vercel project settings. Locally they go in `.env`, which is gitignored. Never commit them, and never put them in `js/`, which anyone can read.

### Re-minting the refresh token

The refresh token does not expire, but revoking access or resetting the client secret invalidates it. When that happens the listening section silently disappears (it is built to fail quietly rather than show an error), so this is the first thing to check.

```bash
node --env-file=.env scripts/spotify-token.mjs
```

Open the URL it prints, approve, and it prints a new token. Add it to `.env` and to the Vercel env vars.

The Spotify app's Redirect URIs must contain exactly `http://127.0.0.1:8888/callback`. Spotify rejects `localhost`, and a mismatch here is the usual cause of `INVALID_CLIENT`.

## Deploying

Pushes to `main` deploy to production automatically.

Two things that are easy to get wrong:

- **Environment variables are baked in at build time.** Adding or changing one does nothing until the next deploy. Redeploy from the dashboard, or push a commit.
- **`og:url` and `og:image` are absolute URLs** and appear three times in `index.html`. Crawlers do not reliably resolve relative ones, so a stale domain means the link preview does not render at all. After changing them, force a re-scrape with [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/), which also clears their cache.
