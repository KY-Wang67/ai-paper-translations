# 这是你的最终答案吗？测试时扩展改善选择性问答

**Is That Your Final Answer? Test-Time Scaling Improves Selective Question Answering** — William Jurayj、Jeffrey Cheng、Benjamin Van Durme，ACL 2025 Short Papers，636–644 页。

- [中文译文 PDF（v1.0，11 页）](Is_That_Your_Final_Answer_zh_v1.0.pdf)
- [正式原文](https://aclanthology.org/2025.acl-short.50.pdf) · [DOI](https://doi.org/10.18653/v1/2025.acl-short.50)
- 原版版权 ©2025 Association for Computational Linguistics。[ACL Anthology 版权政策](https://aclanthology.org/faq/copyright/)：2016 年及之后出版的材料适用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；2026-12-28 核实。中文译文为 AI 辅助的非官方改编，未获作者审校或背书。
- 保留正文、局限性、致谢、附录 A/B、效用公式、10 幅作者实验图及 31 条参考文献。图的英文轴标签和图例保留原样，中文图注翻译；附录上下子图并排重排，参考文献保留原文并置于最后。没有复制任何实际测试题、数据集样例或第三方图。模型与数据集名称、论文引文保留。原文局限性首段最后一句有文字残缺，译文标注这一情况。

## 阅读重点

不是只衡量计算预算增大后的答题准确率：作者比较不同预算、置信度阈值组合下的风险效用，正确为 +1、弃答为 0、错误为 0/-1/-20，分别对应考试、Jeopardy 和高风险场景。AIME 2024/2025 共 60 道数学题，GPQA Diamond 198 道；R1-32B 和 S1-32B 使用预算强制，AIME 500–8,000 token，步长 100。高阈值下更多计算可能提高覆盖率而使条件准确率下降；R1-32B 在 Jeopardy 高阈值下优于 S1-32B。原文方法段将置信度描述为答案 token 对数概率之和，但阈值和图轴在 0–1；复现时需核对代码的概率变换，不能将两种尺度直接混同。研究未将计算成本纳入效用。
