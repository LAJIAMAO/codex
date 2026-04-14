# Figure 3：HP阴性细菌群 panel 执行清单

## 0 这张图的核心任务

`Figure 3` 的定位不是重复一遍 `Figure 2`，而是作为对照臂说明：

`在 HP 阴性背景下，胃黏膜细菌群的失调信号整体较弱，分阶段比较和二分类验证均未形成与 HP 阳性队列同等强度的结构性分离。`

因此，这张图的目标不是“找出更多差异”，而是把下面两点讲清楚：

1. HP阴性细菌群也有基本的群落组成变化，但整体信号弱。
2. 与 `Figure 2` 对照后，可以支持“HP状态影响细菌群失调强度”的文章主旨。

这张图的语气必须克制，避免把弱信号写成主发现。

---

## 1 Figure 3 最推荐的最终构成

建议采用 `4-panel` 主结构：

- `Figure 3A`：HP阴性三组总体组成图
- `Figure 3B`：HP阴性三组整体 beta ordination
- `Figure 3C`：三组 pairwise beta 统计汇总图
- `Figure 3D`：GPC/GPL vs NAG 的二分类验证模块

推荐拼版：

- 上排：`3A + 3B`
- 下排：`3C + 3D`

如果你后面想让 `Figure 2` 和 `Figure 3` 完全对称，也可以增加一个可选 panel：

- `Figure 3E`：`IM/LGIN vs NAG` 的代表性 LEfSe 图

但从当前数据强弱看，`3E` 更适合放补充材料。

---

## 2 Figure 3 总体素材清单

### 2.1 三组总体组成图素材

- `HP阴性第一套方案/Summary/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/6_Genus_abund_Group_COND1.xlsx`
- `HP阴性第一套方案/Summary/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/5_Family_abund_Group_COND1.xlsx`
- `HP阴性第一套方案/Summary/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/2_Phylum_abund_Group_COND1.xlsx`

### 2.2 三组整体 beta 素材

- `HP阴性第一套方案/Summary/summary/04_Alpha_Beta_Diversity/02_Beta_Distance_Matrix/bray_curtis_distance/distance-matrix.xlsx`
- `HP阴性第一套方案/Summary/summary/01_Sample_info/sample_map.txt`

### 2.3 pairwise beta 统计素材

- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/AG_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt`
- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/AG_vs_NAG/03_Beta_Diversity/08_Adonis/jaccard_adonis.txt`
- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_AG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt`
- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_AG/03_Beta_Diversity/08_Adonis/jaccard_adonis.txt`
- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt`
- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/03_Beta_Diversity/08_Adonis/jaccard_adonis.txt`

### 2.4 二分类验证素材

- `HP阴性第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/03_Beta_Diversity/03_PCoA/bray_curtis_PCoA.png`
- `HP阴性第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_barplot.png`
- `HP阴性第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe.txt`

### 2.5 可选补充差异菌群素材

- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/03_Beta_Diversity/03_PCoA/bray_curtis_PCoA.png`
- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_barplot.png`
- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe.txt`

---

## 3 Figure 3A：HP阴性三组总体组成图

## 3.1 这张 panel 想讲什么

先给出一个基础印象：

- HP阴性样本三组之间并非完全没有组成差异；
- 但这种差异在整体视觉上不应被画得比 `Figure 2A` 更“戏剧化”。

### 3.2 最推荐素材

首选：

- `HP阴性第一套方案/Summary/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/6_Genus_abund_Group_COND1.xlsx`

备选：

- `HP阴性第一套方案/Summary/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/5_Family_abund_Group_COND1.xlsx`

### 3.3 这一 panel 是“直接拿”还是“重绘”

`必须重绘`

原因：

- 需要和 `Figure 2A` 保持完全一致的风格；
- 只有重绘后，读者才能做 HP 阳性与 HP 阴性的直观横向比较。

### 3.4 推荐图形形式

首选：

- `Top 10-15 genus` 相对丰度堆叠柱状图

若 genus 过于零散：

- 主图改为 `Top 10 family`

### 3.5 排序建议

- 横轴顺序固定：`NAG -> AG -> IM/LGIN`
- 分类单元排序方式与 `Figure 2A` 完全一致
- `Others` 保留

### 3.6 这张图旁边最适合配的一句结果话术

`HP 阴性样本在不同病理阶段之间亦可见一定的优势菌群组成变化，但整体重排幅度相对有限。`

---

## 4 Figure 3B：HP阴性三组整体 beta ordination

## 4.1 这张 panel 想讲什么

展示 HP 阴性三组之间整体结构分离不明显，是这一对照臂最关键的全局信息。

### 4.2 最推荐素材

- `HP阴性第一套方案/Summary/summary/04_Alpha_Beta_Diversity/02_Beta_Distance_Matrix/bray_curtis_distance/distance-matrix.xlsx`
- `HP阴性第一套方案/Summary/summary/01_Sample_info/sample_map.txt`

### 4.3 这一 panel 是“直接拿”还是“重绘”

`必须重绘`

原因：

- 现成 PCoA 图都是 pairwise；
- 主图需要三组总览；
- 需要和 `Figure 2B` 采用相同作图语法。

### 4.4 推荐图形形式

首选：

- `Bray-Curtis PCoA`

### 4.5 绘图建议

- 沿用 `Figure 2B` 的同色系逻辑，但可略微降低饱和度，形成“对照图”观感。
- AG 样本仅 3 例，不要过度依赖 95% 椭圆展示。
- 图中不必强调分离，可以在角落用小字写：
  - `limited compositional separation under HP-negative background`

### 4.6 这张图旁边最适合配的一句结果话术

`基于 Bray-Curtis 距离的整体排序分析未显示 HP 阴性三组样本之间存在清晰的群落结构分离。`

---

## 5 Figure 3C：pairwise beta 统计汇总图

## 5.1 这张 panel 想讲什么

这张图是 `Figure 3` 的统计骨架，核心不是“显著”，而是“普遍偏弱”。

### 5.2 最推荐图形

首选：

- `热图`

备选：

- `气泡图`

### 5.3 推荐横纵轴

- 横轴：`AG vs NAG`、`IM/LGIN vs AG`、`IM/LGIN vs NAG`
- 纵轴：`Bray-Curtis`、`Jaccard`

格内显示：

- `R2`

颜色深浅或点大小表示：

- `P value`

### 5.4 需要填入的统计值

| 比较 | Bray-Curtis | Jaccard |
| --- | --- | --- |
| `AG vs NAG` | `R2=0.0525, P=0.712` | `R2=0.0816, P=0.467` |
| `IM/LGIN vs AG` | `R2=0.0673, P=0.925` | `R2=0.1070, P=0.554` |
| `IM/LGIN vs NAG` | `R2=0.0373, P=0.843` | `R2=0.0637, P=0.375` |

### 5.5 这一 panel 是“直接拿”还是“重绘”

`必须重绘`

原因：

- 这是多个 txt 统计文件整合后的信息图；
- 只有自己重绘，才能把“普遍弱信号”的结论展示得足够直观。

### 5.6 这张图旁边最适合配的一句结果话术

`两两比较显示，HP 阴性细菌群在各病理阶段之间的群落结构差异整体较弱，未观察到与 HP 阳性队列相似的渐进性分离模式。`

---

## 6 Figure 3D：GPC/GPL vs NAG 的二分类验证模块

## 6.1 这张 panel 想讲什么

这部分主要承担“支持性验证”角色：

- 即使把病变样本合并为 `GPC/GPL`，HP 阴性队列的结构差异仍不强；
- 二分类 LEfSe 也没有形成清晰而稳定的病变富集特征。

### 6.2 推荐素材

- `HP阴性第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/03_Beta_Diversity/03_PCoA/bray_curtis_PCoA.png`
- `HP阴性第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_barplot.png`
- `HP阴性第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe.txt`

### 6.3 对应统计值

- `Bray-Curtis: R2=0.0365, P=0.723`
- `Jaccard: R2=0.0558, P=0.244`

### 6.4 这一 panel 是“直接拿”还是“重绘”

推荐：

- `直接拿现成图`

原因：

- 这部分只是支持模块；
- 当前数据不值得在这一块投入过多重绘精力。

### 6.5 推荐拼法

一个横向双 panel 模块：

- 左：`Bray-Curtis PCoA`
- 右：`LEfSe barplot`

### 6.6 当前最适合点名的差异菌群

更适合点名的其实主要是 `NAG` 方向条目：

- `Ligilactobacillus_unclassified`
- `Carnobacteriaceae`
- `Muribaculaceae_unclassified`

当前不建议把这一模块写成“GPC/GPL 特异菌群明确富集”，因为现有 LEfSe 结果更像是：

- 差异信号偏弱；
- 且较多条目集中在 `NAG` 方向。

### 6.7 这张图旁边最适合配的一句结果话术

`在将病变样本合并为 GPC/GPL 后，HP 阴性细菌群仍未显示稳定的结构性分离；LEfSe 提示的差异条目亦以 NAG 相关菌群为主，进一步表明该队列的微生态重塑程度相对有限。`

---

## 7 Figure 3E：可选的阶段终点 LEfSe 补充模块

## 7.1 是否建议进入主图

`不建议优先进入主图`

更推荐放补充图，理由有两个：

1. `IM/LGIN vs NAG` 的样本量较小；
2. 虽然存在 LEfSe 条目，但其解释价值明显低于 `Figure 2D`。

### 7.2 可选素材

- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/03_Beta_Diversity/03_PCoA/bray_curtis_PCoA.png`
- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_barplot.png`
- `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe.txt`

### 7.3 可点名但需克制表述的条目

`NAG` 方向：

- `Rothia`
- `Akkermansia`
- `Roseburia`

`IM/LGIN` 方向：

- `Enhydrobacter`

### 7.4 最适合的用法

- 作为补充图说明“弱信号下仍可见个别差异菌”
- 不建议扛起正文主发现

---

## 8 Figure 3 的推荐拼版方案

主文首选：

- 上排：`3A` + `3B`
- 下排：`3C` + `3D`

如果你一定想和 `Figure 2` 更对称：

- 把 `3D` 缩窄
- `3E` 作为一个小型窄 panel 放在最右侧

但从文章整体质感上看，`4-panel` 版本更稳。

---

## 9 Figure 3 的一句话结果结构

后面写结果时，可以按下面这个逻辑：

1. 先用 `3A` 说明 HP 阴性三组之间存在一定组成差异，但幅度有限。
2. 再用 `3B` 说明三组整体结构分离不明显。
3. 接着用 `3C` 给出统计骨架，强调各阶段之间的 beta 差异普遍偏弱。
4. 最后用 `3D` 说明二分类验证结果方向一致，即 HP 阴性背景下也未形成强而稳定的病变相关失调模式。

---

## 10 Figure 3 不建议加入主图的内容

- alpha diversity 箱线图
- 各 pairwise 的全部 LEfSe 大图
- 功能预测图
- 共现网络图
- 任何需要强行解释“显著机制”的内容

这些都更适合放补充材料。

---

## 11 Figure 3 可放入补充图的候选内容

### 补充图 3S1

- `IM/LGIN vs NAG` 的 `LEfSe_barplot`

### 补充图 3S2

- `AG vs NAG` 与 `IM/LGIN vs AG` 的 pairwise PCoA

### 补充图 3S3

- `Top family` 与 `Top genus` 双版本组成图

---

## 12 Figure 3 图注草稿

`Figure 3. HP-negative bacteriome changes across gastric precancerous progression. (A) Relative abundance profile of dominant taxa across NAG, AG, and IM/LGIN groups. (B) Bray-Curtis-based PCoA showing limited overall compositional separation in the HP-negative cohort. (C) Summary of pairwise PERMANOVA results based on Bray-Curtis and Jaccard distances. (D) Supportive binary comparison of GPC/GPL versus NAG in the HP-negative bacteriome cohort.`

---

## 13 Figure 3 出图前核对清单

1. 是否把这张图定位为“对照臂”而不是“第二主发现”。
2. `3A` 和 `3B` 是否与 `Figure 2` 保持统一风格。
3. `3C` 是否清楚展示了“普遍弱信号”的统计特征。
4. `3D` 是否仅作为支持性验证，而非主发现模块。
5. 是否避免用过强措辞描述 HP 阴性队列结果。

如果这 5 项都满足，`Figure 3` 的定位就是正确的。
