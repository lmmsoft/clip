# Agent Notes — clip

本仓库是 [clip.lmm333.com](https://clip.lmm333.com/) 的源站（mdBook 构建的文章剪藏站）。条目位于 `content/<yyyy>/<mm>/<dd>/<slug>/index.md`。

## 文章规范（2026-12-31）

### 1. Frontmatter 元数据

每个条目都以 YAML frontmatter 开头，必须齐全：

| 字段 | 含义 |
| --- | --- |
| `title` | 中文标题 |
| `date` | `YYYY-MM-DDT00:00:00+08:00`（写入当天的香港日期） |
| `draft` | 固定 `false`，本项目不使用草稿 |
| `taxonomies.tags` | 中文主题标签，沿用已有主题词 |
| `extra.source` | 原文 URL |
| `extra.hostname` | 原文域名 |
| `extra.author` | 作者（多人用顿号分隔） |
| `extra.original_title` | 原文标题 |
| `extra.original_lang` | 原文语言（`zh` / `en` 等） |

### 2. 开头元数据块（正文之前，固定顺序）

正文第一段之前依次放：

1. `## 与 AI 研发效能的相关性`：第一段先给判断（`**高度相关。**` / `**部分相关。**` / `**较低相关。**`），说明与 AI 研发效能的连接点，以及哪些数据只适用于原文组织、迁移时需要重新测量。
2. `**出处：** ...` 一行：媒体/平台、作者、发布日期、图片编号范围与图内语言、翻译或收录说明。
3. `原文链接：[原文标题](原文 URL)`：原文链接必须放在这里。可附补充链接（推文、作者主页、原文 PDF 等），用 ` · ` 分隔；链接较多时可以写成 `原文链接：` 后接无序列表。
4. `![封面｜中文说明](封面 URL)`：原文有封面图时放封面（微信图片用仓库本地相对路径，见下）。

正文（译文或全文）从封面图之后开始。**原文链接只放在文末是不允许的**；构建脚本也不再在文末自动追加原文链接。

2022–2024 年的历史条目（MarkDownload 时代）没有「与 AI 研发效能的相关性」段落，只在开头补了 `**出处：**` 和 `原文链接：` 两行。

### 3. 正文

- 逐段完整翻译或全文收录，不删改、不压缩成摘要。
- 图片按原文顺序插入：`![图 N｜中文说明](URL)`。
- 其他平台的图片直接外链原文托管地址；微信图片必须保存到仓库本地，见下节。
- 文末保留原文的致谢、参考资料等与内容相关的部分；无关的页脚和推荐文章不收录。

## 微信公众号图片（2026-12-31）

微信公众号文章（`mp.weixin.qq.com`，图片在 `mmbiz.qpic.cn`）的图片有防盗链，外链在站点上显示不出来。剪藏微信文章时必须把图片保存进本仓库，并用相对路径引用：

- 存放目录：`templates/archive/wechat-images/<slug>/`。封面命名 `cover.<ext>`，正文图按顺序命名 `01.<ext>`、`02.<ext>`……`templates/archive/` 构建时会复制到站点根目录，线上地址为 `/wechat-images/<slug>/<file>`。
- 条目里引用：`![图 1｜说明](../../../../wechat-images/<slug>/01.png)`（从 `content/<yyyy>/<mm>/<dd>/<slug>/index.md` 往上四级）。
- 下载时带浏览器 User-Agent 和 `Referer: https://mp.weixin.qq.com/`，核对 HTTP 200 与 content-type 后再写入。
- 参考样例：`content/2026/12/31/wuge-2026-year-review/`、`content/2026/12/28/scarcity-migration-2026-year-review/`。

## 发布

- 提交信息用 `ADD: <中文标题>`，推送到 `main` 后 Vercel 与 GitHub Pages 会自动构建。
- 剪藏流程的完整技能说明见 kb 仓库的 `translate-to-clip` 技能。
