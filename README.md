# SpaceCE Component Library

A static, single-page reference of the SpaceCE / Space India Foundation design system —
colors, typography, buttons, inputs, cards, badges, tables, tabs, modals, alerts,
navigation, and footer, all built from the shared design tokens.

This folder is ready to upload to GitHub and deploy with **GitHub Pages** — no build step,
no dependencies, just static HTML/CSS.

---

## Deploy it in 5 minutes

### 1. Create a new repository
Go to [github.com/new](https://github.com/new), give it a name (e.g. `spacece-component-library`),
set it to **Public** (GitHub Pages on the free plan requires a public repo), and click **Create repository**.
Don't initialize it with a README — you're uploading your own files.

### 2. Upload this folder
On your new repo's page, click **"Add file" → "Upload files"**, then drag in:
- `index.html`
- `.nojekyll`
- `README.md` (optional, but nice to keep)

Scroll down and click **"Commit changes."**

> Note: `.nojekyll` is a hidden file (starts with a dot). Some file pickers hide it —
> if it doesn't show up when you drag the folder, upload it separately by dragging
> just that one file in, or use the "choose your files" link instead of drag-and-drop.

### 3. Turn on GitHub Pages
In your repo, go to **Settings → Pages** (left sidebar, under "Code and automation").
Under **"Build and deployment" → Source**, choose **"Deploy from a branch."**
Under **Branch**, select **`main`** and folder **`/ (root)`**, then click **Save**.

### 4. Get your link
Wait about 1–2 minutes, then refresh the Settings → Pages screen. GitHub will show:

```
Your site is live at https://<your-username>.github.io/<repo-name>/
```

That's your permanent, shareable deployed link — open it directly in any browser.

---

## Updating it later
Any time you want to change the component library, just edit `index.html` directly on
GitHub (click the pencil icon on the file) or upload a replacement file the same way —
GitHub Pages automatically redeploys within a minute or two of every commit.

## File structure
```
.
├── index.html     ← the component library (GitHub Pages serves this automatically)
├── .nojekyll      ← tells GitHub Pages to skip Jekyll processing (keeps things simple/fast)
└── README.md      ← this file
```
