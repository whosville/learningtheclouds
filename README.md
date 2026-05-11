# Learning the Clouds ☁️

A clean, minimal website for documenting a cloud computing learning journey.

## Files

| File | Purpose |
|---|---|
| `index.html` | Homepage — hero, intro, feature cards |
| `about.html` | About the site |
| `resources.html` | Curated cloud learning resources |
| `style.css` | Shared stylesheet |

## Publishing to GitHub Pages

### 1. Push to GitHub

```bash
git init
git add .
git commit -m "Initial website"
git branch -M main
git remote add origin https://github.com/whosville/learningtheclouds.git
git push -u origin main
```

### 2. Enable GitHub Pages

1. Go to **https://github.com/whosville/learningtheclouds**
2. Click **Settings** → **Pages** (left sidebar)
3. Under **Source**, choose **Deploy from a branch**
4. Select **main** branch, **/ (root)** folder
5. Click **Save**

Your site will be live at **https://whosville.github.io/learningtheclouds/** within a minute or two.

> **Note:** If you want a custom domain (e.g. `learningtheclouds.com`), add a `CNAME` file to the repo root containing just your domain name, then configure your DNS provider to point to `whosville.github.io`.
