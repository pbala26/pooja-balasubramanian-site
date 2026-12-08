# Pooja Balasubramanian website — handover and working guide

This file is for two readers:

- **Pooja**, who wants to update her website herself, with Claude, without needing Stuart.
- **Claude**, working on the site for Pooja. Sections 4–7 are Claude's working instructions. Follow them exactly.

Live site: https://pooja-balasubramanian-site.pages.dev
Code: https://github.com/pbala26/pooja-balasubramanian-site (owned by Pooja's GitHub account, `pbala26`)

---

## 1. How the site works

1. The website's files live on **GitHub**, in the repository `pbala26/pooja-balasubramanian-site`.
2. Whenever anything changes on the `main` branch, a GitHub Action ("Deploy to Cloudflare Pages") builds the site and publishes it to **Cloudflare Pages**. This takes about 1–2 minutes.
3. So **"put it live" means "get the change onto `main`"**. There is no other step, no server to log into, and no upload.

Nothing runs on Stuart's computer or anyone else's. Once the change is on `main`, it goes live on its own.

---

## 2. One-time setup (Pooja, about 15 minutes)

Do these once, in order. Tick each one off.

- [ ] **Sign in to GitHub as `pbala26`.** Go to https://github.com/login and choose "Continue with Google", using the Google account that owns `pbala26`. Then open https://github.com/pbala26/pooja-balasubramanian-site. You should see the code. If you can't sign in, stop here and talk to Stuart. Nothing else will work without this.
- [ ] **Have a paid Claude plan** (Pro or Max). Claude Code on the web needs one.
- [ ] **Open https://claude.ai/code** and follow the setup. When it asks to connect GitHub, sign in as `pbala26` and **install the Claude GitHub App** on the `pooja-balasubramanian-site` repository. Choosing "Only select repositories" and picking that one is fine.
- [ ] **Do a test run.** Start a session on `pbala26/pooja-balasubramanian-site` and type: *"Read CLAUDE.md, then tell me what pages the site has. Don't change anything."* If Claude answers with a list of pages, you're set up.

This file is saved in the repository as `CLAUDE.md`. Claude Code reads it automatically at the start of every session, so you never need to paste it in.

---

## 3. Making an update (the everyday routine)

1. Go to **https://claude.ai/code** and start a new session on **`pbala26/pooja-balasubramanian-site`**.
2. Say what you want in plain words, with the exact text and links. Examples:
   - *"On the publications page, add this as the first peer-reviewed publication: [paste the citation]"*
   - *"The EPW paper is now published. Update everywhere it says Forthcoming, and link to [URL]."*
   - *"Add my new Scroll op-ed to the site: [URL]. Reproduce it exactly."*
3. Claude makes the change, checks that the site builds, saves the change to a new branch and opens a **pull request** (a proposed change you approve).
4. **Look at what changed.** In the session, open the **Changes** view, or open the pull request link on GitHub. Check the wording.
5. **Approve it.** On the pull request page on GitHub, click the green **Merge pull request** button, then **Confirm merge**. This puts the change on `main`.
6. **Wait about 2 minutes**, then reload the live site. To watch progress, open the repository's **Actions** tab (https://github.com/pbala26/pooja-balasubramanian-site/actions). A green tick means it's live; a red cross means something failed (see section 8).

If you're unsure, just merge. Every change can be undone: on the merged pull request, click **Revert** and merge the revert.

### Quick fix without Claude (for one typo)

On github.com, open the file (for example `publications.html`) and click the pencil icon. Edit the text, then click **Commit changes…** and choose "Commit directly to the main branch". The change goes live in about 2 minutes. Only change words between the tags; leave the `<…>` markup alone.

---

## 4. For Claude: how the site is built

- A plain static HTML/CSS/JS site. **No framework and no npm dependencies.** Node 20 is only used to run `build.js`.
- **`node build.js`** builds the site into `dist/`. It does three things:
  1. It replaces `<!-- @include name.html -->` markers with files from `partials/` (`header.html`, `footer.html`, `font-links.html`, `cta.html`, `back-to-top.html`). To change the header, footer or nav, edit the partial, never the individual pages.
  2. It fills each `<!-- @related -->` marker with related-article cards, drawn from `data/articles.json`.
  3. It copies everything else into `dist/` and adds `?v=<hash>` cache-busting to local `.css`/`.js` references.
- `dist/` is **gitignored**. Never commit it. CI rebuilds it on every deploy.
- Everything at the top level of the repo, apart from the `SKIP` list in `build.js`, is **copied into `dist/` and published**. So a new file at the root (notes, drafts, images) becomes public. Keep scratch files out of the repo, or add them to `SKIP`.
- Local preview: `npm start`, which builds and then serves `dist/` with `server.js`. Don't run `node server.js` on its own, or you'll see unresolved `@include` comments.
- Deploy: `.github/workflows/deploy.yml` runs on every push to `main`: checkout, `node build.js`, then `wrangler pages deploy dist --project-name=pooja-balasubramanian-site --branch=main`. It uses the repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. **Do not edit the workflow or the secrets.**

### Page map

| Page | File |
|---|---|
| Home (hero, featured cards, bio) | `index.html` (+ `home.css`, `hero-diagram.js`, `hero-cta.js`) |
| Writing listing | `writing.html` |
| Film listing | `film.html` |
| Exhibition listing | `exhibitions.html` |
| Teaching listing | `teaching.html` |
| Publications (citation lists) | `publications.html` |
| CV | `about-cv.html` |
| Consultancy | `consultancy.html` |
| Academic article pages | `academic-*.html` |
| Op-eds / essays | `op-ed-*.html`, `essay-*.html` |
| Film pages | `film-*.html` |
| Exhibition pages | `exhibition-*.html` |
| Teaching pages | `teaching-*.html` |
| Article/listing styles | `article.css`, `article.js` |
| Related-articles catalogue | `data/articles.json` |
| PDFs (CV, papers) | repo root, e.g. `Pooja_Balasubramanian_CV.pdf` |

`exhibition-a.html` to `exhibition-d.html`, `essay.html` and `workshop.html` are **template/demo pages** that aren't linked from the nav. Don't treat them as real content, and don't update them for content changes unless Pooja asks.

---

## 5. For Claude: the same item often appears in several places

A single piece of work is usually listed in **several files**, and they must stay consistent. Before you finish, search the whole repo for the title (`grep -rn -i "<distinctive words from title>" --include=*.html --include=*.json .`, excluding `dist/`) and update every real occurrence:

- `publications.html`: the citation list (peer reviewed / non-peer reviewed / policy & public scholarship)
- `about-cv.html`: the CV may list it too
- `writing.html` (or `film.html` / `exhibitions.html` / `teaching.html`): the listing card (`.meta` line, title, sub)
- `index.html`: homepage cards, including the featured card
- `data/articles.json`: `title`, `sub`, `source`, `href`, `thumb` (feeds related cards and the homepage random-article button)
- The item's own page (`academic-*.html` etc.): `<title>`, `<h1>`, the `.meta-line`, the "Cite as" line, and any "Forthcoming" buttons or notes

Example: when a paper goes from forthcoming to published, update the citation, the `.meta` lines ("Forthcoming, Economic and Political Weekly" becomes "2026, Economic and Political Weekly" or similar, matching neighbouring items), the "Cite as" line, and replace the "Forthcoming" button or note with a real link to the article.

---

## 6. For Claude: house style and rules (all settled; don't revisit them)

**Citations on `publications.html` and the CV**
- Format: `Author(s) (Year). <a href="URL" target="_blank" rel="noopener">Title &#8599;</a> <em>Journal</em> volume(issue).`, matching the neighbouring entries. Pooja may supply APA style; convert it to the house format.
- Each list is **newest first**.
- External links always have `target="_blank" rel="noopener"` and end with ` &#8599;` inside the link.
- Use HTML entities as the existing file does (`&amp;`, `&rsquo;`).

**Republished articles (op-eds, essays from The Wire, Scroll etc.)**
- Reproduce text, captions, numbers, links and images **exactly** as published in the source. Don't paraphrase, correct, summarise, fact-check, add commentary, or redraw or estimate charts. Embed the original images with their original captions.
- Preserve exact link scoping (which words are linked) and exact URLs, including query strings and fragments. Preserve italics and emphasis exactly.
- Leave out only site chrome (share buttons, "follow us" prompts and the like).
- Section-break lines inside the body are `<h3>` inside `.body-copy`, never `<p><strong>`.
- **No self-bio** ("Pooja Balasubramanian is a …") on solo-authored articles. Keep bio lines only on co-authored pieces.
- Before saying you're done, fetch the source again and compare it line by line.

**Colours.** There are exactly five category tokens, set by `data-category` on `<body>` and on cards:
- `essay` (Writing) = Wine `#870A2F`
- `workshop` (Teaching) = Green `#1B3720`
- `exhibition` = Ochre `#FF8D3C`
- `film` = Orange `#FF564B`
- `about` (CV/Consultancy) = Purple `#24105D`

Always use the CSS variables (`var(--bg)`, `var(--hero-bg)`, etc.), never raw hex. `exhibition-a`–`exhibition-d` are **not** valid categories.

**Charts** (if one is ever needed): coded SVG, solid lines only (never dashed), colours only from `--chart-1`…`--chart-6`, and never `--chart-5` for thin lines. Use a dot-swatch legend in HTML below the chart. The background is full-bleed but the content stays in the text column. Reuse the existing `.data-chart` / `.series-anim` scroll animation in `article.js`. Follow the existing chart in `op-ed-speculative-money.html` as the model.

**Homepage hero diagram** (`hero-diagram.js`, `home.css`): it has been carefully tuned. Don't change it unless Pooja asks specifically, and re-read the current code before touching it.

**Don't**
- Don't edit `.github/workflows/deploy.yml`, the repo secrets, `build.js` (unless asked), or `push.command.bak`.
- Don't commit `dist/`, `node_modules/`, or scratch or screenshot files.
- Don't change the design (fonts, layout, colours, spacing) when asked for a content change.
- Don't invent content. If information is missing (a URL, a year, a volume number), ask Pooja.

---

## 7. For Claude: checklist before handing a change back

0. **Start from the latest version, and end on it.** Stuart sometimes changes the site from his own computer too. At the start of every session, and again just before you commit, run `git fetch origin main` and make sure your branch includes the latest `origin/main` (rebase onto it if not). If a pull request on GitHub says "This branch has conflicts", rebase onto `origin/main`, resolve the conflicts so that both Pooja's and Stuart's changes are kept, rebuild, and push again. Never discard someone else's change to settle a conflict. If you can't tell which version is right, ask Pooja.
1. `node build.js` runs without errors.
2. Search `dist/` for the new text to confirm it's in the built page.
3. Run `grep -rn "@include" dist/*.html`. This should return nothing.
4. Search the repo for every other place the item appears (section 5) and update them, or tell Pooja which ones you left and why.
5. Check that every new link is the exact URL Pooja gave.
6. Commit with a clear message, push the branch, and open a pull request against `main`. Tell Pooja, in plain words:
   - what changed, page by page
   - that she needs to click **Merge pull request** on GitHub to put it live
   - that it will be live about 2 minutes later

Pooja isn't a developer. Keep explanations short and non-technical, and never ask her to run terminal commands.

---

## 8. If something goes wrong

| What you see | What it means | What to do |
|---|---|---|
| Claude can't see the repository | The Claude GitHub App isn't installed on it, or GitHub was connected under the wrong account | In claude.ai/code settings, reconnect GitHub as `pbala26` and install the app on `pooja-balasubramanian-site` |
| Red ✗ in the GitHub **Actions** tab, failing at "Build site" | An HTML or JSON mistake broke the build | Start a Claude session: *"The latest deploy failed at Build site. Check the Actions log and fix it."* Or revert the last pull request |
| Red ✗ failing at "Deploy to Cloudflare Pages", mentioning authentication or `9106` | The Cloudflare API token has expired or been revoked | Not fixable from Claude. The Cloudflare account owner must create a new token (Account → Cloudflare Pages → Edit) and set it as the `CLOUDFLARE_API_TOKEN` repo secret. See section 9 |
| Pull request says "This branch has conflicts" and the Merge button is grey | Stuart changed the same file since this session started | Tell Claude: *"The pull request has conflicts. Update it with the latest main and keep both sets of changes."* |
| Green ✓ but the site looks unchanged | Browser cache | Hard-reload (Cmd+Shift+R) or open in a private window |
| A change looks wrong after going live | — | Open the merged pull request on GitHub, click **Revert**, then merge the revert |

---

## 9. Accounts and who owns what

| Thing | Account | Notes |
|---|---|---|
| Code (GitHub repo) | `pbala26`, Pooja's GitHub, signed in with Google | Pooja owns it. Losing access to this account means losing the ability to update the site |
| Hosting (Cloudflare Pages project `pooja-balasubramanian-site`) | Set up by Stuart | The deploy uses an API token stored as a GitHub repo secret. Pooja never needs to log in to Cloudflare |
| Cloudflare API token | Managed by Stuart | If it expires, deploys fail at the Cloudflare step (see section 8): tell Pooja to message Stuart |
| Domain | `pooja-balasubramanian-site.pages.dev` | No custom domain yet |
| Claude | Pooja's own Claude account (Pro or Max) | Used through claude.ai/code |

Stuart built the site and can still edit it from his Mac. Pooja doesn't need to do anything to stay in sync: every Claude Code session starts from the latest version on GitHub. Stuart pulls before editing locally and pushes promptly when he's done; Claude keeps its branch current as in section 7.
