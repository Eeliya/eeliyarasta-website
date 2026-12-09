# eeliyarasta.com

Personal site of **Eeliya Rasta**: portrait & editorial photography (Fujifilm X100V) first,
websites and DIY projects second.

This repo is the site only: its content, photos, theme and config. The engine (templates,
build, the visual editor) is [ewcms](https://github.com/EverythingWidget/ewcms), a dependency
pinned by tag in `package.json`; its README documents the content shape, the layout, widgets,
animations and the editor.

```
content/en/               ← all text, pages, sources, settings (JSON)
media/                    ← source photos (ewcms images → public/media, git-ignored)
theme/                    ← none: ewcms's theme as is (a theme/ would layer on it: tokens.scss, fonts.scss, overrides.scss, theme.json)
public/                   ← fonts, favicon (copied as is)
ewcms.config.mjs          ← where the folders are
functions/api/contact.js  ← the contact form (Cloudflare Pages Function, from ewcms)
.env.example              ← R2 keys for the editor's uploads (copy to .env.local)
```

```bash
bun install
bun run dev            # http://localhost:5173 (hot reload); the editor: http://localhost:5173/?edit
bun run build          # → dist/
bun run preview        # serve dist/ on http://localhost:4173
bun run check          # content + theme/JS lint (the pre-push hook runs it)
bun run check:links    # after a build: every internal link in dist/ points at a file
bun run images         # media/ → public/media (dev and build run it first)
bun run publish-media  # media/ photos → Cloudflare R2 (.env.local)
```

Requires Bun 1.4 or newer (https://bun.sh). Delete `package-lock.json` before the first `bun install`.

**With ewcms checked out next to it** (the `ewcms-dev` workspace, see ewcms's README "Working on
ewcms and a site together"): `bun install` at the workspace root links `node_modules/ewcms` to
the local `ewcms/` folder, so engine edits show up in `bun run dev` right away, no link step.

**Upgrading ewcms:** change `#v0.1.1` in `package.json` to the new tag, `bun install`, commit
`package.json` and `bun.lock`.

## Deploy

Cloudflare Pages: build command `bun run build`, output directory `dist`. `dist/_redirects` and
`functions/` (the contact form: `RESEND_API_KEY`, `CONTACT_TO`, `CONTACT_FROM`, optional
`TURNSTILE_SECRET_KEY`, see `.env.example`) work as before. `bun install --frozen-lockfile` fetches ewcms from GitHub,
so the build needs read access to `EverythingWidget/ewcms`.
