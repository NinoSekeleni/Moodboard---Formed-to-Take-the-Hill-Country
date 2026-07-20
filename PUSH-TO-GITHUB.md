# Pushing this to GitHub

Everything is prepared: `index.html`, `README.md`, `.gitignore`, and `moodboard-assets/`.
Git is already initialised in this folder with your name and email set.
Run these from **Terminal**, in this folder.

```bash
cd "/Users/ninosekeleni/Desktop/Nino/Formed to Take the Country Hill/Reference Imagery"
```

## 1. Commit

```bash
git add -A
git commit -m "Cover directions moodboard for Formed to Take the Hill Country"
git branch -M main
```

## 2. Create the repo on GitHub

**With the GitHub CLI** (if you have `gh` installed):

```bash
gh repo create formed-to-take-the-hill-country --private --source=. --push
```

Swap `--private` for `--public` if you want it publicly visible.

**Without the CLI:** create an empty repo at https://github.com/new
(no README, no .gitignore — this folder already has them), then:

```bash
git remote add origin https://github.com/YOUR-USERNAME/formed-to-take-the-hill-country.git
git push -u origin main
```

## 3. Publish it as a live page

In the repo on GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save.**

After a minute or two the site is live at:

```
https://YOUR-USERNAME.github.io/formed-to-take-the-hill-country/
```

That URL is what you send Lwazi. It opens on the cinematic title, works on his phone,
and his stars and notes save in his own browser.

> **Note on Pages and private repos:** GitHub Pages on a *private* repo requires a paid plan.
> On the free plan, either make the repo public, or use Netlify Drop
> (https://app.netlify.com/drop) — drag this folder in and you get a private-ish
> unlisted URL immediately, no account needed.

## Notes

- Total push size is about 6.5 MB — well within limits.
- `.gitignore` excludes the `Moodboard/` source folder and the large unprocessed
  renders in the root. Only the compressed web assets get pushed.
- `index.html` is a copy of `formed-to-take-the-hill-country-moodboards.html`.
  GitHub Pages serves `index.html` automatically as the landing page.
  If you edit one, copy it over the other.
