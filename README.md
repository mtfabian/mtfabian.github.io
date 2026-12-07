# mtfabian.github.io

Portfolio homepage for **Nic Fabian**: communication, strategy and project management.

Live at **https://mtfabian.github.io/**, hosted free on GitHub Pages.

## What's in this repo

| File | What it does |
|---|---|
| `index.html` | The whole site in one file: HTML, CSS and a tiny script. No build step. |
| `.nojekyll` | Empty file. Tells GitHub Pages to serve the files as they are, without running Jekyll. |
| `README.md` | This file. |

## Project sites linked from the homepage

| Project | Live | Repo |
|---|---|---|
| Trackproof wireframes | https://mtfabian.github.io/trackproof-sample/ | `trackproof-sample` |
| PH Brand Reputation Index | https://mtfabian.github.io/ph-bri-portfolio/ | `ph-bri-portfolio` |

Any public repo with Pages turned on appears at `mtfabian.github.io/<repo-name>/`.

## Editing the content

Open `index.html` and search for `EDIT:`. Each one marks text to replace:

1. **Headline**: the big line at the top.
2. **Positioning line**: the sentence under the headline.
3. **Email**: replace `hello@example.com` (it appears twice).
4. **Bio**: the two short paragraphs in the About section.
5. **ph-bri one-liner**: the line in quotes on the ph-bri card.

Colours are set at the top of the `<style>` block (`--accent`, `--warm`, and so on). The site switches to a dark palette automatically when the visitor's device is in dark mode.

To add a project, copy one `<article class="card">…</article>` block in the Selected work section and change its text and links.

## First-time upload guide (no command line needed)

1. **Sign in** to https://github.com as `mtfabian`.
2. **Create the repo.** Click **+** (top right) → **New repository**. Name it exactly `mtfabian.github.io`. Set it to **Public**. Leave "Add a README" unticked. Click **Create repository**.
3. **Upload the files.** On the new repo page, click **uploading an existing file**. Drag in `index.html` and `README.md`. Click **Commit changes**.
4. **Add `.nojekyll`.** Files starting with a dot are often hidden on your computer, so create it on GitHub instead: **Add file** → **Create new file**, type `.nojekyll` as the name, leave the content empty, then **Commit changes**.
5. **Turn on Pages.** Go to **Settings** → **Pages**. Under *Build and deployment*, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**. Click **Save**.
6. **Wait a minute or two**, then open https://mtfabian.github.io/. The Pages settings page shows the live link once it's ready. The **Actions** tab shows progress.
7. **Updating later:** open `index.html` on GitHub, click the pencil icon, edit, and **Commit changes**. The site refreshes within a minute or two. If you still see the old version, hard-refresh (Ctrl+Shift+R, or Cmd+Shift+R on a Mac).

## Check the project sites too

If https://mtfabian.github.io/ph-bri-portfolio/ shows a 404, open the `ph-bri-portfolio` repo → **Settings** → **Pages** and turn Pages on the same way (main / root). The repo must be public and have an `index.html` at its root.

## GitHub Pages limits (all fine for a portfolio)

- Site size up to 1 GB
- About 100 GB of bandwidth a month (soft limit)
- Public repos on the free plan
- Not for commercial SaaS hosting
