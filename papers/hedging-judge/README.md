# 以确定语气打破平局：重新评估大语言模型裁判的多语言审慎措辞偏差

- 原文：**Confidence as a Tie-Breaker: Reassessing Multilingual Hedging Bias in LLM-as-a-Judge Evaluation**
- 作者：Rajashik Datta、Sanjan Baitalik（Institute of Engineering & Management, Kolkata, India）
- 会议：ACL 2026，Student Research Workshop，第393–402页，2026年7月。
- DOI：[10.18653/v1/2026.acl-srw.33](https://doi.org/10.18653/v1/2026.acl-srw.33)；[原版 PDF](https://aclanthology.org/2026.acl-srw.33.pdf)。
- [中文译文（12页 PDF）](Confidence_as_a_Tie_Breaker_zh_v1.0.pdf)

## 授权与改编说明
原作版权 © 2026 Association for Computational Linguistics。[ACL Anthology 版权政策](https://aclanthology.org/faq/copyright/)规定2016年以后ACL材料采用[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)许可。此非官方译文依同一许可提供，原作者未审校或背书。中文正文、四张表、图注和算法翻译重排；作者构造的五幅图保留原图英语标签，参考文献保留原文并重排版，未单独复制数据集或代码。文中的 hedging 译作“审慎措辞”，不是命题语义改变。字体 Noto CJK 按 SIL OFL 1.1 嵌入子集。

## 核心内容
320 个语义种子，四种语言、两种措辞风格、两种正确性，5120 实例。模板修复后，单答案正确性评价准确率为99.80%；同为正确的成对答案中，GPT-4o-mini 在1280次比较的1276次偏好确定式、4次平局。审慎式正确对确定式错误时，只有2次错误答案胜出。单裁判和单提示，不是普遍偏差的证明。
