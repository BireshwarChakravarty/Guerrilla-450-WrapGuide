# Royal Enfield Guerrilla 450 — Ash Black Wrap Guide

Interactive vinyl wrap transformation guide website.

## Deploy to GitHub Pages

1. Create a new GitHub repository (public)
2. Upload this entire folder:
   ```
   index.html
   assets/
     images/
       studio_side.png
       studio_side_norm.png
       current_bike.png
       tank_right.png
       tank_detail.png
       side_panel.png
       rear_3q.png
       real_left.png
       seat_top.png
       front_left.png
       studio_3q.png
   ```
3. Go to **Settings → Pages**
4. Source: **Deploy from a branch → main → / (root)**
5. Your site will be live at `https://YOUR-USERNAME.github.io/REPO-NAME`

## Features

- Before/After drag slider
- 360° interactive transformation canvas
- Clickable panel hotspot map
- Color zone cards with full Pantone/RAL/film specs
- 3-layer tank construction scrollytelling
- 8-step installation timeline
- Interactive materials checklist
- Full reference gallery
- Mobile-first, responsive layout
- No build step required — pure HTML/CSS/JS

## Local Preview

Open `index.html` directly in Chrome/Firefox.

> Note: Canvas image blending requires images to be served from the same origin.
> If running locally and the canvas shows blank, serve via a local server:
> ```bash
> python3 -m http.server 8080
> ```
> Then visit `http://localhost:8080`
