<p align="center">
  <img src="docs/images/icon.png" alt="wenren 的 3D 形象" width="148">
</p>

<h1 align="center">wenren-site</h1>

<p align="center"><strong>个人网站 <a href="https://wenren.cc">wenren.cc</a> 的源代码。</strong></p>

<p align="center">
  基于我开源的模板 <a href="https://github.com/shaun17/PageComet">PageComet</a>：用 Notion 写，生成静态网页，托管在 Cloudflare Pages。<br>
  这个仓库在模板之上加了 3D 形象、首页贴纸和 Skills 发布页。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Astro-7-BC52EE?style=flat-square&logo=astro&logoColor=white" alt="Astro 7">
  <img src="https://img.shields.io/badge/Three.js-0.185-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js 0.185">
  <a href="https://github.com/shaun17/wenren-site/actions/workflows/fixture-ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/shaun17/wenren-site/fixture-ci.yml?branch=main&style=flat-square&label=tests" alt="测试状态"></a>
  <img src="https://img.shields.io/badge/license-MIT-34C759?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <a href="https://wenren.cc">访问网站</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#3d-形象">3D 形象</a> ·
  <a href="#skills">Skills</a> ·
  <a href="#发布">发布</a>
</p>

## wenren-site 是什么？

这里是 wenren.cc 的完整代码。文章和流水账写在 Notion 里，构建时读取并生成静态网页；3D 模型、贴纸和 skill 文件直接放在仓库里。

<p align="center">
  <img src="docs/images/home.png" alt="wenren.cc 首页" width="800">
</p>

**想搭一个类似的网站，请用 [PageComet](https://github.com/shaun17/PageComet)**，它不含我的个人内容，配置说明也更完整。可以把仓库链接发给 Coding Agent，让它按[安装部署清单](https://github.com/shaun17/PageComet/blob/main/docs/agent-deploy.md)执行，只在 Notion、Cloudflare 授权和个人资料处需要你参与。

## 功能

- **3D 形象**：点首页标题里的 “wenren” 进入。人物的眼睛跟着鼠标移动，可以左右拖动转身，向下滚动会看到履历、作品和文稿。
- **首页贴纸**：八张可以随意拖动、叠放的贴纸，点一下会以随机速度旋转，每次换一个方向。也可以用键盘操作。
- **Skills 发布页**：展示我公开的 Claude Code skill，网页给人看，纯文本清单给 agent 用 `curl` 读取。
- **四栏内容**：职业经历、个人作品、文稿、流水账，来自两个 Notion 数据库。
- **模板自带的能力**：媒体本地化、外链摘要、Mermaid 图表、深色模式、发布前密钥扫描等，见 [PageComet 的功能说明](https://github.com/shaun17/PageComet#功能)。

## 页面

| 地址 | 内容 | 来源 |
|---|---|---|
| [`/`](https://wenren.cc/) | 首页：标题、贴纸、简介和四栏目录 | `site.config.mjs`、Notion |
| [`/career/`](https://wenren.cc/career/)、[`/works/`](https://wenren.cc/works/)、[`/writing/`](https://wenren.cc/writing/) | 三个文章栏目，每篇文章有独立页面 | Notion 文章数据库 |
| [`/journal/`](https://wenren.cc/journal/) | 流水账时间线 | Notion 流水账数据库 |
| [`/avatar/`](https://wenren.cc/avatar/) | 3D 形象与个人介绍 | 仓库、Notion |
| [`/skills/`](https://wenren.cc/skills/) | skill 列表与安装说明 | `public/skills/` |

## 安装

需要 Git 和 Node.js 22.13 或更高版本。下面的命令不需要任何账号：

```sh
git clone https://github.com/shaun17/wenren-site.git
cd wenren-site
npm ci
npm run dev:fixture
```

文章和个人信息会显示为虚构的 Alice，贴纸、3D 形象和 Skills 页面则与线上相同。

## 快速开始

使用真实内容需要两份不提交到 Git 的本机文件：

1. 准备 `site.config.mjs` 和 `.env`。新电脑上从 `site.config.example.mjs` 和 `.env.example` 复制后填写，并运行 `chmod 600 .env`。
2. 检查配置并启动：

   ```sh
   npm run validate:site-config
   npm run dev
   ```

首页标题必须以 `brand.name` 开头（不区分大小写），因为这一段会变成 3D 形象的入口，不符合时构建会报错。其余配置项的含义见 [PageComet 配置参考](https://github.com/shaun17/PageComet#配置参考)。

| 变量 | 说明 |
|---|---|
| `NOTION_TOKEN` | 只读 Integration 的密钥 |
| `NOTION_DATA_SOURCE_ID` | 文章数据库的 Data Source ID |
| `NOTION_JOURNAL_DATA_SOURCE_ID` | 流水账数据库的 Data Source ID |
| `ALLOW_EMPTY_SITE` | 保持 `false`，没有已发布文章时停止构建 |
| `CLOUDFLARE_PAGES_PROJECT` | Cloudflare Pages 项目名 |
| `CLOUDFLARE_API_TOKEN`、`CLOUDFLARE_ACCOUNT_ID` | 本机用浏览器登录时留空 |

## 内容维护

在 Notion 改完内容后，重新[发布](#发布)才会生效。字段名和类型不能改，否则构建会停止。

### 文章

四栏的固定键是 `career`、`works`、`writing`、`journal`，前三栏的文章放在文章数据库里：

| 字段 | 类型 | 规则 |
|---|---|---|
| `标题` | Title | 必填，最多 100 个字符。首页目录只显示冒号前的部分 |
| `Slug` | Text | 必填，网址的最后一段，全站不能重复 |
| `分类` | Select | 必填，`职业经历`、`个人作品` 或 `文稿` |
| `状态` | Select | 必填，只发布 `已发布`；下线改为 `归档` |
| `摘要` | Text | 必填，最多 200 个字符 |
| `发布日期` | Date | 必填 |
| `排序` | Number | 可选，0–9999，越小越靠前 |
| `置顶` | Checkbox | 可选 |
| `外部链接` | URL | 可选 |
| `GitHub 仓库` | URL | 可选，填仓库首页地址 |
| `标签` | Multi-select | 可选，只能用于文稿 |
| `封面` | Files & media | 可选 |

### 流水账

用流水账数据库的私有 Form 提交，填前四个字段即可：

| 字段 | 类型 | 规则 |
|---|---|---|
| `内容` | Title | 必填，显示为普通文字 |
| `补充内容` | Text | 可选，换行会分段 |
| `素材` | Files & media | 可选，图片、MP4 视频或常见音频；不支持 WebM |
| `嵌入链接` | URL | 可选，YouTube、Vimeo、Loom 会显示播放器 |
| `发布时间` | Date | 可选，补发旧内容时填写 |
| `创建时间` | Created time | 自动生成 |
| `隐藏` | Checkbox | 勾选后从网站撤下 |

## 3D 形象

<p align="center">
  <img src="docs/images/avatar-page.webp" alt="wenren.cc 的 3D 形象页面" width="800">
</p>

页面用 Three.js 显示一个约 6 MB 的 GLB 模型。只在有操作时渲染，画面静止后就停止。

| 情况 | 表现 |
|---|---|
| 正常访问 | 先显示海报，模型加载完成后替换 |
| 浏览器不支持 WebGL 2，或模型加载失败 | 保留同一人物的静态海报 |
| 系统开启“减弱动态效果” | 只显示静态海报，不下载模型 |
| 停留在首页 | 浏览器报告网络良好时，空闲后提前下载模型；其他情况等鼠标指向入口再下载。省流量模式和 2G 网络不提前下载 |

### 更换模型

1. 把新的 GLB 和四张海报放进 `public/3d/`。文件名末尾是文件 SHA-256 的前 12 位，换内容必须换文件名，因为这些文件会被浏览器长期缓存。
2. 在 [`src/config/spatial-avatar-assets.ts`](src/config/spatial-avatar-assets.ts) 更新路径，并同步更新 `tests/spatial-portrait.test.mjs` 里的断言。
3. 模型根级需要有 `EyeAimL` 和 `EyeAimR` 两个眼球节点，每个节点下包含完整的眼球部件，名称见 [`spatial-avatar-scene.ts`](src/lib/spatial-avatar-scene.ts) 的 `EYE_RIG_CONTRACTS`。缺少时页面会退回静态海报。

贴纸使用同样的命名方式，图片在 `public/stickers/`，位置和叠放顺序在 [`src/lib/home-sticker.ts`](src/lib/home-sticker.ts)。

## Skills

skill 的源码在 [shaun17/wenren-skills](https://github.com/shaun17/wenren-skills)，这个仓库只存放同步过来的副本。更新时先改源码仓库，再运行：

```sh
npm run sync:skills -- <wenren-skills 目录>
```

脚本会让 `public/skills/` 与源码仓库保持一致，源码里删除的文件也会一起删除。然后检查：

- 每个 skill 都有 `SKILL.md`，其中的 `name` 与目录名相同，并写了 `description`。
- 每个文件的最后一行是 `<!-- end: <skill>/<路径> -->`，agent 用它确认下载完整。

构建时会生成给 agent 读取的纯文本：

| 地址 | 内容 |
|---|---|
| [`/skills/index.txt`](https://wenren.cc/skills/index.txt) | 全部 skill 的简介和清单地址 |
| `/skills/<名称>/MANIFEST.txt` | 该 skill 的文件和保存位置 |
| `/skills/` 下不存在的地址 | 纯文本 404，附上可用的索引地址 |

## 发布

```sh
npm run cloudflare:login    # 每台电脑只需一次
npm run deploy
```

`npm run deploy` 依次跑测试、读取 Notion 生成网站、扫描密钥、上传到 Cloudflare Pages，任何一步失败都不会上传。在 macOS 上也可以双击 [`deploy.command`](deploy.command)。

发布后检查首页、文章、`/journal/`、`/avatar/`、`/skills/`，以及模型、两张静态海报和一个不存在的地址是否正常。GitHub Actions 只跑测试，不负责发布。

## 开发

提交前运行 `npm test`，它包含仓库边界检查、类型检查、示例构建、全部测试和产物检查。

### 与 PageComet 的关系

| 改动 | 提交到哪里 |
|---|---|
| 所有人都能用的功能和修复 | 先进 [PageComet](https://github.com/shaun17/PageComet)，再合并到这里 |
| 3D 形象、贴纸、Skills、个人内容和配置 | 只进这个仓库 |

合并模板更新：

```sh
git remote add upstream https://github.com/shaun17/PageComet.git    # 只需一次
git fetch upstream --prune
git merge upstream/main
```

两个仓库的 README 各自维护，合并时保留这里的版本。`npm run check:repository-boundary` 会检查个人功能的文件是否齐全，以及有没有误提交本机配置或构建产物。完整规则见 [`AGENTS.md`](AGENTS.md)。

### 目录结构

```text
public/3d/                    3D 模型与海报
public/stickers/              首页贴纸
public/skills/                从 wenren-skills 同步的文件
public/projects/              作品介绍用图
src/pages/avatar.astro        3D 形象页面
src/pages/skills/             Skills 页面与纯文本清单
src/lib/spatial-*.ts          3D 场景、加载与降级
src/lib/home-sticker.ts       贴纸的拖动与旋转
src/content/skills.ts         skill 的读取与校验
scripts/sync-skills.mjs       skill 同步脚本
docs/agent-deploy.md          随 PageComet 同步的部署清单
```

其余目录与 PageComet 相同，全部命令见 [PageComet 的开发说明](https://github.com/shaun17/PageComet#开发)。

## 当前限制

- 在 Notion 改完内容后不会自动更新网站，需要重新发布。
- 贴纸的位置不会保存，刷新后回到原处。
- 触屏设备没有鼠标，3D 人物的眼睛不会跟随。
- 更换模型需要符合约定的眼球结构，不能直接换成任意 GLB。

## 致谢

- 设计灵感来自 [Ryo Lu](https://ryo.lu/)。
- 3D 渲染使用 [Three.js](https://threejs.org/)。
- 字体使用 [Geist 与 Geist Mono](https://github.com/vercel/geist-font)，遵循 [SIL Open Font License 1.1](public/fonts/OFL.txt)。

## 许可证

代码使用 [MIT](LICENSE) 许可证，第三方说明见 [THIRD_PARTY_NOTICES](THIRD_PARTY_NOTICES)。
