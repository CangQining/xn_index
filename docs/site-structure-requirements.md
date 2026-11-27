# 站点目录结构重构需求文档

- 版本：v0.2
- 日期：2026-11-27
- 状态：关键决策已确认，待实施迁移
- 涉及范围：aozakining 公开站点（GitHub Pages）与陌路阅读归档（私有部署）

---

## 1. 背景

当前站点由多个互相独立的静态项目拼在一起：一个数据驱动的项目索引首页、一个旅行专栏、三个网页游戏和两个工具页。阅读归档属于私有内容，计划部署到带权限验证的独立服务器，不进入公开站点。

后续还会持续增加新页面、新游戏、新专栏。当前目录没有统一约定，新增内容时容易把文件散落在根目录，也不容易区分“公开内容 / 私有内容 / 内部文档 / 本地工具产物”。

因此需要先确定一套稳定的目录结构与新增流程，再实施迁移。

### 1.1 关键决策（2026-11-27 已确认）

| 决策项 | 结论 |
| --- | --- |
| 站点根目录 | 在 `c:\迅雷下载\` 下新建工作目录 `aozakining-site\`，作为 Git 仓库与 Pages 发布根 |
| 私有阅读归档 | 暂不移动，保留在 `c:\迅雷下载\陌路-阅读网页\`；它位于新仓库之外，天然隔离 |
| 专栏命名 | `luxing/` → `columns/travel/`，两篇文档改为 ASCII 文件名 |
| 游戏命名 | `minesweeper_falling/` → `games/tetris/`（原名称与实际内容不符） |
| 旧链接跳转 | 不需要；站点尚未对外分享 |
| 内部文档 | `docs/` 随站点公开（当前无敏感内容） |
| 项目说明 | 只增加根目录 `README.md`；各项目 README 可选，暂不做封面图 |

## 2. 目标与非目标

### 2.1 目标

1. **边界清晰**：公开内容、私有内容、内部文档、工具产物在物理上分开。
2. **易于扩展**：新增一个页面/游戏/工具时，只需要“新建一个目录 + 在项目清单里加一条”，不改首页样式和渲染逻辑。
3. **URL 可读且稳定**：公开页面使用小写 ASCII、短横线命名，兼容 GitHub Pages 的仓库子路径。
4. **私有内容默认不可发布**：阅读归档不进入公开仓库，不依赖“记得别提交”这种人为约束。
5. **迁移无损**：所有现有页面、游戏和文档都能正常访问，站内链接不断。

### 2.2 非目标

- 不引入前端框架、打包器或构建流程（保持纯静态，直接部署）。
- 不重写各游戏/工具的内部实现，只移动目录并修正入口链接。
- 不做视觉改版，首页整体风格保持不变。
- 不改变私有阅读站的功能与其鉴权方案。

## 3. 现状与问题

### 3.1 当前结构

现状文件全部位于 `c:\迅雷下载\`。重构后，公开内容会搬进新建的 `aozakining-site\`，私有阅读归档留在原处。

```text
c:\迅雷下载\
├── index.html                       # 首页（内联 CSS/JS/数据，约 800 行）
├── emj.html                         # 工具：EmojiCipher
├── spider.html                      # 游戏：扫雷
├── .nojekyll
├── .gitignore
├── luxing/                          # 专栏：目录名是拼音
│   ├── index.html
│   ├── 南京杭州4日行程_定稿版.html
│   └── 南京杭州行程导航图.html
├── mikutap_local/                   # 游戏：Mikutap
├── minesweeper_falling/             # 游戏：实际是俄罗斯方块，名字不符
├── 陌路-阅读网页/                     # 私有阅读归档
├── .screenshots/                    # 工具产物（空目录）
└── .trae-html-share-packages/       # 工具产物
```

### 3.2 主要问题

| 问题 | 影响 |
| --- | --- |
| 根目录同时放着入口、私有项目、游戏、工具和隐藏工具目录 | 新增内容时不知道该放哪；误提交风险高 |
| 私有阅读归档与公开站点在同一棵树里 | 只能靠 `.gitignore` 防泄漏，一次 `git add -f` 就可能公开 |
| 命名不统一：拼音、中文、下划线混用 | URL 不直观；`minesweeper_falling` 实际是俄罗斯方块，容易误解 |
| 单文件页面散落在根目录（`emj.html`、`spider.html`） | 没有固定入口；以后加资源文件无处安放 |
| 首页 CSS、JS、项目数据全部内联在一个 HTML 里 | 新增项目要读整份文件，容易改坏样式/逻辑 |
| 项目目录没有统一约定（入口名、资源目录、说明文件） | 每个新项目都要重新想一遍结构 |
| 内部文档没有存放位置 | 容易被当作站点页面发布，或散落在根目录 |

## 4. 约束条件

1. GitHub Pages 只托管静态文件；免费版站点必须公开，无法做访问控制。
2. 阅读页通过 `fetch` 读取相对路径的 `data/*.json`，目录必须整体移动，不能拆散。
3. 站点可能部署在 `https://<user>.github.io/<repo>/` 子路径下，所有站内链接必须使用相对路径。
4. 中文文件名在 URL 中会变成百分号编码，新目录统一使用 ASCII。
5. 私有阅读站由独立服务器做鉴权，鉴权必须覆盖 `data/*.json`，不能只保护入口页面。

## 5. 方案选择

| 方案 | 做法 | 优点 | 缺点 |
| --- | --- | --- | --- |
| **A. 根目录发布（推荐）** | 公开仓库根目录就是 Pages 发布根；私有内容移到仓库之外 | 零构建、零配置，直接 `Deploy from a branch` | 需要把私有目录真正移出去；`docs/` 等内部文件也会被发布 |
| B. `public/` + Actions | 只发布 `public/`，私有内容和文档放在外面 | 发布边界最严格，可按白名单发布 | 需要配置 GitHub Actions，维护成本更高 |

**建议先采用方案 A**。这个站点体量小、更新频率不高，零构建带来的维护收益更大；私有内容通过“移出公开仓库”来隔离，而不是靠忽略规则。发布根确定为新建的 `c:\迅雷下载\aozakining-site\`，`.git` 也初始化在这里。

如果以后站点文件明显增多、或需要在同一仓库里同时管理公开/私有内容，再迁移到方案 B。

## 6. 目标目录结构

### 6.1 公开仓库（GitHub Pages 发布根）

```text
c:\迅雷下载\aozakining-site\
├── index.html                       # 首页外壳（只保留结构，不再内联大量样式/数据）
├── .nojekyll
├── .gitignore
├── README.md                        # 站点说明与本地预览命令
├── assets/
│   ├── site.css                     # 首页样式
│   ├── site.js                      # 首页渲染、主题、导航高亮
│   └── icons.js                     # 首页图标集合
├── data/
│   └── projects.js                  # 项目清单：新增页面只改这里
├── columns/
│   └── travel/
│       ├── index.html               # 旅行专栏首页
│       ├── nanjing-hangzhou-itinerary.html
│       └── nanjing-hangzhou-map.html
├── games/
│   ├── mikutap/
│   │   ├── index.html
│   │   ├── css/
│   │   ├── data/
│   │   ├── images/
│   │   └── js/
│   ├── tetris/
│   │   ├── index.html
│   │   ├── css.css
│   │   ├── fall.1.43.js
│   │   ├── clear2.mp3
│   │   └── clear3.mp3
│   └── minesweeper/
│       └── index.html
├── tools/
│   └── emoji-cipher/
│       └── index.html
└── docs/
    └── site-structure-requirements.md
```

规则：

- 根目录只允许 `index.html` 一个 HTML 文件，其余页面都在分类目录内。
- 每个项目一个目录，入口统一叫 `index.html`。
- 每个项目自己的 CSS/JS/图片/音频放在项目目录内部，不放到全局 `assets/`，避免互相污染。
- `assets/` 和 `data/` 只服务首页，不存放具体项目资源。
- `docs/` 只放内部文档，不在站点导航中链接。

### 6.2 私有部分（公开仓库之外）

```text
c:\迅雷下载\陌路-阅读网页\        # 现状位置，本次不移动
├── index.html
├── covers/
└── data/
```

- 新仓库根在 `c:\迅雷下载\aozakining-site\`，阅读归档在它的上一层，不会被纳入仓库。
- 公开站点只通过 `PRIVATE_READER_URL` 外链访问，不复制任何阅读正文到公开仓库。
- 如果以后想统一命名，可以再迁移到专用私有目录（如 `c:\aozakining-private\reader\`），届时只需同步更新 `PRIVATE_READER_URL`。
- 注意：不要为了“看起来整齐”把阅读归档移进 `aozakining-site\`，那样会重新引入泄漏风险。

### 6.3 目录职责

| 路径 | 职责 | 是否发布 |
| --- | --- | --- |
| `index.html` | 首页入口 | 是 |
| `assets/` | 首页公共样式、脚本、图标 | 是 |
| `data/projects.js` | 全站项目清单与私有地址配置 | 是 |
| `columns/<column>/` | 专栏及其文章 | 是 |
| `games/<game>/` | 单个游戏及其资源 | 是 |
| `tools/<tool>/` | 单个工具及其资源 | 是 |
| `docs/` | 内部需求、设计、迁移记录 | 是（已确认可公开） |
| `c:\迅雷下载\陌路-阅读网页\` | 私有阅读归档（仓库之外） | 否 |

## 7. 命名与文件规范

1. 目录和文件统一使用**小写 ASCII + 短横线**：`emoji-cipher`、`nanjing-hangzhou-map`。
2. 不使用空格、下划线、中文；现有 `minesweeper_falling` 建议正名为 `tetris`。
3. 每个项目入口必须是 `index.html`，保证目录 URL 可直接访问。
4. 新增资源放在项目目录内部，路径保持相对引用，不写 `/xxx` 这类根路径。
5. 每个项目可选放一个 `README.md`，用 1–3 行说明：用途、入口、是否依赖外部服务。
6. 不再新增根目录散落的 `.html` 文件。
7. 私有项目命名同样遵循以上规则，放在私有根目录下。

## 8. 首页数据与渲染拆分（建议项）

现状：`index.html` 内联了全部 CSS、图标、项目数据和渲染逻辑。新增项目要在一大段脚本里找位置。

建议拆成三部分：

```text
assets/site.css      # 样式原样迁移
assets/icons.js      # 图标常量
assets/site.js       # 渲染、主题、滚动高亮
data/projects.js     # 站点数据
```

`data/projects.js` 建议使用全局变量，避免 `fetch` 和 `file://` 的限制：

```js
window.SITE_DATA = {
  privateReaderUrl: '',            // 私有阅读站地址，留空则显示“授权后访问”
  sections: [ /* 分区 */ ],
  projects: [ /* 项目清单 */ ]
};
```

新增项目时只改 `data/projects.js`，不需要动 `assets/site.js`。

## 9. 新增内容的操作流程

### 9.1 新增游戏

1. 新建 `games/<slug>/`，放入 `index.html` 和它自己的资源。
2. 在 `data/projects.js` 的 `projects` 中追加一条：

```js
{
  section: 'games',
  title: '新游戏',
  kind: 'GAME',
  desc: '一句话介绍',
  href: './games/new-game/',
  icon: 'block',
  glyph: '玩',
  theme: ['#0ea5e9', '#0369a1'],
  tags: ['休闲', '键盘/触屏']
}
```

3. 刷新首页即可，不需要改 CSS/JS。

### 9.2 新增工具

同 9.1，目录改成 `tools/<slug>/`，`section` 填 `tools`。

### 9.3 新增专栏或文章

1. 新专栏：`columns/<slug>/index.html`，在 `projects` 中加一条 `section:'column'` 的记录。
2. 专栏内新文章：把 HTML 放在专栏目录下，在专栏首页增加一张卡片。
3. 专栏文档的“返回专栏”链接使用同目录的 `index.html`。

### 9.4 新增私有项目

1. 在私有根目录建目录并部署到带鉴权的服务器。
2. 在 `data/projects.js` 中加一条 `private: true` 的记录，`href` 填私有地址。
3. 不把正文、图片、JSON 放进公开仓库。

## 10. 迁移映射

| 现在（`c:\迅雷下载\`） | 迁移后（`c:\迅雷下载\aozakining-site\`） | 备注 |
| --- | --- | --- |
| —（新建） | `aozakining-site/` | 新建工作目录，并初始化 Git |
| `index.html` | `index.html` | 保留在仓库根目录 |
| `emj.html` | `tools/emoji-cipher/index.html` | 单文件直接改名移动 |
| `spider.html` | `games/minesweeper/index.html` | 单文件直接改名移动 |
| `mikutap_local/` | `games/mikutap/` | 整个目录移动，内部不动 |
| `minesweeper_falling/` | `games/tetris/` | 整个目录移动，修正名称 |
| `luxing/` | `columns/travel/` | 整个目录移动 |
| `luxing/南京杭州4日行程_定稿版.html` | `columns/travel/nanjing-hangzhou-itinerary.html` | 改 ASCII 文件名 |
| `luxing/南京杭州行程导航图.html` | `columns/travel/nanjing-hangzhou-map.html` | 改 ASCII 文件名 |
| `陌路-阅读网页/` | 不移动 | 位于仓库之外，天然隔离；仅更新首页私有地址 |
| `.screenshots/` | 删除或移到仓库外 | 本地工具产物 |
| `.trae-html-share-packages/` | 删除或移到仓库外 | 本地工具产物 |

### 10.1 迁移后必须修改的链接

| 位置 | 修改内容 |
| --- | --- |
| 首页项目数据 | 5 个公开项目的 `href` 更新为新路径；私有阅读使用 `PRIVATE_READER_URL` |
| `columns/travel/index.html` | 两张文章卡片的 `href` 改为新文件名 |
| `columns/travel/*.html` 浮动返回条 | 同目录 `index.html` 不变，无需改 |
| `games/tetris/index.html` | 返回链接 `../` 改为 `../../index.html` |
| `games/minesweeper/index.html` | 返回链接 `../` 改为 `../../index.html` |
| 私有阅读 `index.html` | “项目索引”链接改为公开首页绝对地址或私有站首页 |

## 11. 链接与兼容策略

1. **相对路径优先**：所有公开页面使用 `./`、`../`，兼容 `https://<user>.github.io/<repo>/` 子路径部署。
2. **旧路径兼容**：经确认站点尚未对外分享链接，迁移不保留旧路径，也不需要跳转页。
3. 如果以后发现仍有外部引用，再按需在旧路径放一个极简跳转页：

```html
<meta http-equiv="refresh" content="0; url=../games/tetris/">
```

4. **私有阅读不设公开跳转页**，只在首页展示“私有归档”卡片，配置 `PRIVATE_READER_URL` 后外链。
5. 迁移后用本地 HTTP 服务逐页点击验证，避免相对路径遗漏。

## 12. 部署方案

### 12.1 公开站点

- 在 `c:\迅雷下载\aozakining-site\` 执行 `git init`，再推送到 GitHub 仓库。
- 仓库根目录部署到 GitHub Pages：`Settings → Pages → Deploy from a branch → main / (root)`。
- 仓库根目录保留 `.nojekyll`。
- 私有目录在仓库之外，`git ls-files` 中不应出现任何阅读归档文件。

### 12.2 私有阅读站

- 独立服务器 / 独立私有仓库部署。
- 鉴权必须覆盖 `index.html`、`data/*.json`、`covers/*` 等所有资源。
- 公开首页只保存外部地址，不保存正文。

### 12.3 内部文档

- `docs/` 默认会被 GitHub Pages 发布。已确认当前文档可以公开。
- 若以后写入敏感内容，再改为把 `docs/` 移到仓外，或采用方案 B 的白名单发布。

## 13. 验收标准

- [ ] 首页 5 个公开入口和 1 个私有入口全部正常展示。
- [ ] 旅行专栏首页、两篇文档、Mikutap、俄罗斯方块、扫雷、EmojiCipher 均可从首页一步到达。
- [ ] 所有页面无 404、无控制台报错。
- [ ] `git ls-files` 中不存在 `陌路-阅读网页/` 或任何阅读正文/JSON。
- [ ] 新增一个测试页面时，只需“新建目录 + 在 `data/projects.js` 加一条”，无需改首页 CSS/JS。
- [ ] 所有公开 URL 为小写 ASCII，无空格、无中文。
- [ ] 桌面（1440px）与移动端（390–500px）无横向溢出、无元素重叠。
- [ ] 私有阅读站独立部署后功能正常，公开站点不包含其内容。
- [ ] 仓库根目录（`aozakining-site/`）只包含公开内容，`陌路-阅读网页/` 不在其中。
- [ ] 本地 `python -m http.server` 预览与线上表现一致。

## 14. 实施顺序与回滚

### 14.1 实施顺序

1. **备份**：在迁移前对当前目录做一次完整副本。
2. **新建仓库根**：创建 `c:\迅雷下载\aozakining-site\`，`git init`，保留 `.nojekyll`。
3. **迁移公开内容**：把 `index.html`、`emj.html`、`spider.html`、`mikutap_local/`、`minesweeper_falling/`、`luxing/` 移动到新目录下的目标位置，修正所有链接。
4. **核对私有边界**：确认 `陌路-阅读网页/` 未进入新目录；首页私有入口保持可配置。
5. **拆分首页资源**（可选）：把 CSS/JS/数据拆到 `assets/`、`data/`，逐项回归。
6. **补充文档**：根目录 `README.md`，各项目可选 `README.md`。
7. **验收与部署**：本地逐页检查，再推送 GitHub Pages。

每一步单独提交，便于定位和回滚。

### 14.2 回滚

- 结构迁移阶段使用 Git 提交，出现问题可 `git reset --hard <上一个提交>`。
- 移动目录必须用 `git mv`，不要先删除再新建，避免历史断档。
- 私有目录本次不移动；如日后迁移，回滚时从备份复制回来，不要从公开仓库恢复。

## 15. 风险

| 风险 | 应对 |
| --- | --- |
| 相对路径遗漏导致 404 | 迁移后用本地 HTTP 逐页点击；可引入链接检查脚本 |
| 阅读页 JSON 路径失效 | 本次不移动阅读归档；若日后迁移，整个目录整体移动，不改内部相对结构 |
| 私有内容误提交 | 仓库根与私有目录物理分离；提交前用 `git ls-files` 审计 |
| 旧链接失效 | 已确认未对外分享，直接迁移 |
| GitHub Pages 缓存旧页面 | 部署后强刷；必要时等待几分钟 |
| 首页拆分引入回归 | 拆分为独立阶段，单独提交并逐项对比 |

## 16. 决策记录与后续可选事项

### 16.1 已确认

| 原问题 | 结论 |
| --- | --- |
| 站点根目录 | 在 `c:\迅雷下载\` 下新建 `aozakining-site\` |
| 私有阅读归档 | 暂不移动，保留在原处（仓库之外） |
| 专栏目录与文件名 | 接受 `columns/travel/` + ASCII 文件名 |
| 旧链接跳转 | 不需要 |
| `docs/` 是否公开 | 公开（当前无敏感内容） |
| 每个项目 README/封面 | 只加根目录 README；项目 README 可选，暂不做封面 |
| `minesweeper_falling` 改名 | 改为 `games/tetris/` |

### 16.2 后续可选

- 把阅读归档统一迁移到专用私有目录，并同步 `PRIVATE_READER_URL`。
- 站点规模变大后，从方案 A 迁移到方案 B（`public/` + Actions 白名单发布）。
- 为项目补封面预览图和单项目 README。

---

评审通过后，我会按第 14 节的顺序实施，并在每个阶段完成后给出可点击的验证清单。
