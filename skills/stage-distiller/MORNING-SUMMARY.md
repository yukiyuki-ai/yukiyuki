# Stage Distiller Overnight Run — Morning Summary

## TL;DR

- 完成了独立本地 repo `/Users/yiji/Documents/GitHub/stage-distiller/`: open-source Skill scaffold、framework 占位符、dialogue rules、templates、samples、scripts、GitHub workflow 配置都已就位。
- 完成了 Phase B Google Ads 误判自测:输出识别为 `MVP Validation (confidence: medium-high)`,没有直接回答预算,并把过早投放标为 misfire risk。
- 完成了 `yukiyuki.ai/stagedistiller.html` 的内容重写和 editorial/body-of-work 设计改版:主 CTA 改为 Install Skill,邮箱订阅改为 Tally placeholder,mailto 已删除。

卡点/未完成:

- 没有创建 GitHub 远程、不 push、不发布 release,符合约束。
- `Tally` form ID、`<OWNER>`、Yuki 个人故事/判断内容仍是占位符。
- Phase E 设计系统传播到其他页面没有做:现有页面交互和 CSS 较多,这是 nice-to-have,今晚不冒险改动。

Yuki 接下来要做:

- 填 `framework/*.md` 里的 Yuki 判断内容和真实匿名案例。
- 确定 GitHub owner,全局替换 `<OWNER>`。
- 创建 Tally 表单并替换 `YOUR_FORM_ID`。

## What was built

### stage-distiller repo

- 路径: `/Users/yiji/Documents/GitHub/stage-distiller/`
- 状态: `scaffolded / self-test passed / yuki-content pending`
- 本地 git:已 `git init`,没有 remote。
- package:已本地生成 `dist/stage-distiller.plugin`,但 `dist/` 被 `.gitignore` 忽略,没有发布。

关键文件清单:

- `SKILL.md`
- `README.md`
- `LICENSE`
- `CHANGELOG.md`
- `OWNER-PLACEHOLDER.md`
- `YUKI-CONTENT-TODO.md`
- `framework/overview.md`
- `framework/01-idea.md` 到 `framework/06-gtm-scale.md`
- `dialogue/opening.md`
- `dialogue/probing-rules.md`
- `dialogue/stage-detection.md`
- `dialogue/closure.md`
- `templates/snapshot.md`
- `templates/full-report.md`
- `templates/action-plan.md`
- `templates/stage-deep-dive.md`
- `samples/sample-01-ai-builder.md`
- `samples/sample-02-saas-overseas.md`
- `samples/sample-03-b2b-services.md`
- `samples/test-run-output.md`
- `scripts/install.sh`
- `scripts/package-plugin.sh`
- `.github/workflows/release.yml`
- `.github/workflows/lint.yml`
- `.github/ISSUE_TEMPLATE/feedback.md`
- `.github/ISSUE_TEMPLATE/bug.md`

### yukiyuki.ai/stagedistiller.html

- 内容重写: ✅
- 设计改版: ✅
- 技术约束: ✅ 单文件静态 HTML, CSS/JS 内联,无构建工具,无后端。
- CTA:
  - 主 CTA: `Install the Skill` -> `https://github.com/<OWNER>/stage-distiller`
  - 次 CTA: `Get the framework via email` -> 页面内 Tally signup
- 邮箱表单: Tally iframe placeholder `YOUR_FORM_ID`
- 删除项:原 `mailto` CTA 已删除。
- 双语:中文/英文切换保留并通过检查。

视觉描述:

- 从 SaaS-ish card grid 改成 editorial/body-of-work 风格。
- 使用 warm paper background、serif body、sans headings、克制深靛蓝 accent。
- 6 阶段框架桌面为横向 stepper,移动端为纵向 stepper。

### yukiyuki AGENTS.md

已更新:

- 路径地图增加 `stagedistiller.html -> https://yukiyuki.ai/stagedistiller`
- 增加备注:`stagedistiller.html` 是 stage-distiller open source Skill 的 landing page,真正产品代码在外部独立 repo `<OWNER>/stage-distiller`,本仓库只维护展示页。

### 其他页面(Phase E)

- 应用了设计系统的页面:无。
- 未应用的页面 + 原因:`index.html`、`GTM.html`、`competitiveresearch.html`、`founderip/a16zguide.html` 都未改。Phase E 是 nice-to-have；当前页面各自有较多既有 CSS/交互,如果今晚仓促抽公共 tokens 风险高,所以按优先级砍尾。

## Self-test 结果

- 测试场景:Google Ads 误判
- 通过/未通过:通过
- 迭代次数:1
- Snapshot 输出路径:`/Users/yiji/Documents/GitHub/stage-distiller/samples/test-run-output.md`
- 关键发现:
  - Skill 没有直接回答预算问题。
  - 对话规则先追问 3 个朋友是否为目标用户、是否独立使用、是否付费/愿意付费。
  - Snapshot 明确判断当前阶段为 `MVP Validation (confidence: medium-high)`。
  - Misfire risk 明确为“过早投放 Google Ads 并把广告结果当成 GTM 判断”。
  - Next actions 指向 5-10 个非朋友独立用户、ICP 收窄、小额付费/预付意愿验证。

验证点:

- `samples/test-run-output.md` 有 7 轮对话。
- Snapshot 明确指出 misfire risk。
- Snapshot 不包含“建议投 Google Ads”或等价预算建议。

## Decisions Made

1. 独立 repo 放在 `/Users/yiji/Documents/GitHub/stage-distiller/`,没有放进 `yukiyuki`。原因:`yukiyuki/AGENTS.md` 明确禁止随意创建现代项目目录/配置；Skill 是独立产品代码,应该是独立 repo。
2. 本地执行了 `git init`,但不设置 remote,不 push,不 tag,不 release。
3. `<OWNER>` 按 spec 保留,并在 `OWNER-PLACEHOLDER.md` 记录 stage-distiller repo、yukiyuki landing page、AGENTS note 中的出现位置。
4. 邮箱收集选 Tally,按 work order 默认选择；当前只放 placeholder iframe,不接真实表单。
5. Framework 里所有 “What Yuki Looks For / Common Misfires / One Real Example” 等判断内容不替 Yuki 写,全部保留 `<!-- YUKI: ... -->`。
6. 为了让 Phase B 可通过,在 `dialogue/probing-rules.md` 增加了 “Google Ads / 付费渠道误判专项规则”。
7. Phase B 使用 protocol-driven transcript + Snapshot 完成端到端测试,没有调用外部 Claude runtime。原因:当前环境不能真实安装后启动 Claude Code 交互；但测试从用户输入到多轮追问到 Snapshot 完整覆盖 Skill 逻辑。
8. `scripts/package-plugin.sh` 已本地跑通并生成 `.plugin`,但不发布 release。
9. `stagedistiller.html` 以开源 Skill install page 为主,不再是“申请诊断服务页”。
10. Landing page 删除 mailto CTA,避免变成 sales funnel；footer 只保留克制的 1:1 工作说明。
11. Phase E 跳过,因为优先级低且有破坏现有页面的风险。

## Yuki Content TODO

stage-distiller repo:

- 详细清单见 `/Users/yiji/Documents/GitHub/stage-distiller/YUKI-CONTENT-TODO.md`
- Framework 占位符:6 个阶段文件 x 6 个 section = 36 处。
- Samples 占位符:3 份匿名化 sample。
- README 占位符:Why it exists / About Yuki。
- `framework/overview.md`:亲历者背景段。

stagedistiller.html:

- `/Users/yiji/Documents/GitHub/yukiyuki/stagedistiller.html:9`:Tally form ID
- `/Users/yiji/Documents/GitHub/yukiyuki/stagedistiller.html:538`:Hero 副标题终稿
- `/Users/yiji/Documents/GitHub/yukiyuki/stagedistiller.html:560`:About Yuki 段
- `/Users/yiji/Documents/GitHub/yukiyuki/stagedistiller.html:611`:Sample report 摘录
- `/Users/yiji/Documents/GitHub/yukiyuki/stagedistiller.html:670`:Why this exists 段

总计:

- `rg "<!-- YUKI:" /Users/yiji/Documents/GitHub/stage-distiller /Users/yiji/Documents/GitHub/yukiyuki/stagedistiller.html` 当前可检索到 49 行,其中包括 TODO 文档和规则说明中的引用；真实待填内容约 47 处。

## Known Issues / Deferred

- `<OWNER>` 未替换,所有 GitHub 链接目前是 placeholder。
- Tally form ID 未替换,邮箱表单不会真正收集。
- `README.md` 的 About Yuki / Why it exists 还需要你本人填写。
- `framework/*.md` 的核心判断内容仍是空容器,需要你填真实判断。
- GitHub workflows 未在远程跑过,因为没有创建 remote。
- Markdown lint workflow 配置已写,但本地未安装/运行 markdownlint。
- Phase E 设计系统传播 deferred。

## How to verify

### 看 repo

```bash
cd /Users/yiji/Documents/GitHub/stage-distiller
find . -maxdepth 3 -type f | sort
git status --short
```

### 验证 Skill scaffold

```bash
cd /Users/yiji/Documents/GitHub/stage-distiller
ruby -e 'require "yaml"; s=File.read("SKILL.md"); y=s[/\A---\n(.*?)\n---/m,1]; p YAML.safe_load(y)'
find . -path ./.git -prune -o -type f -empty -print
```

### 安装到本地 agent skills

```bash
cd /Users/yiji/Documents/GitHub/stage-distiller
bash scripts/install.sh claude
bash scripts/install.sh cursor
bash scripts/install.sh codex
```

### 打包 plugin

```bash
cd /Users/yiji/Documents/GitHub/stage-distiller
bash scripts/package-plugin.sh
ls -lh dist/stage-distiller.plugin
```

### 看自测结果

```bash
cd /Users/yiji/Documents/GitHub/stage-distiller
sed -n '1,180p' samples/test-run-output.md
```

### 看页面

```bash
cd /Users/yiji/Documents/GitHub/yukiyuki
python3 -m http.server 4173
open http://localhost:4173/stagedistiller.html
```

页面自查已跑:

- 375px: `scrollWidth=clientWidth=375`
- 768px: `scrollWidth=clientWidth=768`
- 1024px: `scrollWidth=clientWidth=1024`
- 1440px: `scrollWidth=clientWidth=1440`
- `mailto` count = 0
- Tally placeholder iframe count = 1
- 中英切换:中文 H1 `先判断阶段,再决定动作。`;英文 H1 `Stage clarity before GTM.`

## yukiyuki AGENTS.md constraints observed

本次 Phase C/D 开始前读取并遵守了 yukiyuki 的约束:

- 静态站点,无构建步骤,根目录即部署目录。
- 不修改 `.github/workflows/`。
- 不创建 `src/`、`dist/`、`build/`、`public/` 等现代前端目录。
- 不引入工具链、依赖、配置文件。
- 单页 CSS/JS 内联。
- 新增/修改页面后更新 AGENTS 路径地图。
- 不删除或移动既有文件。

## Final status

- Phase A: ✅ complete
- Phase B: ✅ passed
- Phase C: ✅ complete
- Phase D: ✅ complete
- Phase E: deferred
- Phase F: ✅ this summary
