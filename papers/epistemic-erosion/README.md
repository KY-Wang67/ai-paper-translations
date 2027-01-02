# 认识论侵蚀：大语言模型文本生成中幻觉之外的一类错误

原文：Epistemic Erosion: An Error Class Beyond Hallucination in LLM Text Generation
Micky C. Nnamdi, Shaunna Wang, Chinaza Nnamdi, Jieru Li, Benoit Louis Marteau, J. Ben Tamo, Yining Yuan, May Dongmei Wang.
AACL-IJCNLP 2026 Long Papers, pp. 4998–5026.
DOI: https://doi.org/10.18653/2026.aacl-long.223
原文：https://aclanthology.org/2026.aacl-long.223.pdf

原文版权 © 2026 Association for Computational Linguistics。ACL Anthology 的 2016 年及以后 ACL 材料采用 CC BY 4.0：https://aclanthology.org/faq/copyright/ ；许可：https://creativecommons.org/licenses/by/4.0/ 。核查日期 2027-01-02。译文为非官方 AI 辅助中文改编，未得到作者审校或背书。译名、中文重排、图1和图A2中文重绘、图A3–A7提示词转为中文文本；原实验图2/A1保留英文坐标，原参考文献英文版面保留。附录A–S全部纳入，保留数值与关键公式。附录表A17作者已改写的示例仅翻译文字，图A2原文明示合成，不再分发受限 MIMIC-IV 原始记录。本包不包含第三方数据集、模型或代码，仅提供作者论文材料改编及原文参考文献区域。阅读提示独立于作者正文。论文中的示例限定语和字段保留英文以便核对；复现需用原论文英文提示。
## 编译
安装完整 TeX Live（XeLaTeX、fontspec、amsmath、booktabs、graphicx、hyperref、caption、enumitem、pdfpages）与 Noto Serif CJK SC / Noto Sans CJK SC 字体。在本目录运行 xelatex -interaction=nonstopmode -halt-on-error translation.tex 两遍。所有所需图片和参考文献PDF均随包提供，无联网依赖。所附PDF为30页。

[下载中文 PDF](Epistemic_Erosion_zh_v1.0.pdf)

SHA-256: c97e3e426d307b5750bcfa01d38e633ed154ff279df99119d55abe58d5986a4b
