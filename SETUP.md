# Setup

Everything here goes into your profile repo: **`vipinofficial/vipinofficial`**.

```
vipinofficial/
├─ README.md
├─ assets/
│  ├─ hero-{dark,light}.svg              # banner
│  ├─ metrics-{dark,light}.svg           # impact strip
│  ├─ journey-{dark,light}.svg           # career timeline
│  ├─ stack-{dark,light}.svg             # isometric stack map
│  ├─ card-pest-{dark,light}.svg         # ─┐
│  ├─ card-devfrogs-{dark,light}.svg     #  │
│  ├─ card-supportbot-{dark,light}.svg   #  ├ project cards
│  ├─ card-browseragent-{dark,light}.svg #  │
│  ├─ card-ocr-{dark,light}.svg          #  │
│  ├─ card-facematch-{dark,light}.svg    # ─┘
│  └─ devfrogs-3d.gif                    # low-poly frog loop (283 KB)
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

## 4. Editing the graphics later

Every `assets/*.svg` is plain SVG — open any of them in a text editor.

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


## 5. Repo hygiene — the thing that actually limits this page

Of your public repos, most have **no description and no README**. The profile page can send
people to `Youtube_transcript_RAG` or `codestream-ai`, but when they land there's nothing to read,
and a visitor who clicks through to an empty repo trusts the profile less than one who never clicked.

Highest-value hour you could spend: add a one-line GitHub description and a 10-line README
(what it does, how to run it, one screenshot) to the six repos linked from the cards. The cards are
doing the selling; the repos have to close.

Two repos — `n8n` and `GaitSet-VK` — carry upstream project descriptions, so they read as clones
rather than your work. They aren't linked from the README, and I'd leave them that way.
