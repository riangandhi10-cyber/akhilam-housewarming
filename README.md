# Akhilam · Housewarming Invitation

A single-page housewarming invitation for **Akhilam** (Saturday, 12 December 2026, 6–9 pm, Vadodara).

- `index.html` – the invitation page
- `assets/` – Shrinathji artwork, home sketch, family photo and the background flute music (`song.mp3`)
- `render.yaml` – Render static-site configuration

## Hosting on Render

1. In Render, choose **New → Static Site** (or **New → Blueprint** to use `render.yaml`).
2. Connect this GitHub repository.
3. Settings: **Build command:** leave empty · **Publish directory:** `.`
4. Deploy. The site will be live at `https://<service-name>.onrender.com`.

Every push to the `main` branch redeploys the site automatically.
