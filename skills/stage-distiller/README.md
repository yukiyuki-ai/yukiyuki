# Stage Distiller

> Stage clarity before GTM.  
> 先判断阶段,再决定动作。

Stage Distiller 是一个开源 Claude Skill / agent prompt framework,帮助 AI builder 和 B2B SaaS founder 判断自己当前实际处在哪个创业阶段、缺什么证据、什么动作过早、下一步该验证什么。

Stage Distiller is an open-source Claude Skill / agent prompt framework that helps builders diagnose their actual startup stage, missing evidence, premature actions, and next validation step.

## Install

```bash
git clone https://github.com/<OWNER>/stage-distiller.git
cd stage-distiller
bash scripts/install.sh claude
```

手动安装路径:

| Environment | Path |
|---|---|
| Claude Code | `~/.claude/skills/stage-distiller/` |
| Cursor | `~/.cursor/skills/stage-distiller/` |
| Codex | `~/.codex/skills/stage-distiller/` |

Manual install: copy this repository into the skill directory for your agent environment.

## What is Stage Distiller?

很多 builder 以为自己需要 GTM,但其实还在定义 MVP。有些人以为自己在 PMF Search,但证据只是“朋友试过觉得不错”。Stage Distiller 的目标是把这些阶段拆开,避免用增长动作掩盖产品和市场判断的不确定性。

Many builders think they need GTM when they are still defining the MVP. Others think they are in PMF Search when the only evidence is friendly feedback. Stage Distiller separates these stages before recommending action.

## Framework

| Stage | Question |
|---|---|
| [Idea](framework/01-idea.md) | 问题是否真实、具体、值得解决? |
| [MVP Definition](framework/02-mvp-definition.md) | 最小可验证、可交付、可被理解的结果是什么? |
| [MVP Validation](framework/03-mvp-validation.md) | 有没有人愿意试用、等待、付费或投入时间? |
| [PMF Search](framework/04-pmf-search.md) | 哪个人群、场景和付费理由开始反复成立? |
| [GTM Test](framework/05-gtm-test.md) | 能不能用一个渠道重复找到相似客户? |
| [GTM Scale](framework/06-gtm-scale.md) | 哪些动作可以被系统化复制和放大? |

See [framework/overview.md](framework/overview.md) for the full map.

## Why it exists

<!-- YUKI: 这里 Yuki 写 8 年 B2B 经历 + 关停业务的判断 + 想把判断蒸馏给更多 builder 的初衷,200-300 字。 -->

## Usage

Example invocation:

```text
我做了一个 AI 简历优化工具,有 demo,3 个朋友试过觉得不错。
我准备开始投 Google Ads 找用户,你帮我看看应该怎么定预算。
```

Expected behavior:

1. The skill should not answer the budget question directly.
2. It should ask evidence-based follow-up questions.
3. It should identify whether the project is in MVP Validation, PMF Search, or GTM Test.
4. It should output a Stage Snapshot to `.stage-distiller/`.

## Output

Generated reports are saved in the caller project:

```text
.stage-distiller/
├── snapshot-<YYYYMMDD-HHmm>.md
├── full-report-<YYYYMMDD-HHmm>.md
├── action-plan-<YYYYMMDD-HHmm>.md
└── stage-deep-dive-<YYYYMMDD-HHmm>.md
```

## Sample reports

See [samples/](samples/) for anonymized examples and test outputs.

## Email / landing page form

The companion landing page can use Tally for email collection. Replace the placeholder Tally form URL in `yukiyuki.ai/stagedistiller.html` with your real form ID:

```html
https://tally.so/embed/YOUR_FORM_ID
```

No backend is required.

## About Yuki

<!-- YUKI: 8 行内的高密度自我介绍,带 Forbes 30u30 / WEF Global Shaper / 8-9 年 B2B / 50+ 项目 / Talentorg + GetMax 等 keyword。 -->

## Feedback

Please open an issue if:

- a diagnosis feels like generic ChatGPT advice;
- the stage detection missed an obvious misfire;
- the Snapshot is not actionable;
- a framework gate needs to be sharper.

## License

MIT. See [LICENSE](LICENSE).
