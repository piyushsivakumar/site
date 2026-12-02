# site

AI tools, templates and setup guides from Piyush Sivakumar: productivity, revenue and trading. Source for piyushsivakumar.com.

This is a plain static site: HTML and CSS, no build step.

## What is in here

| Path | What it is |
|---|---|
| `index.html` | Landing page: core line, latest video, email signup, platform links |
| `tools/` | One folder per tool, plus a list page |
| `templates/tool-page.html` | Copy this to start a new tool page |
| `downloads/` | Small files for download (up to a few MB each) |
| `disclaimer.html` | Disclaimer linked from every page |
| `_redirects` | Tracked short links: `/yt`, `/tt`, `/ig`, `/fb`, `/th`, `/li`, `/x` |
| `style.css` | The only stylesheet |

## Add a new tool

1. Copy `templates/tool-page.html` to `tools/<tool-name>/index.html`.
2. Fill in every `[BRACKET]`, then delete the template comment and the `noindex` line.
3. Put the tool's files in `downloads/<tool-name>/`. Files larger than a few MB go in a GitHub Release, and the page links to the release.
4. Add a card to `tools/index.html`.
5. Add the video link to the "Latest video" block on `index.html`.
6. Commit. The site updates itself after each commit.

## Rules for files in this repo

- No API keys, passwords, tokens, email addresses or client data in any file. The `.gitignore` blocks common key files, but check before every commit.
- Every tool page has a README-style setup section with exact steps, and a "tested on" line with the date.
- Trading tools keep the "Not financial advice" block.
- Disclose any sponsored or affiliate link on the page that has it.

## Deploy on Cloudflare Pages (one-time, done by the Owner)

Menu names change, so go by what you see on screen.

1. In Cloudflare, open Workers & Pages and create a new Pages project.
2. Choose "Connect to Git" and select this repo (`piyushsivakumar/site`).
3. Framework preset: None. Build command: leave empty. Build output directory: `/` (the repo root).
4. Save and deploy. You get a `*.pages.dev` address to check the site.
5. In the project, open Custom domains, then "Set up a custom domain", and enter `piyushsivakumar.com`. Do not create DNS records by hand first. Let Cloudflare add them.
6. After it deploys, test `/ig` and `/tt` in a browser. Each should land on the home page with a `utm_source` tag in the address.

## Email signup

Create a Beehiiv free account, copy its embed code, and paste it into the marked spot in `index.html`.
