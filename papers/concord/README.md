# 当智能体上下文过时：易变上下文中的不一致性 · 中文译本 v1.0

[阅读中文 PDF](Concord_zh_v1.0.pdf) · 2026-12-25 · 10 页。

非官方 AI 辅助中文翻译，未经原作者审校或背书。

## 原作

Yingying Liu, Junzhou Fang (共同第一作者), Chenxiong Qian (通讯作者). **When Agent Context Goes Stale: Incoherence in Volatile Agent Context.** The University of Hong Kong. arXiv:2610.05281v2 (2026-10-06). DOI: [10.48550/arXiv.2610.05281](https://doi.org/10.48550/arXiv.2610.05281)。arXiv 注明被 SOSP 2026 AgenticOS Workshop 接收。

- [版本及许可](https://arxiv.org/abs/2610.05281v2) · [英文 PDF](https://arxiv.org/pdf/2610.05281v2) · [HTML](https://arxiv.org/html/2610.05281v2) · [原作者代码](https://github.com/FFFFFFFANG1/Concord)
- 该版本 arXiv 许可链接为 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/legalcode)，已于 2026-12-25 复查。
- HotpotQA 数据集及处理后的 Wikipedia 语料使用 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/legalcode)，图 3 中相关基准样例单独保留该许可。详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## 内容及修改

- 翻译摘要和正文第 1–6 节，保留 7 个独立公式、1 个内联阈值、3 幅原图及中文图注、表 1（含三个模型全部 15 行）及 29 条英文文献记录。
- 原图从 v2 PDF 裁切，英文图内标签保留；图 1 正文金额为 60、原图为 90 的差异保留并加译注。公式不另行编号；参考文献作者名采用原 HTML 版本的缩写，便于定位。
- 本文在三个模型和 40 项受控文件补丁-恢复任务中验证 Concord 的运行时修复机制，并明确讨论其局限：当前不更新从过时观测推导出的摘要、计划或决策。
- 中文重排、中文图注及少量术语解释属于改编。实验结果未独立复现。不包含数据集、模型权重、原作者代码或未审第三方素材包。

## 许可

复用应保留作者、原作标题、原文版本、链接、许可证和改编说明。论文及中文改编按 CC BY 4.0；图 3 的 HotpotQA 示例部分按 CC BY-SA 4.0。字体版权和许可分别见 [LICENSE.txt](LICENSE.txt)、[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)、[FONT_LICENSES.txt](FONT_LICENSES.txt)。
