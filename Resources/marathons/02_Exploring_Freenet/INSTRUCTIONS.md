# Instructions

A plain-language handbook for everyone who uses the OurTeam blog. Keep it current: if behaviour changes, update this file in the same change.

- [Commands cheat sheet](#commands-cheat-sheet)
- [For readers](#for-readers)
- [For authors](#for-authors)
- [For the Maintainer](#for-the-maintainer)

---

## Commands cheat sheet

Run everything from the repository root unless noted.

```bash
# --- Maintainer: publish a change to Freenet (the normal flow) ---
git pull                          # get merged posts on clean main
scripts/publish.sh                # build + check + publish + read-back

# --- Maintainer: check a branch on a real node (no production change) ---
scripts/publish.sh --preview      # prints a one-off URL under a throwaway contract

# --- Anyone: work on the site locally ---
hugo server                       # preview at http://localhost:1313/
scripts/check.sh                  # build + Freenet checks (what CI runs)

# --- Freenet node (must be running for publish) ---
freenet network                   # start the node if it is not running (listens on 127.0.0.1:7509)
fdev website list                 # shows the key name and contract key
```

**Publishing from Sveltia CMS** (authors write, Maintainer publishes):

1. Author: open the editor URL → sign in → **Posts → New Post** → fill the form → **Save** → set **Ready**. This opens a pull request; nothing is live yet.
2. Maintainer: review the PR on GitHub (CI must be green) → merge to `main` (or click **Publish** in the CMS with your admin account).
3. Maintainer, on the machine with the Freenet node and Signing key:

   ```bash
   git pull
   scripts/publish.sh
   ```

   The site updates at `http://127.0.0.1:7509/v1/contract/web/9gNXLckL1JF1MbAL2Gu6qZHJpJHGgKm2JxGXumBEevae/` when the script prints `read-back OK`.

**Deploy the editor page** (`admin/` changes, e.g. `config.yml`) on Cloudflare Pages — redeploy the `admin/` folder (or push to `main` if Pages is connected to Git).

---

## For readers

**Visit the site.** The blog lives on Freenet, not on the ordinary web. The Contract key `9gNXLckL1JF1MbAL2Gu6qZHJpJHGgKm2JxGXumBEevae` is its permanent address.

**Share link for anyone (no Freenet install needed — opens through the public `web.freenet.org` peer):**

```
https://freenet.org/open?via=browser#9gNXLckL1JF1MbAL2Gu6qZHJpJHGgKm2JxGXumBEevae/
```

**Landing page** (lets the visitor choose between their own Freenet node and the public browser peer, or install Freenet):

```
https://freenet.org/open#9gNXLckL1JF1MbAL2Gu6qZHJpJHGgKm2JxGXumBEevae/
```

**With your own Freenet node** ([quickstart](https://freenet.org/quickstart/)) — the address is the same on every node because the gateway runs locally:

```
http://127.0.0.1:7509/v1/contract/web/9gNXLckL1JF1MbAL2Gu6qZHJpJHGgKm2JxGXumBEevae/
```

The contract key is permanent and always shows the latest published version. `web.freenet.org` is a single shared demo peer, so it works for occasional sharing but can be slow under load; the durable path is installing Freenet. The Maintainer's node must stay online in network mode (`freenet service install` runs it as a service) so the contract remains well seeded.

**Reading features** — everything works offline from the contract:

- Magazine-style home page, categories, tags, series, author pages, archive.
- Full-text search (button in the header).
- Light/dark mode toggle.
- Table of contents, code copy buttons, image zoom, share links (email, social networks).

**RSS and `llms.txt`.** The feed is at `.../index.xml` and the machine-readable index at `.../llms.txt` under the same address. RSS links are written for the default local node port `7509`; if your node uses another port, adjust the links in your feed reader. Feed autodiscovery does not work inside the Freenet sandbox — add the feed URL directly.

**What does not work on the site (by design):** external fonts, embedded YouTube/video, GitHub cards, analytics, comments or like counters. Freenet's sandbox blocks outside requests and the site is a static contract. Posts can still link out to other websites.

---

## For authors

Authors write in a form-based web editor. No git, no markdown setup, no Freenet knowledge needed.

### 1. Sign in

1. The Maintainer gives you an editor account (username and password).
2. Open the editor URL your Maintainer gives you (the Sveltia CMS page hosted on Cloudflare Pages).
3. Sign in with your account.

### 2. Write a post

1. Open **Posts** and click **New Post**.
2. Fill in:
   - **Title**, **Date**, **Description** (one sentence shown in lists and RSS).
   - **Categories**, **Tags**, **Series** (optional; these create the site's sections and navigation).
   - **Authors**: your author id (ask the Maintainer to create your author profile; the placeholder is `ourteam`).
   - **Feature image** (optional): upload an image; it stays in the post's own folder.
   - **Body**: write in the visual editor or markdown. Upload images with the editor so they stay inside the post's folder.
3. Click **Save**. The editor opens a pull-request branch for review — nothing is public yet.
4. When you are done, set the post to **Ready** for review.

Do not use external embeds (YouTube, CodePen, CDN scripts, Google Fonts) in posts: the site is blocked from loading them on Freenet. Upload images instead. Code blocks, GIF/link, tables, quotes and headings all work.

### 3. What happens next

The Maintainer reviews the pull request, merges it to `main`, and publishes. Your post then appears on the blog. If you need an edit, open the post again in the editor and save — it creates a new review branch.

### Author profiles

Each author needs two small files, created by the Maintainer (ask them):

- `content/authors/<id>/_index.md` — author page (`title`, `description`).
- `data/authors/<id>.json` — `name`, `image`, `bio`, `social` (list of links).

Use the same `<id>` in the post's **Authors** field.

---

## For the Maintainer

### Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| Hugo | 0.173.1 | Theme minimum is 0.158.0 |
| Freenet node (`freenet`) | 1.0.0 | Must be running on `127.0.0.1:7509` (`freenet network`) |
| `fdev` | 0.3.344 | Website publish tool |
| `python3`, `xz`, `openssl`, `xxd`, `curl`, `git` | any | Used by the scripts |

### The Signing key

- Lives at `~/.config/freenet/website-keys/blogging-website.toml` (mode `600`), **outside this repo**.
- **Back it up now** to a password manager or encrypted drive. If it is lost, the site can never be updated at this address; there is no recovery.
- Never commit it or put it inside any git working tree. `scripts/publish.sh` refuses if it does.
- To use another location, put `BLOG_SIGNING_KEY=/path/to/key.toml` in a gitignored `.env` or the environment.

### Daily workflow

1. Authors submit posts; each Save opens a PR.
2. CI (`CI` workflow) builds the site and runs `scripts/check.sh` on every push/PR. Wait for it to be green.
3. Review the PR and merge it to `main`.
4. On your machine, on `main` with a clean tree and `origin/main` up to date:

   ```bash
   git pull
   scripts/publish.sh
   ```

   The script rebuilds and checks the site, verifies the pinned contract and signing key, publishes to Freenet, and confirms the node serves the new build. It prints the site URL.
5. Check the site in a browser at `http://127.0.0.1:7509/v1/contract/web/9gNXLckL1JF1MbAL2Gu6qZHJpJHGgKm2JxGXumBEevae/`.

**Preview a branch without touching production:**

```bash
scripts/publish.sh --preview
```

Publishes the current working tree under a throwaway key/contract and prints a one-off URL.

### Checks

```bash
scripts/check.sh   # build + validate the Build
hugo server        # ordinary local preview (http://localhost:1313/)
```

`scripts/check.sh` fails if the Build has root-absolute internal links, external resource loads, broken internal links, key-like material, missing contract URLs, or is over 3 MB compressed (warns over 500 KB).

### One-time setup: host the editor for Authors

The editor (Sveltia CMS) is a static page in `admin/`, hosted on clearnet — it is **not** part of the Freenet Build. Authors sign in with accounts you create (Sveltia CMS Additions). Both the editor page and the Additions service need only a free Cloudflare account. (GitHub Pages is not available for this repository on the current GitHub plan, which is why the editor is hosted on Cloudflare Pages instead.)

1. **Deploy Sveltia CMS Additions** (Cloudflare Worker):
   - Generate an admin secret: `openssl rand -base64 32` and keep it in a password manager.
   - Use the Deploy button at <https://sveltiacms.app/en/docs/additions/setup>: it copies a small template repo to your GitHub account, creates the Worker, and asks for `ADMIN_SECRET`.
   - In Cloudflare → Workers & Pages → your Worker → Domains, turn **on** the `Production` `workers.dev` URL. Copy it.
2. **Host the editor page** (`admin/`) on Cloudflare Pages:
   - Cloudflare → Workers & Pages → **Create** → **Pages** → either *Connect to Git* (repo `oreximus/blogging-website-freenet`, root/output directory `admin`, no build command) or *Direct Upload* the `admin/` folder.
   - Copy the resulting Pages URL (e.g. `https://ourteam-admin.pages.dev/`). Re-deploy `admin/` whenever `admin/config.yml` changes.
3. **Point the editor at the Worker:** edit `admin/config.yml`, replace `base_url: https://REPLACE-WITH-YOUR-WORKER.workers.dev` with your Worker URL, then deploy `admin/` again (or push to `main` if Pages is connected to Git).
4. **Run the setup wizard:** open the Pages editor URL, choose **Use Admin Secret**, enter the admin secret. The wizard creates your admin account, adds the editor's domain to the Worker's allowed domains, and connects GitHub (it creates a GitHub App and asks you to install it on **only** this repository). If the editor domain is not added automatically, add it under **Administration → Domains** in the editor.
5. **Add author accounts:** in the editor, open **Administration** and add a user for each Author (username + password). Give them the editor URL.
6. **Local testing (optional):** add `localhost` under **Administration → Domains** to test the editor from a local static server.

Security notes: keep the admin secret and Signing key in a password manager; enable 2FA on Cloudflare and GitHub; add a branch ruleset protecting `main` from force pushes/deletions; install the GitHub App on this repository only.

### Changing site identity

- Site name / description: `title` and `params.description` in `hugo.toml`. (Currently placeholder `OurTeam`.)
- Homepage blocks: `params.homepage.sections` in `hugo.toml` (see the theme README).
- Colours, layouts, widgets: `hugo.toml` params (theme docs: `themes/hugo-theme-foliogrid/README.md`).

### Do not touch

`published-contract/website_contract.wasm`, `published-contract/website.parameters`, `published-contract/contract-id.txt` — changing any of them moves the blog to a new Contract key and breaks every link. If you ever need to re-key, that is a deliberate migration, not a casual edit.
