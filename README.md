# Zhuoli Zhang — Profile Website

A simple, responsive profile site built with plain HTML & CSS. No build step, no dependencies.

## Files
- `index.html` — page content (edit the text here)
- `styles.css` — all styling (colors, fonts, layout)

## Run it locally
Just open `index.html` in your browser — double-click it, or:

```powershell
start index.html
```

To preview with a local web server (closer to how GitHub Pages serves it):

```powershell
# Requires Python installed
python -m http.server 8000
# then visit http://localhost:8000
```

## Edit your content
Open `index.html` and replace the placeholder text:
- Hero intro paragraph (`[your background here]`)
- About section paragraphs
- Experience timeline (roles, dates, descriptions)
- Skills list
- LinkedIn URL in the Contact section

To change colors, edit the variables at the top of `styles.css` (`:root { ... }`).

## Put it online with GitHub Pages
1. Create a new repo on GitHub (e.g. `martinmrose.github.io` for a personal site, or any name).
2. Push these files:
   ```powershell
   git init
   git add .
   git commit -m "Initial profile site"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages → Source: Deploy from a branch → main / root → Save**.
4. Your site goes live at `https://<you>.github.io/<repo>/` within a minute or two.
