# Flashdoom frontend

This is a plain static website made with HTML, CSS, and JavaScript. It does not require Vite, React, Next.js, a build command, or a framework configuration.

## Run locally

Open `index.html` directly in a browser, or serve this folder with any simple static server. The login page is at `index.html`; the create-account screen uses the hash URL `index.html#signup`.

## Upload to Vercel or another static host

Upload the contents of this folder. Keep `index.html`, `app.js`, `styles.css`, `config.js`, and `flashdoom-mark.svg` together in the same folder. Use no build command and no output directory.

The app can connect to a backend by setting `window.FLASHDOOM_API_BASE` in `config.js`.
