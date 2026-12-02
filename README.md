# site

AI tools, templates and setup guides from Piyush Sivakumar: productivity, revenue and trading. Source for piyushsivakumar.com.

This is a plain static site: HTML and CSS, no build step. Everything that gets published lives in `public/`. `wrangler.jsonc` tells Cloudflare to publish that folder.

## What is in here

| Path | What it is |
|---|---|
| `wrangler.jsonc` | Cloudflare config: publish the `public/` folder |
| `public/index.html` | Landing page: core line, latest video, email signup, platform links |
| `public/tools/` | One folder per tool, plus a list page |
| `public/templates/tool-page.html` | Copy this to start a new tool page |
| `public/downloads/` | Small files for download (up to a few MB each) |
| `public/disclaimer.html` | Disclaimer linked from every page |
| `public/_redirects` | Tracked short links: `/yt`, `/tt`, `/ig`, `/fb`, `/th`, `/li`, `/x` |
| `public/style.css` | The only stylesheet |

## Add a new tool

1. Copy `public/templates/tool-page.html` to `public/tools/<tool-name>/index.html`.
2. Fill in every `[BRACKET]`, then delete the template comment and the `noindex` line.
3. Put the tool's files in `public/downloads/<tool-name>/`. Files larger than a few MB go in a GitHub Release, and the page links to the release.
4. Add a card to `public/tools/index.html`.
5. Add the video link to the "Latest video" block on `public/index.html`.
6. Commit. The site updates itself after each commit.

## Rules for files in this repo

- No API keys, passwords, tokens, email addresses or client data in any file. The `.gitignore` blocks common key files, but check before every commit.
- Every tool page has a README-style setup section with exact steps, and a "tested on" line with the date.
- Trading tools keep the "Not financial advice" block.
- Disclose any sponsored or affiliate link on the page that has it.

## Deploy on Cloudflare (one-time, done by the Owner)

Menu names change, so go by what you see on screen.

1. In Cloudflare, open Workers & Pages, choose Create application, then From Git repository, and select this repo (`piyushsivakumar/site`).
2. Project name: `site`. Build command: leave empty. Deploy command: leave the default (`npx wrangler deploy`).
3. Click Deploy. You get a `*.workers.dev` address to check the site.
4. In the project settings, open Domains & Routes (or Custom domains), add `piyushsivakumar.com`, and let Cloudflare create the DNS records. Do not create them by hand first.
5. After it deploys, test `/ig` and `/tt` in a browser. Each should land on the home page with a `utm_source` tag in the address.

## Email signup

Create a Beehiiv free account, copy its embed code, and paste it into the marked spot in `public/index.html`.
