# Agent Instructions

本仓库是一个静态站点（yukiyuki.ai），通过 GitHub Actions 部署到 Azure Blob Storage 的 `$web` 容器，前面挂 Cloudflare 处理 CDN 与 URL rewrite。无构建步骤，仓库根目录即部署目录。

---

## 站点路径地图

下表是当前站点的目录结构与对应访问 URL。新增页面时按此约定放置；**新增/修改/删除页面后必须同步更新本表**。

| 仓库路径 | 访问 URL | 说明 |
|---|---|---|
| `index.html` | `https://yukiyuki.ai/` | 首页 |
| `GTM.html` | `https://yukiyuki.ai/GTM` | GTM 落地页 |
| `competitiveresearch.html` | `https://yukiyuki.ai/competitiveresearch` | 竞品研究 |
| `founderaicoach.html` | `https://yukiyuki.ai/founderaicoach` | Founder AI Coach |
| `founderaicoach/methodology.html` | `https://yukiyuki.ai/founderaicoach/methodology` | Founder AI Coach 方法论 |
| `founderaicoach/capabilities.html` | `https://yukiyuki.ai/founderaicoach/capabilities` | Founder AI Coach 能力全景图 |
| `founderaicoach/playbooks.html` | `https://yukiyuki.ai/founderaicoach/playbooks` | AI-native 团队 playbooks |
| `founderaicoach/operatingreview.html` | `https://yukiyuki.ai/founderaicoach/operatingreview` | Founder Operating Review 本地 demo |
| `ainative/organizationevolution.html` | `https://yukiyuki.ai/ainative/organizationevolution` | AI Native 组织进化论 |
| `stagedistiller.html` | `https://yukiyuki.ai/stagedistiller` | Stage Distiller 阶段诊断（外部开源 skill 展示页） |
| `founderip.html` | `https://yukiyuki.ai/founderip` | Founder IP hub |
| `founderip/a16zguide.html` | `https://yukiyuki.ai/founderip/a16zguide` | a16z 创始人指南 |
| `founderip/foundercontentos.html` | `https://yukiyuki.ai/founderip/foundercontentos` | Founder Content OS |
| `founderip/sourcetosignal.html` | `https://yukiyuki.ai/founderip/sourcetosignal` | Source to Signal 内容管线工作台 |
| `sharing/0424aimoneychain.html` | `https://yukiyuki.ai/sharing/0424aimoneychain` | 4/24 分享：AI Money Chain |
| `subscriptionrecovery/reddit.html` | `https://yukiyuki.ai/subscriptionrecovery/reddit` | Subscription Recovery Reddit 分析 |
| `viabravo/unionpaybrazil20260605.html` | `https://yukiyuki.ai/viabravo/unionpaybrazil20260605` | Via Bravo + UnionPay Brazil research brief（隐藏 noindex 页面） |
| `vibeknow/calculator.html` | `https://yukiyuki.ai/vibeknow/calculator` | Vibeknow 计算器 |
| `anytoken/calculator.html` | `https://yukiyuki.ai/anytoken/calculator` | Anytoken 计算器 |
| `anytoken/gtm.html` | `https://yukiyuki.ai/anytoken/gtm` | Anytoken GTM 看板 |
| `anytoken/reports/helicone.html` | `https://yukiyuki.ai/anytoken/reports/helicone` | Anytoken Helicone 竞品调研 |
| `anytoken/reports/litellm.html` | `https://yukiyuki.ai/anytoken/reports/litellm` | Anytoken LiteLLM 竞品调研 |
| `anytoken/reports/openrouter.html` | `https://yukiyuki.ai/anytoken/reports/openrouter` | Anytoken OpenRouter 竞品调研 |
| `anytoken/reports/portkey.html` | `https://yukiyuki.ai/anytoken/reports/portkey` | Anytoken Portkey 竞品调研 |

### 命名约定

- URL 与文件路径**严格一一对应**，去掉 `.html` 后缀即为 URL（由 Cloudflare rewrite 处理）。
- 一级目录 = 主题 / 产品线（如 `vibeknow/`、`anytoken/`、`founderip/`、`sharing/`）。
- 二级文件 = 具体内容（如 `vibeknow/reddit.html`）。
- 日期类内容用 `MMDD` 前缀（如 `sharing/0424aimoneychain.html`）。
- 文件名使用全小写，无空格、无下划线、无连字符（直接拼接，与现有风格保持一致）。

### 新增页面流程

1. 确定主题归属，放到对应一级目录下（不存在则新建）。
2. 文件名按现有风格命名，用 `.html` 后缀。
3. 在上面的路径地图表里追加一行记录路径与 URL。
4. 推送到 `main`，GitHub Actions 自动部署。
5. 如需在 Cloudflare 上做特殊 rewrite（默认规则覆盖不到的情况），**告知用户**，不要自行尝试处理。

---

## 部署机制（重要）

- 部署 workflow 文件 `.github/workflows/azure-static-web-apps-*.yml` **已经固定，不要修改**。
- 部署逻辑只有两步：rsync 按扩展名白名单暂存文件 → `az storage blob upload-batch` 一次性上传到 `$web` 容器。
- 无扩展名的友好 URL（如 `/competitiveresearch` 对应 `competitiveresearch.html`）由 **Cloudflare rewrite 规则**处理。**不要**在 workflow 里添加任何"上传无扩展名版本"的逻辑。
- 不要在 workflow 里为单个文件添加 `az storage blob upload` 步骤。所有文件都由 `upload-batch` 统一处理。
- 不要往 workflow 里加 stale blob 清理逻辑。已下线文件的清理是一次性手动操作，不应进入 CI。

### 修改 workflow 的红线

如果你（agent）认为 `.github/workflows/` 下的部署脚本需要修改，**先停下来询问用户**，说明你想改什么、为什么。不要自行修改。

### 新增资源类型

- 当前 rsync 白名单覆盖：`html`、`css`、`js`、`mjs`、`jpg/jpeg/png/gif/webp/svg/ico`、`pdf`、`xlsx/xls`、`woff/woff2`。
- 如果要加入白名单之外的扩展名，**告知用户**由用户决定是否在 workflow 中加入，不要自行修改 workflow。

---

## 仓库结构与文件放置规则

### 文件放置红线

**不要**在仓库里随意创建以下东西：

- `src/`、`dist/`、`build/`、`public/`、`assets/` 等"现代前端项目"目录。本仓库是**纯静态站点，没有构建步骤，根目录就是部署目录**。
- `docs/`、`notes/`、`scratch/`、`tmp/`、`archive/` 等堆放杂物的目录。
- `README.md`、`CONTRIBUTING.md`、`CHANGELOG.md` 等元文档，除非用户明确要求。
- 任何配置文件（`package.json`、`tsconfig.json`、`.prettierrc`、`vite.config.*` 等），除非用户明确要求引入对应工具链。

**不要**重命名或移动现有目录与文件。如果认为某个文件的位置或命名不合理，**先询问用户**。

**不要**在页面 HTML 旁边丢辅助文件：

- 不要为单个页面建 `xxx/` 子目录把 HTML 改名成 `index.html` 再塞 CSS/JS 进去，除非用户明确要求。
- 单页所需的 CSS/JS 优先内联在 HTML 里，与现有页面风格保持一致。
- 共享资源放对应类型的子目录（如 `images/`、`fonts/`），但**只在确实需要复用时才创建**。

### 静态资源

- 图片、字体、PDF、xlsx 等可与 HTML 同目录共存，或放在专门的 `images/`、`fonts/` 子目录下。
- 资源命名保持全小写无空格，与 HTML 命名风格一致。
- 大文件（>10MB）走 LFS 前先询问用户，本仓库 workflow 当前 `lfs: false`。

### 临时文件与产物

- 任何中间产物、调试文件、`.bak`、`.old`、`*.tmp` 一律**不提交**。
- 草稿文件用 `*.scratch`、`*.draft.*` 等模式命名（这类模式应在 `.gitignore` 里忽略）。
- 不要把数据处理脚本（Python / Node 等）的中间输出留在仓库里。

### 删除文件

不要主动删除任何已存在的文件或目录。如果认为某文件应该删除，**先询问用户**。如果用户确认删除，记得同步更新上面的路径地图表。

---

## 不确定时的默认行为

如果你（agent）不确定一件事该怎么做，**优先停下来询问用户**，描述你的理解、你想做什么、为什么。具体包括但不限于：

- 不确定一个文件该放哪
- 想新建一个不在现有约定里的目录
- 想修改 workflow 或 Cloudflare 相关配置
- 想引入新的工具链、依赖、构建步骤
- 想删除或移动任何已存在的文件

不要凭直觉操作。多问一次的成本远低于改坏一次的成本。

---

## Agent 协作约定(Codex / Claude 一起用)

本仓库可能由多个 AI agent(Codex、Claude 等)协作。把**执行**交给 agent,把**判断与审查**留在闸门上。

### 可以直接交给 agent 执行

- 范围清楚、可验证、爆炸半径小的任务:加页面、改局部逻辑、写工具函数、按现有风格扩展。
- 有明确验收标准(跑得起来 / 页面对了 / 测试过),结果可客观判断。

### 必须先停下来问用户(不要盲自执行)

- 架构决策:技术选型、目录结构、是否引入依赖或构建步骤。
- 不可逆 / 高风险:动 `.github/workflows/` 部署脚本、删除或移动文件、改 Cloudflare / 线上配置、密钥、与钱相关的逻辑。
- 跨文件的大改 / 重构;安全相关(认证、权限、用户数据)。

(以上多数已在本文件「文件放置红线」「部署机制」「不确定时的默认行为」里列明,此处统一重申。)

### 协作纪律

- **改动一律走分支,不要直接 push 到 `main`**——`main` 一推送即触发线上部署。
- **所有改动必须可 diff、可回滚**;让用户(或另一个 agent)过一遍 review 再合并。
- **任务切小、附验收标准**:指令越像验收单,执行越可靠;越含糊越容易跑偏。
- **生产 + 审查双层**:鼓励一个 agent 实现、另一个 agent 交叉审(self-review 易有盲点)。
- 碰到本文件列出的任何红线,**先停下来问用户**,不要自行处理。

---

## 提交风格

- 提交信息用简短的中文或英文均可，单行即可，不需要 conventional commits 前缀。
- 一次提交聚焦一件事，不要把"加新页面"和"调整 workflow"塞在同一个 commit。

---

## 当前状态与遗留问题（更新于 2026-06）

### 已上线
- **首页 `index.html`** 与 **`founderaicoach.html`** 已重设计上线，二者为协调的一对：
  - 风格：冷静极简 + **暖金重点色 `#C98322`**（向日葵色）。冷灰底、大留白、sans 为主。
  - 背景：极淡点阵底纹 + 缓慢漂移的暖色光晕 + 极低透明度的「小猪 / 向日葵」线稿水印（均为原创内联 SVG）。
  - 动效：首屏入场（transition + `body.is-loaded`，非 keyframe，保证不播放时也可见）、列表/卡片滚动错峰、标题 `building with AI` 流光；全部受 `prefers-reduced-motion` 保护。
  - 顶部导航：**吸顶 + 毛玻璃**（滚动出现分隔线），左上 wordmark 用线稿小猪 logo。
  - 首页信息结构：Hero → 最近（含 Money in Motion）→ Founder AI Coach → 连接。**已移除首页旧的 Field Work 区块**（同类成果在 Founder AI Coach 页的 "Selected field work" 保留）。
- 设计 token（`--accent` 等）与 CSS/JS 全部**内联在各页 `<style>`/`<script>`**，无构建、无框架，继续保持此约定。

### 遗留问题（待办）
1. **Money in Motion 社媒图未提交**：「连接」区的 Money in Motion 卡片引用 `assets/moneyinmotion-channels.jpg`，该图尚未放入仓库。缺失时弹窗会优雅降级为「文字 + 访问 moneyinmotion.xyz 链接」。把图放进 `assets/` 后即自动显示（如为 PNG 需同步改 `index.html` 里的扩展名）。
2. **`stagedistiller.html` 仍是早期旧样式**，未跟随新设计；后续可单独重设计成同一套语言。
3. **路径大小写以 main 为准**：历史上本地分支曾用 `Vibeknow/`、`ClawWallet&Anytoken/` 及大写命名，但线上 `main` 实际为**小写** `vibeknow/`、`anytoken/`。Azure Blob **大小写敏感**，内部链接一律使用 main 的小写路径，避免 404。

### skills/ 目录（Founder AI Coach 内核）
- `skills/`（competitive-research、stage-distiller）是 Founder AI Coach 背后的可复用 AI skill 源码，由原独立仓库 `yukiyuki-ai/distilled-yuki` 合并而来。
- 这些是 `.md` / 脚本，**不在部署白名单内，不会作为网页发布**；对外展示页仍是 `founderaicoach.html` / `stagedistiller.html` / `competitiveresearch.html`。如需让 skill 在站点可浏览，需另做 HTML 页。
- `skills/stage-distiller/.github/` 是嵌套目录，**不会**触发 GitHub Actions（只有仓库根 `.github/workflows/` 会运行）。

### 维护提示
- 改首页内容（最近条目、Founder AI Coach 文案/技能、连接频道、二维码弹窗）主要改 `index.html` 内 `<script>` 里的数据数组（`latestItems` / `coachData` / `channelItems` / `translations`），不是改骨架 HTML。
- 中英文混排的导航需保持 `line-height: 1` + 居中对齐，否则中文项会比英文项略低。
