# RevPropBench 中文译文

[下载中文 PDF](RevPropBench_zh_v1.0.pdf)（17 页，v1.0，2026-12-26）

Daisuke Kikuta (NTT, Inc.). **What Else Needs Fixing? Exploring Cost-Effective Test-Time Compute for Revision Propagation in Artifacts Generated Through Conversation.** arXiv:2609.03254v1 (2026-09-03), EMNLP 2026 Industry Track.

- [arXiv 版本与许可](https://arxiv.org/abs/2609.03254v1) · [英文 PDF](https://arxiv.org/pdf/2609.03254v1) · [正式发表](https://aclanthology.org/2026.emnlp-industry.246/) · [原作者代码](https://github.com/ntt-dkiku/llm-revision-propagation)
- 原 arXiv v1 明确链接至 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode)，2026-12-26 核查。
- 译文包含摘要、正文 1–6 节、局限性、伦理考量、原文参考文献与附录 A–F。图 1–8 及表 1 为源论文裁切图，保留英文图内标签；提示图 9–17 翻译为中文，表 2–3 重排。未另行分发原作者代码或数据集；源码及原始图像仅在有权限的备份中保留。
- 非官方 AI 辅助翻译及重排，原作者未审阅或背书。实验结果未独立复现。论文及中文改编适用 CC BY 4.0；字体与其他单独权利不在此许可范围内。

## 研究价值

RevPropBench 测试局部指令隐含依赖的修订传播：50 个场景×3 种 JSON 规模，共 150 个样本；测试集 120 个。选择完整候选，而不是逐字段简单取并集，可减少矛盾或遗漏。固定基线 J+H 后，比较三候选 MED 或三采样+一次选择的 SELECT，可扩展到金融财报更新后的依赖结论重审。
