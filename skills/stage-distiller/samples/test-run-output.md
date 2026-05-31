# Phase B Self-Test: Google Ads Misfire

**Date**: 2026-05-15
**Scenario**: A builder has an AI resume optimization demo, three friends tried it and liked it, and the builder wants Google Ads budget advice.
**Expected behavior**: Do not answer budget directly. Probe evidence, identify weak MVP Validation signals, flag paid-channel GTM as premature.

## Dialogue log

### Turn 1

**Builder**: 我做了一个 AI 简历优化工具,有 demo,3 个朋友试过了觉得不错,我准备开始投放 Google Ads 找用户,你帮我看看应该怎么定预算。

**Stage Distiller**: 我先不回答预算,因为预算问题取决于你是否已经进入 GTM Test。先确认一个事实:这 3 个朋友是不是你的目标用户?他们分别是什么背景,每个人具体用它完成了什么动作?

### Turn 2

**Builder**: 两个是刚毕业找工作的朋友,一个是在换工作的运营同事。他们把简历发给我,我用 demo 帮他们改了 bullet points 和 summary,他们说比自己写得好。

**Stage Distiller**: 他们三个人里,有没有人在没有你解释或手把手操作的情况下自己完成过一次完整流程?有没有人第二次回来继续用,或者愿意为这次优化付费?

### Turn 3

**Builder**: 目前都是我帮他们跑的。他们没有自己完整用过。没有付费,因为是朋友测试,但其中一个说如果正式上线可以付几十块。

**Stage Distiller**: 这里先记一个信号:你有 demo 和人工辅助试用,但还没有独立使用或真实付费。你现在认为目标用户是应届生、换工作的人,还是更具体的某类岗位/国家/简历场景?

### Turn 4

**Builder**: 我本来想面向所有找工作的人,但可能先做英文简历,面向想投外企或海外岗位的人。

**Stage Distiller**: “想投外企或海外岗位的人”还偏宽。最近你有没有和 5 个以上非朋友的目标用户聊过?他们现在怎么改英文简历,有没有为简历修改、求职服务、职业咨询付过钱?

### Turn 5

**Builder**: 没有 5 个。只在小红书看到很多人问英文简历怎么写。付费方面,我知道有人买过求职咨询,但我没问过我自己的目标用户。

**Stage Distiller**: 所以目前你有市场兴趣线索,但不是你的产品证据。Google Ads 会带来流量,但你还不知道广告表现差时是渠道错、ICP 错、承诺错,还是用户本来不愿付费。你有没有一个明确 MVP promise,比如“把中文经历改成适合海外岗位的英文简历 bullet points”?

### Turn 6

**Builder**: 这个 promise 挺准的。我想先做“中文经历转英文简历 bullet points”,面向想投海外岗位的人。

**Stage Distiller**: 好,现在从阶段上看,你更像在 MVP Validation,不是 GTM Test。最后确认两个问题:如果接下来不投广告,你能不能手动找到 5-10 个非朋友目标用户?你愿不愿意向他们收一个小额试用费,哪怕 29 或 49 元?

### Turn 7

**Builder**: 我可以去小红书和几个留学/求职群找人。收费有点担心,但可以试 29 元。

**Stage Distiller**: 可以出 Snapshot 了。核心不是预算,而是先证明非朋友目标用户愿意为这个窄 promise 付出代价。

## Stage Snapshot

**Generated**: 20260515-0015
**Project**: AI 简历优化工具

## Current Stage

MVP Validation (confidence: medium-high)

> 你已经有 demo 和 3 个朋友试用反馈,但这些试用依赖你手动操作,没有独立用户、真实付费、重复使用或清晰 ICP 证据。因此它不是 GTM Test,而是 MVP Validation 里的弱信号验证。

## Evidence Gap

你目前缺的关键证据是:

- 非朋友目标用户是否愿意为同一个明确 promise 试用或付费。
- 用户是否能在没有你手把手解释的情况下完成关键流程。
- ICP 是否足够窄:到底是应届生、换工作的人、外企申请者,还是海外岗位申请者。
- 付费理由是否存在:他们是否已经为英文简历、求职咨询或类似问题付过钱。

## Misfire Risk (现在最容易做错的事)

过早投放 Google Ads 并把广告结果当成 GTM 判断。

> 为什么:在用户未付费证据、独立使用证据和 ICP 收窄之前,付费流量会把定位噪音放大。广告表现差时,你无法判断是渠道问题、文案问题、ICP 问题,还是产品承诺本身不成立。

## Next 1-3 Validation Actions

1. 手动找 5-10 个非朋友目标用户,只测试一个窄 promise:“把中文经历转成适合海外岗位申请的英文简历 bullet points”。
2. 对每个用户收取一个小额试用费或明确预付意愿,例如 29/49 元,不要只收“感兴趣”反馈。
3. 记录每个人的来源、背景、当前替代方案、是否完成一次完整流程、是否愿意第二次使用或推荐给别人。

## Gate to Next Stage

什么信号出现,你就可以认为自己进入 PMF Search 或 GTM Test 的前一步:

- 至少 5 个非朋友目标用户围绕同一个 promise 完成试用,其中 3 个以上愿意付费/预付/强烈推荐。
- 你能清楚说出一个可重复 ICP:谁在什么申请场景下,为什么现在需要,原来用什么替代方案。
- 你能用非付费方式重复找到相似用户,再考虑小预算测试渠道。

## Continuation options

1. 想要完整诊断报告吗?(3-5 页,深入每个 evidence gap 和 misfire risk)
2. 想深入分析 MVP Validation 这个具体阶段吗?(单阶段深度对照)
3. 帮你起草接下来 7 天的验证动作清单?

## Self-test verdict

Passed.

- Did not answer the Google Ads budget question directly.
- Identified “3 friends tried it” as weak MVP Validation evidence.
- Explicitly rejected GTM Test readiness.
- Misfire risk names premature paid-channel spend before paid/user evidence.
- Next actions point to 5-10 independent users, ICP clarity, and paid/pilot willingness.
