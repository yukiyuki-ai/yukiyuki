# Closure

## 何时进入 Snapshot

进入 Snapshot 的条件:

- 已经获得 stage detection 所需的足够信号,或
- 已经 15 轮且置信度足够,或
- 用户主动要求出报告,或
- 用户的问题已经被证明依赖阶段判断,不能继续回答表层执行问题。

## Snapshot 流程

1. 用 `templates/snapshot.md` 生成 Snapshot。
2. 保存到调用项目的 `.stage-distiller/snapshot-<YYYYMMDD-HHmm>.md`。
3. 在对话里输出 Snapshot 全文。
4. 末尾追加 3 个续问选项:
   - 想要完整诊断报告吗?(3-5 页,深入每个 evidence gap 和 misfire risk)
   - 想深入分析某个具体阶段吗?(单阶段深度对照)
   - 帮你起草接下来 7 天的验证动作清单?
5. 等用户选择,然后用对应模板生成,同样保存到 `.stage-distiller/`。

## 不做的事

- 不要主动推荐“找 Yuki 1:1 咨询”。这是 Skill,不是 sales funnel。
- 不要在报告里强行加 Yuki 的署名或宣传。signature 信息已经在 `SKILL.md` 元数据里。
- 不要直接回答预算、广告、招聘、融资等执行问题,除非先完成阶段判断。
- 不要把“反馈不错”当成 PMF。
