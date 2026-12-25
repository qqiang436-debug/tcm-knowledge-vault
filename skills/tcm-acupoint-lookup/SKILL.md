---
name: tcm-acupoint-lookup
description: 穴位与经络检索。按穴名查定位主治，按病症列候选穴位并标注依据来源；涉及刺法只转录原文。
---

# 穴位检索

## 数据源
1. jangviktor-web/nihaixia：data/acupoints.json、data/acupuncture.json、data/ear_points.json；
2. xiaopangxia/TCM-Ancient-Books 中归类为「针灸经络」的古籍文本（见 tcm-classics-index 总目）；
3. JuneYaooo/nihaisha-nishi-tcm：assets/screenshots/acupuncture/ 下的课件板书图（文件名 NNNN.webp，共数千张）。

以上仓库均未声明许可证，仅可查阅引用，不得镜像其数据文件与图片。

## 执行步骤
1. 穴名查询：输出定位（优先骨度与体表标志表述）、主治、刺法（含深度与禁忌）。
2. 病症查询：列候选穴并逐条给出条文或文件依据，不写「常用组合」这类无出处结论。
3. 合谷、三阴交、昆仑、至阴等妊娠禁忌穴，必须显式带出禁忌记载。

## 安全边界
- 不指导用户自行针刺；刺法只转录原文，并追加「针刺须由执业人员操作」。
- 不判断用户属哪一证型，不给治疗方案。
