# Setup

Everything here goes into your profile repo: **`vipinofficial/vipinofficial`**.

```
vipinofficial/
├─ README.md
├─ assets/
│  ├─ hero-dark.svg          # banner, dark theme
│  ├─ hero-light.svg         # banner, light theme
│  └─ devfrogs-3d.gif        # low-poly frog loop (283 KB)
├─ docs/
│  └─ index.html             # interactive Three.js scene -> GitHub Pages
└─ .github/workflows/
   ├─ profile-3d.yml         # daily 3D contribution calendar
   └─ snake.yml              # contribution snake (dark + light)
```

## 1. Allow Actions to commit

**Settings → Actions → General → Workflow permissions → "Read and write permissions" → Save.**
Both workflows push generated SVGs back into the repo, so without this they fail.

## 2. Run the workflows once, manually

**Actions → `profile-3d` → Run workflow.** Then the same for `snake`.
Scheduled runs only start after a workflow has run at least once.

> Until `profile-3d` finishes its first run, the "Contribution graph, in 3D"
> image in the README is a broken link — the file it points at
> (`profile-3d-contrib/profile-green-animate.svg`) doesn't exist yet.
> Either run the workflow before you push the README, or comment that
> `<img>` out for a few minutes.

To include private repo activity in the calendar:
**Profile settings → Public profile → "Include private contributions on my profile".**

Other palettes land in the same folder if you prefer one — swap the filename in the README:
`profile-night-view.svg`, `profile-season-animate.svg`, `profile-gitblock.svg`.

## 3. Turn on GitHub Pages for the 3D scene

**Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, Folder: `/docs` → Save.**

Because the repo name matches your username, this publishes at the **root** of your
Pages domain:

```
https://vipinofficial.github.io/
```

That is the URL the frog GIF links to in the README. Give it a minute or two after
the first save.

## 4. Editing the banner later

`assets/hero-*.svg` is plain SVG — open it in any text editor.

- **Colours** — `#7C6CFF` (violet) and `#2DD4A7` (mint) are the only two accents; the block
  faces are generated from a gradient between them.
- **Text** — the `<text>` elements near the bottom of the file, under `<!-- typography -->`.
- **Motion** — the `@keyframes` block in `<style>`. It already honours
  `prefers-reduced-motion`, so it freezes for anyone who's asked their OS to reduce motion.

The banner uses a system font stack rather than a webfont, because SVGs loaded through
GitHub's image proxy can't fetch external fonts. It renders in Inter where that's installed
and falls back to Segoe UI / system-ui elsewhere.

## Why there's no real 3D in the README itself

GitHub's Markdown renderer strips `<script>`, `<style>`, `<canvas>` and `<iframe>`, and SVGs
are loaded as images, which blocks JavaScript inside them too. CSS keyframes and SMIL *inside*
an SVG still run, which is what the banner uses. Anything genuinely interactive has to live
off-README — hence `docs/index.html` on Pages.
