# 大语言模型推理中的置信度跃迁：早停与跨模型推理迁移

Pavel Tikhonov、Ivan Oseledets、Elena Tutubalina，EACL 2026 Short Papers，602–616 页。正式 PDF 题名为 *Confidence Leaps in LLMs: Enabling Early Stopping and Cross-Model Reasoning Transfer*；Anthology 元数据题名为 *Confidence Leaps in LLM Reasoning: Early Stopping and Cross-Model Transfer*。

- [中文删节译文 PDF（v1.0，13 页）](Confidence_Leaps_zh_public_v1.0.pdf)
- [正式原文 PDF](https://aclanthology.org/2026.eacl-short.43.pdf) · [DOI](https://doi.org/10.18653/v1/2026.eacl-short.43) · [原作者代码](https://github.com/tikhonovpavel/confidence-leaps-in-llm)
- 原版版权 © 2026 Association for Computational Linguistics；[ACL Anthology 版权政策](https://aclanthology.org/faq/copyright/) 确认 2016 年及之后的 ACL 材料适用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，核查日期 2026-12-29。中文译文为 AI 辅助非官方改编、重排版，原作者未审校或背书。
- 正文、两张原文表、28 幅作者实验图、局限性、伦理声明、致谢、16 条参考文献及附录 A–E 翻译/重排，图内英文轴标签与图例保留。附录 F 的第三方 GPQA 题干（原文说明数据集许可 CC BY-NC 4.0）、与其相关的长篇模型推理文本未列入公开译本；保留作者概述，以及以表格重排的 32 个片段预测和概率数值，不冒称全译。LogiQA 许可 CC BY-SA 4.0；无再发布题干或样例。译注与原文明确区别。

## 阅读重点

将推理轨迹根据转折触发词分块，截断至第 i 块后强制输出多选题答案，记录四选项概率。若任何答案在相邻两块上的概率增量超过阈值 τ 即停止，否则完整生成。GPQA 上 Qwen3-32B 阈值 0.81、覆盖率 10.6%，已触发子集平均节省 31.5% token，整体准确率不变；DeepSeek-R1 阈值 0.21、覆盖率 54%，整体准确率由 68.9% 增至 77.6%。原文阈值按评估准确率择优，不能把这些数字当作独立测试的预先确定策略；也不把触发子集 token 节省等同于总体端到端计算节省。跨模型实验中，gpt-oss-20b 在关键片段 k−1、k 的直接迁移准确率分别为 41.79%、70.59%；接续 128 token 时分别为 56.72%、72.46%。
