# 来源与许可核验

本表全部条目于 2026-12-25 通过 GitHub REST API 实测取得（stars、文件数、许可证均为接口返回值）。

| 上游仓库 | Stars | 文件数 | 许可证 | 可否整包搬运 |
| --- | --- | --- | --- | --- |
| liuhuanyong/QASystemOnMedicalKG | 7424 | 33 | 未声明 | 否，仅编目与索引 |
| jangviktor-web/nihaixia | 4623 | 140 | 未声明 | 否，仅编目与索引 |
| GanjinZero/awesome_Chinese_medical_NLP | 2673 | 1 | 未声明 | 否，仅重述类目 |
| JuneYaooo/nihaisha-nishi-tcm | 2346 | 3107 | 未声明 | 否，仅编目与索引 |
| xiaopangxia/TCM-Ancient-Books | 1625 | 704（701 部古籍文本） | 未声明 | 否，仅收录书名索引 |
| Toyhom/Chinese-medical-dialogue-data | 1793 | 11 | MIT | 可，须保留 LICENSE 与出处 |
| SCIR-HI/Huatuo-Llama-Med-Chinese | 4998 | 36 | Apache-2.0 | 可，须保留 LICENSE 与出处 |
| MediaBrain-SJTU/MING | 1208 | 110 | Apache-2.0 | 可，须保留 LICENSE 与出处 |

判定依据：GitHub 接口 GET /repos/{owner}/{repo}/license 返回 404，即该仓库无 LICENSE 文件。无许可证声明的公开仓库按著作权默认规则属「保留所有权利」，公开可见不等于授权再分发。因此本仓库不复制其正文、数据文件或图片，仅收录书名、路径、统计等事实性元数据，以及本仓库自撰的方法论文档。

本仓库自撰内容（README、SOURCES、各 SKILL.md）采用 MIT，见 LICENSE；上游数据与文本著作权仍归各自作者。
