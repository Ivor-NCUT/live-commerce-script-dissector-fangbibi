# Live Commerce Script Dissector Fangbibi

一个用于拆解直播带货全文稿的 Codex skill。

它适合处理对标账号直播稿、带货口播转写稿、产品销售话术和自有产品手卡优化任务。核心目标是从长文稿里按产品分组提取优秀原话，一字不改保留引用，并分析成交逻辑、表达亮点和可迁移模板。

## Contents

- `live-commerce-script-dissector-fangbibi/SKILL.md`：skill 主流程。
- `live-commerce-script-dissector-fangbibi/evals/evals.json`：基础测试样例。

## Use Cases

- 把不同产品的话术用小标题分开。
- 从直播全文稿中宽口径提取有销售力、有画面感、有独特形容的原话。
- 分析每段原话为什么有效、好在哪里、可以学习什么。
- 把对标话术沉淀成可迁移公式，用于后续优化自有产品手卡。

## Key Rules

- 引用原话必须一字不改。
- 不要润色、压缩、改写或替换标点。
- 不要把不连续原文拼接成一条伪原话。
- 长文稿应完整覆盖，不做抽样式总结。
- 输出默认按产品和话术功能分组。

## Installation

复制整个 `live-commerce-script-dissector-fangbibi` 文件夹到本机 Codex skills 目录，例如：

```bash
cp -R live-commerce-script-dissector-fangbibi ~/.agents/skills/
```

然后在 Codex 中用直播带货全文稿、对标账号直播稿、带货话术拆解等任务自然触发。
