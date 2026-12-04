# Aditya Jain — Portfolio

A single-page portfolio site built from your résumé. Plain HTML/CSS/JS —
no build step, no frameworks, works instantly in VS Code.

## How to open it

1. Unzip the folder and open it in VS Code (`File → Open Folder`).
2. Install the **Live Server** extension (if you don't have it).
3. Right-click `index.html` → **Open with Live Server**.

That's it — no `npm install`, no build tools.

## Files

```
portfolio/
├── index.html      → all page content/sections
├── style.css       → design system (colors, type, layout, motion)
├── script.js       → mobile nav, scroll reveal, footer year
└── assets/
    ├── profile.jpg              → your cropped headshot
    └── Aditya_Jain_Resume.pdf   → the résumé you uploaded (download button on the hero)
```

## Things you should personalize before sending this out

1. **Real links** — search `index.html` for `href="#"` and replace with:
   - Your actual GitHub profile / repo URLs (project "Source →" links, footer)
   - Your actual LinkedIn URL (footer)
   - "SnapClass" Live Demo link if it's still hosted
2. **Resume file** — the download button currently points at
   `assets/Aditya_Jain_Resume.pdf` (a copy of the PDF you uploaded). Swap in
   an updated version any time by replacing that file (keep the same name).
3. **Photo crop** — `assets/profile.jpg` is a cropped/resized version of the
   photo you shared. Swap the file (same name, roughly 3:4 portrait ratio)
   if you'd like a different crop.

## Deploying it for free (so recruiters can click a live link)

The easiest options, in order of simplicity:

- **GitHub Pages** — push this folder to a GitHub repo, then enable Pages in
  repo Settings → Pages → Deploy from branch.
- **Netlify / Vercel** — drag-and-drop the folder in their dashboard (no
  account setup beyond signing in).

Once deployed, add that live URL to your résumé and LinkedIn headline.

## Design notes

- Palette: cool paper white + ink navy for a clean, corporate-friendly read,
  with a deep teal + amber accent pair (nodding to detection/scan UI,
  since your projects are computer-vision heavy).
- The "viewfinder" corner-brackets around your photo and on project cards
  are the one deliberate signature — a nod to face-detection bounding boxes,
  tying the visual identity back to your actual work instead of being
  decorative for its own sake.
- Fully responsive down to small mobile widths, keyboard-focus visible,
  and respects reduced-motion preferences.
