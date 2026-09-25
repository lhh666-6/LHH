# Liang Hanghao — Personal Academic Homepage

A minimal, static personal academic homepage for GitHub Pages.
Built with plain HTML + CSS only — no frameworks, no build step, no JavaScript
dependencies (one optional 2-line script only updates the footer year).

Intended use: the **Personal Homepage** field of an OpenReview profile.
The name, affiliation and email are rendered at the very top of the page as
plain text, so they are visible immediately after loading — with no clicks,
no scrolling, and no interaction required.

* Live target URL: `https://lhh666-6.github.io/LHH/` (current repository name)
* Cleaner alternative after renaming the repo: `https://lhh666-6.github.io/`
  (see §1.1)

---

## 0. What is already filled in

| Field | Value | Where |
| --- | --- | --- |
| Name | Liang Hanghao | `index.html`, `<h1 class="name">` |
| Affiliation | Undergraduate Student, Hunan University | `index.html`, `.affiliation` |
| Email | lh5678@hnu.edu.cn | `index.html`, `.email` (also the `mailto:` target) |
| GitHub link | https://github.com/lhh666-6 | `index.html`, Links section |
| Canonical URL | https://lhh666-6.github.io/LHH/ | `index.html`, `<head>` |

Make sure the email on the page is exactly the primary email in your OpenReview
profile — reviewers compare the two strings.

Files in this repository:

```
index.html    page content
style.css     page styling
README.md     this file
.nojekyll     empty file; tells GitHub Pages to serve the files as-is
```

---

## 1. Repository

The repository already exists and is public and empty:

* Owner / username: **lhh666-6**
* Repository: **LHH** → https://github.com/lhh666-6/LHH
* Default branch: `main`

### 1.1 Repository name and the resulting URL — pick one

| Option | Repository name | Homepage URL | Notes |
| --- | --- | --- | --- |
| A (current) | `LHH` | `https://lhh666-6.github.io/LHH/` | Works right away. Slightly longer URL. |
| B (recommended) | `lhh666-6.github.io` | `https://lhh666-6.github.io/` | Served at the account root; shortest, most academic-looking URL. |

**Option A — keep the name `LHH`:** nothing to change. Enable Pages on `main`
(§2) and submit `https://lhh666-6.github.io/LHH/` to OpenReview.

**Option B — rename to `lhh666-6.github.io`:** in the repository go to
**Settings → General → Repository name**, change `LHH` to `lhh666-6.github.io`,
click **Rename**. GitHub keeps old URLs redirecting, so nothing breaks.
Because the new name equals `<username>.github.io`, the site is published at the
account root: `https://lhh666-6.github.io/`.
If you take Option B, also change one line in `index.html`:

```html
<link rel="canonical" href="https://lhh666-6.github.io/LHH/">
```

→

```html
<link rel="canonical" href="https://lhh666-6.github.io/">
```

(The `canonical` tag does not affect whether the page opens — it only tells
search engines the preferred address. The stylesheet link is relative, so the
CSS keeps working under either URL.)

### 1.2 Upload the three files

**Option A — web interface (no Git needed)**

1. Open https://github.com/lhh666-6/LHH/upload/main
2. Drag `index.html`, `style.css`, `README.md` and `.nojekyll` into the box.
   They must sit at the **repository root**, not inside a subfolder.
3. Commit message: `Add academic homepage` → **Commit changes**.

**Option B — Git from this folder (already initialised and committed)**

A local repository has already been created in this folder with the files
committed and the remote configured, so all that is left is the push:

```bash
git push -u origin main
```

Git Credential Manager opens a browser window the first time and asks you to
authorise GitHub access — sign in as `lhh666-6`. Alternatively, if you have the
GitHub CLI: `gh auth login`, then `git push -u origin main`.

From scratch (if you ever redo it):

```bash
git init
git add index.html style.css README.md .nojekyll
git commit -m "Add academic homepage"
git branch -M main
git remote add origin https://github.com/lhh666-6/LHH.git
git push -u origin main
```

The repository must end up looking like this:

```
LHH/
├── index.html
├── style.css
├── README.md
└── .nojekyll
```

---

## 2. Enable GitHub Pages

The repository is currently empty and Pages is **not** enabled yet
(`has_pages: false`), so this step is required:

1. Open https://github.com/lhh666-6/LHH/settings/pages
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Under **Branch**, choose **`main`** and folder **`/ (root)`**, then **Save**.
4. Wait about a minute, then reload the page. A green banner appears:
   "Your site is live at …" with a **Visit site** button.

Nothing else is needed: no Jekyll configuration, no workflow file, no Gemfile.
`.nojekyll` (an empty file) tells Pages to publish the files verbatim instead of
running Jekyll on them.

Note: if you did **not** upload `.nojekyll`, the site still works — it is only
there to avoid Jekyll processing warnings.

---

## 3. Final homepage URL

Submit this to OpenReview (Option A, current repository name):

```
https://lhh666-6.github.io/LHH/
```

Or, after renaming the repository (§1.1 Option B):

```
https://lhh666-6.github.io/
```

Verify it two ways:

* Open the URL in a private/incognito window, and also on your phone.
* In a terminal: `curl -I https://lhh666-6.github.io/LHH/` should print
  `HTTP/2 200`.

OpenReview checklist — on first load, without any click or scroll, the page must
show:

* **Liang Hanghao**
* **Hunan University** (rendered as "Undergraduate Student, Hunan University")
* **Email: lh5678@hnu.edu.cn**

All three live in the `<header>` block at the top of `index.html`, above every
other section, which is why they appear immediately.

---

## 4. How to edit the site later

Everything is plain text. Edit `index.html` (content) and `style.css` (looks),
then commit. Through the web interface: open the file, click the pencil icon,
edit, **Commit changes**. Changes go live in about a minute — a hard refresh
(Ctrl+F5) may be needed.

### 4.1 Change the Email

In `index.html`, in the `<header>` block, keep the `mailto:` value and the
visible text identical:

```html
<p class="email">
  Email: <a href="mailto:new-email@hnu.edu.cn">new-email@hnu.edu.cn</a>
</p>
```

### 4.2 Change the Research Interests

In `index.html`, under `<h2>Research Interests</h2>`, edit the list items. Add
or remove `<li>` lines freely: the CSS shows two columns on wide screens and one
column on phones.

```html
<ul class="plain-list interests">
  <li>Large Language Models</li>
  <li>AI Agents</li>
  <li>Reinforcement Learning</li>
  <li>Continual Learning</li>
  <li>Embodied AI</li>
  <li>AI Systems</li>
</ul>
```

If you change this list, update the matching sentence in **About Me** so the two
stay consistent.

### 4.3 Add / edit a Project

Copy one project block and edit the title (`<h3>`), the status line
(`<p class="meta">`) and the description paragraph.

```html
<article class="project">
  <h3>Your Project Title</h3>
  <p class="meta">Research Project &middot; Work in Progress</p>
  <p>One or two sentences describing the problem and your approach.</p>
</article>
```

Neutral status labels you can use in `class="meta"` — never claim a publication
that does not exist:

* `Research Project`
* `Manuscript`
* `Work in Progress`
* `Under Review` (only if it is genuinely submitted)
* `Preprint` (only if it is actually posted, with a link)

Once a paper is published, replace the status with the real venue and add a
link, e.g. `<a href="https://...">PDF</a>`.

### 4.4 GitHub / ORCID / Google Scholar links

The Links section currently shows **GitHub only** (https://github.com/lhh666-6),
because that profile really exists. The ORCID and Google Scholar entries are
commented out inside the list — a dead link is worse than no link for identity
verification.

To add ORCID or Google Scholar, first get the real public URL:

* ORCID: register at <https://orcid.org> → your ID looks like
  `0000-0002-1825-0097` → profile URL `https://orcid.org/0000-0002-1825-0097`
* Google Scholar: create a profile at <https://scholar.google.com> → URL looks
  like `https://scholar.google.com/citations?user=XXXXXXXXXXXX`

Then in `index.html` replace the `ORCID-ID` / `SCHOLAR-ID` placeholders and
delete the surrounding `<!--` and `-->`:

```html
<ul class="plain-list links">
  <li><a href="https://github.com/lhh666-6">GitHub</a></li>
  <li><a href="https://orcid.org/0000-0002-1825-0097">ORCID</a></li>
  <li><a href="https://scholar.google.com/citations?user=XXXXXXXXXXXX">Google Scholar</a></li>
</ul>
```

To change the GitHub link, edit the first `<li>` — for example to point at a
specific repository instead of your profile.

Tip: mirror these links in your OpenReview profile fields, so the homepage,
ORCID, Scholar and GitHub entries agree with each other.

### 4.5 Change colours, width or fonts (optional)

Open `style.css`; the useful knobs are at the top:

```css
:root {
  --text: #202124;      /* body text colour */
  --muted: #5f6368;     /* secondary text (email, status lines) */
  --link: #1a4f8a;      /* link colour, understated blue */
  --rule: #e4e6e8;      /* horizontal separators */
  --max-width: 860px;   /* content width; 800–900px is the sweet spot */
}
```

Fonts are set on `body` (system fonts, Arial/Helvetica fallback). For a serif
look:

```css
font-family: Georgia, "Times New Roman", serif;
```

---

## 5. Local preview (optional)

No server is required — double-click `index.html`, or:

```bash
python -m http.server 8000
```

then open <http://localhost:8000/>.

---

## Design notes

* White background, single centred column, no gradients, no animation, no
  avatar, no navigation bar — closer to a plain CS/AI researcher homepage than
  to a product landing page.
* One stylesheet, system fonts, no images, no web-font downloads: the page
  loads in a single request and works offline.
* Responsive: content capped at 860 px; padding and the two-column interest
  list collapse to a single column below 600 px.
* Only one tiny inline script updates the footer year. Delete the `<script>`
  block at the end of `index.html` for a zero-JS page.
