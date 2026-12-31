# Agent Notes — clip

This repo is the source of [clip.lmm333.com](https://clip.lmm333.com/) (mdBook-based article clipping site). Entries live at `content/<yyyy>/<mm>/<dd>/<slug>/index.md`.

## WeChat article images (2026-12-31)

WeChat articles (`mp.weixin.qq.com`, images on `mmbiz.qpic.cn`) block hotlinking, so hotlinked images do not render on the site. When clipping a WeChat article, save its images into this repo and reference them with relative paths:

- Store images in `templates/archive/wechat-images/<slug>/`: `cover.<ext>` for the cover image, then `01.<ext>`, `02.<ext>`, … in article order. `templates/archive/` is copied to the site root at build time, so the files are published at `/wechat-images/<slug>/<file>`.
- Reference them from the entry: `![图 1｜说明](../../../../wechat-images/<slug>/01.png)` — four levels up from `content/<yyyy>/<mm>/<dd>/<slug>/index.md`.
- Download with a browser User-Agent and `Referer: https://mp.weixin.qq.com/`; verify HTTP 200 and the content type before saving.
- Existing examples: `content/2026/12/31/wuge-2026-year-review/`, `content/2026/12/28/scarcity-migration-2026-year-review/`.

Images from other platforms can stay as original hotlinked URLs.

## Other notes

- Entry format, frontmatter and the fixed opening follow the `translate-to-clip` skill in the kb repo.
- Publish: commit `ADD: <中文标题>` and push to `main`; Vercel and GitHub Pages build automatically.
