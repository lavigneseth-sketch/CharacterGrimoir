# Grimoire — D&D 3.5 Character Sheet

A persistent character sheet web app for D&D 3.5. Each player's data is stored in their own browser, so they can keep characters across sessions without any login or server.

## Deploying to the web (recommended path)

**You don't need any developer experience to do this.** This is the path that gives you a real URL your friends can bookmark.

### Option A: Netlify drop (easiest, ~5 minutes)

Netlify lets you drag a folder onto their website and they host it for free. But first you need to "build" the project — turn the source code into a folder of static files. The easiest way to do this without installing anything:

1. **Create a free GitHub account** at https://github.com if you don't have one
2. **Create a new repository** on GitHub (any name, e.g. `grimoire`). Make it public.
3. **Upload all the files in this folder** to the repo (GitHub has an "upload files" button — drag the whole project in, including the `src` folder)
4. Go to **https://app.netlify.com** and sign in (free, you can use your GitHub account)
5. Click **"Add new site" → "Import an existing project" → "GitHub"**
6. Select your `grimoire` repo
7. Netlify will auto-detect the settings. Confirm:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
8. Click **Deploy**

In about a minute you'll have a URL like `https://elegant-pancake-12345.netlify.app`. You can rename that under Site Settings → Domain to something nicer like `mycampaign-grimoire.netlify.app`. Send the link to your friends. Done.

**Updating later:** push changes to your GitHub repo, Netlify rebuilds automatically.

### Option B: Vercel (also easy, also free)

Same idea as Netlify. Sign in at https://vercel.com with GitHub, import the repo, accept the defaults, deploy. Vercel auto-detects Vite projects.

### Option C: Build it locally first

If you'd rather build the static files on your own computer and drag them onto Netlify (no GitHub):

1. Install Node.js from https://nodejs.org (LTS version)
2. Open a terminal in this folder
3. Run `npm install` (one-time, takes a minute)
4. Run `npm run build`
5. A `dist` folder appears containing the finished site
6. Go to https://app.netlify.com/drop and drag the `dist` folder onto the page. Done.

## Running it locally (for development / testing)

```bash
npm install
npm run dev
```

Then open http://localhost:5173

## How player data works

Each player's characters are stored in their own browser's `localStorage`. This means:

- ✅ **Persistent** — characters stay between visits
- ✅ **Private** — nothing leaves the player's computer
- ✅ **No server costs** — the site is just static files
- ⚠️ **Per-browser** — if a player switches devices, their characters don't follow
- ⚠️ **Per-domain** — a character on `mycampaign-grimoire.netlify.app` won't show up if you change the URL later

**For backups and device transfers**, the app has built-in **Export** and **Import** buttons (top right of the sheet) that save/load characters as JSON files. Players should export their characters periodically — especially before clearing browser data.

## Files

- `src/CharacterSheet.jsx` — the main component (everything is in here)
- `src/main.jsx` — React entry point
- `index.html` — page shell
- `vite.config.js` — build configuration
- `package.json` — dependencies

## License

Use this however you like for your own games. The D&D 3.5 rules content is from the System Reference Document (SRD), released under the OGL.
