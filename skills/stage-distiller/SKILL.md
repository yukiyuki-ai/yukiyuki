---
name: stage-distiller
description: |
  (EN) Diagnose what startup stage you are actually in (Idea / MVP Definition / MVP Validation / PMF Search / GTM Test / GTM Scale), what evidence you are missing, what action is premature, and what to validate next. Designed for AI builders and B2B SaaS founders. Triggers on: stage diagnosis, am I in PMF, should I start GTM, stage clarity, founder stage, validation gate.
  (中) 判断你的创业项目实际处在哪个阶段(Idea / MVP Definition / MVP Validation / PMF Search / GTM Test / GTM Scale),缺什么证据、什么动作过早、下一步该验证什么。为 AI builder 和 B2B SaaS 创业者设计。触发词:阶段判断、PMF、要不要开始 GTM、阶段诊断、创业阶段、验证门槛。
version: 0.1.0
author: Yuki Liu (yukiyuki.ai)
license: MIT
---

# Stage Distiller

## What this skill does

Stage Distiller 是一个多轮创业阶段诊断 skill。它不会直接回答“我要不要投广告”“下一步怎么增长”“预算怎么定”这类表层问题,而是先判断你实际处在哪个阶段:Idea / MVP Definition / MVP Validation / PMF Search / GTM Test / GTM Scale。它会追问已经发生的用户事实、证据强度、付费/留存/转介绍信号,最后产出一份 Stage Snapshot:当前阶段、缺什么证据、什么动作过早、下一步该验证什么。

This skill conducts a multi-turn diagnostic conversation to determine which startup stage you are actually in, what evidence is missing, which action is premature, and what to validate next. It is designed for AI builders, B2B SaaS founders, and productized-service builders who are confusing MVP, PMF, and GTM work.

## When to invoke

Use this skill when the user asks or implies:

- “我现在应该做什么?”
- “我是不是有 PMF?”
- “我该不该开始 GTM / outbound / ads / launch?”
- “我的 MVP 怎么定义?”
- “我有 demo,接下来是不是该推广?”
- “用户反馈不错,但我不知道下一步怎么走。”
- “帮我判断当前阶段。”
- “Should I start GTM?”
- “Am I ready to scale acquisition?”

## How it works

1. Load `framework/overview.md` and all six stage files in `framework/` to internalize the stage framework.
2. Load `dialogue/opening.md` and start with the user’s first question. The first turn should ask only one open question unless the user already provided enough context.
3. Apply `dialogue/probing-rules.md` to decide when to ask follow-up questions and what to probe. Prioritize evidence, concrete users, past behavior, and cost of non-action.
4. Use `dialogue/stage-detection.md` continuously as a confidence model. Do not treat stage diagnosis as yes/no.
5. After 8-15 turns, or when enough signal is gathered, produce a Snapshot using `templates/snapshot.md`.
6. Save the Snapshot to `.stage-distiller/snapshot-<YYYYMMDD-HHmm>.md` in the caller’s project.
7. Append the three continuation options from `dialogue/closure.md`.
8. If the user asks to continue, generate the corresponding artifact with `templates/full-report.md`, `templates/action-plan.md`, or `templates/stage-deep-dive.md`, and save it to `.stage-distiller/`.

## Output location

All generated reports should be saved inside the caller project:

```text
.stage-distiller/
├── snapshot-<YYYYMMDD-HHmm>.md
├── full-report-<YYYYMMDD-HHmm>.md
├── action-plan-<YYYYMMDD-HHmm>.md
└── stage-deep-dive-<YYYYMMDD-HHmm>.md
```

Create `.stage-distiller/` if it does not exist. Also print the report in the conversation so the user can read it immediately.

## Philosophy

Stage clarity before GTM. GTM is replication of a proven reason to buy, not noise to mask uncertainty.

## English summary

Stage Distiller helps founders separate Idea, MVP, PMF, and GTM work. It asks concrete evidence-based questions, detects the current stage, flags premature actions, and outputs a Snapshot with evidence gaps and validation gates.
