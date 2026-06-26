# hemanSpace — Deployment Guide

## Files in this project
```
hemanSpace/
├── index.html      ← the whole site (never touch unless redesigning)
└── projects.js     ← YOUR FILE — edit this to add/update projects
```

---

## Adding a new project
Open `projects.js` and add a new object to the `PROJECTS` array:

```js
{
  id: 5,                                // increment the id
  title: "My New Thing",
  description: "One or two sentences about what it does.",
  tags: ["React", "Tailwind"],
  link: "https://my-new-thing.com",
  color: "#5B4FFF",                     // any hex color for the card glow
  emoji: "🧠",
},
```

Save the file, push to GitHub — done.

---

## Deploy on Netlify (recommended, free)

1. Push both files to a GitHub repo.
2. Go to https://netlify.com → "Add new site" → "Import from Git"
3. Pick your repo.
4. Build command: *(leave empty)*
5. Publish directory: `.` (just a dot)
6. Click **Deploy**.

Your site is live at `yourname.netlify.app`. Every `git push` auto-deploys.

---

## Deploy on Vercel (also free)

1. Push to GitHub.
2. Go to https://vercel.com → "New Project" → import your repo.
3. Framework preset: **Other**
4. Output directory: *(leave blank)*
5. Click **Deploy**.

---

## Deploy on GitHub Pages (free, no extra accounts)

1. Push to a GitHub repo.
2. Go to repo Settings → Pages.
3. Source: **Deploy from a branch** → branch: `main`, folder: `/ (root)`.
4. Hit Save. Your site is live at `yourusername.github.io/repo-name`.

---

## Custom domain (any of the above)
- Buy a domain on Namecheap or Cloudflare Domains.
- In Netlify/Vercel, go to "Domain settings" and add your domain.
- Update your DNS records as instructed (usually just two clicks).

---

## Making a new version of the site
- Edit `projects.js` for content changes (new projects, bio update, links).
- Edit the `OWNER` object in `projects.js` to change your name, tagline, bio, or social links.
- Push → auto-deploys in ~30 seconds.
