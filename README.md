# myspaceafterparty

Website for the **myspaceafterparty** collective. A Y2K / Windows-98-style desktop, themed for raves & afterparties.

## What this is

A single self-contained `index.html` — no build step, no server, no framework. It renders a retro desktop with draggable windows:

- **events** — `new` / `past` tabs; click an event to see its **pictures** and **comments**
- **about us**, **music**, **contact us** — info windows
- **admin login** (Start menu) — lets admins add events and upload event photos

### Admin

Start menu → **admin login**. Admins can add events, upload pictures, and delete photos/comments.

> ⚠️ **The login is client-side only — it is not real security.** The password lives in the page source and anyone can read or bypass it. Likewise, uploaded photos and comments are stored in each visitor's **own browser** (`localStorage`), so they are *not* shared between people or devices. This is fine as a template/prototype. For a real shared gallery + protected login you need a backend (e.g. Supabase or Firebase).

## Edit it

Open `index.html` in any editor.

- **Default events** — edit the `DEFAULT_EVENTS` array in the `<script>`.
- **About / contact / music text** — edit the matching `<div class="window" ...>` blocks.
- **Colors** — change the `:root` CSS variables at the top of the `<style>` block.

Open the file in a browser to preview; refresh to see changes.

## Deploy (free, HTTPS)

Any static host works:

- **Cloudflare Pages** — connect the repo, build command empty, output dir `/`.
- **Netlify** — drag-and-drop the folder or connect the repo.
- **GitHub Pages** — repo Settings → Pages → deploy from `main`.
