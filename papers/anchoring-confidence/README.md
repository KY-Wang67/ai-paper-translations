# 语言模型的锚定效应取决于置信度与后训练

**Anchoring Depends on Confidence and Post-Training in Language Models** — Hillary N. Owusu、Naomi H. Feldman，ACL 2026 Short Papers, pp. 174–180.

- [中文译文 PDF（v1.0，7 页）](Anchoring_Confidence_zh_v1.0.pdf)
- [正式原文](https://aclanthology.org/2026.acl-short.16.pdf) · [DOI](https://doi.org/10.18653/v1/2026.acl-short.16)
- 原文版权 ©2026 Association for Computational Linguistics。许可证 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)，根据 [ACL Anthology 版权政策](https://aclanthology.org/faq/copyright/)（2026-12-27 核实）。
- 非官方 AI 辅助翻译，原作者未审校或背书；译文改编同为 CC BY 4.0。保留正文、附录 A、6 个编号公式、3 张表、2 幅原图及参考文献。原图英文标签未重绘，图注及关键轴标签中文说明；表 1 简短事实性问答和提示模板改为中文转述，原始数值保留，见第三方说明。参考文献保留原语言。

## 阅读重点

不是去判断模型答得多准确，而是比较它在无关数值刺激前后的候选答案概率分布：用总变差距离 TVD 测量偏移，检验无锚条件下的置信度与事实误差分别是否能解释这种易感性。50 道题 × 6 个模型 × 2 个锚值条件的 600 个观测；扩充至 99 道题复现。汇总 OLS 中置信度标准化系数 −0.037（p=.001）；事实准确性在控制置信度后不显著（p=.48）；高锚值通常更具影响力。研究采用闭集评分，不能直接推断自由生成时的偏误或后训练的严格因果效应。
