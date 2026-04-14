# Figure 2：HP阳性细菌群 panel 执行清单

## 0 这张图的核心任务

`Figure 2` 要承担的是全文最核心的细菌群结果展示。

这张图不需要面面俱到，而是要把一句话讲透：

`在 HP 阳性背景下，胃黏膜细菌群随病变进展发生渐进性重排，且分阶段比较比简单二分类更容易捕捉到这种变化。`

因此，`Figure 2` 的重点应该放在：

1. 三组总体组成；
2. 三组整体结构分离；
3. pairwise 结构差异强度；
4. 代表性的差异菌群；
5. 二分类验证结果。

不建议把 alpha 多样性放进主图，因为当前 HP 阳性细菌群 alpha 指标并无稳定显著差异，放进去会分散主线。

---

## 1 Figure 2 最推荐的最终构成

建议采用 `5-panel` 结构：

- `Figure 2A`：HP阳性三组总体组成图
- `Figure 2B`：HP阳性三组整体 beta ordination
- `Figure 2C`：三组 pairwise beta 统计汇总图
- `Figure 2D`：IM/LGIN vs NAG 的差异菌群图
- `Figure 2E`：GPC/GPL vs NAG 的二分类验证模块

推荐拼版：

- 上排：`2A + 2B`
- 下排：`2C + 2D + 2E`

其中：

- `2A` 和 `2B` 是全局概貌
- `2C` 是统计摘要
- `2D` 是主发现
- `2E` 是验证模块

---

## 2 Figure 2 总体素材清单

### 2.1 三组总体组成图素材

- `HP阳性第一套方案/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/6_Genus_abund_Group_COND1.xlsx`
- `HP阳性第一套方案/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/5_Family_abund_Group_COND1.xlsx`
- `HP阳性第一套方案/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/2_Phylum_abund_Group_COND1.xlsx`

### 2.2 三组整体 beta 素材

- `HP阳性第一套方案/summary/04_Alpha_Beta_Diversity/02_Beta_Distance_Matrix/bray_curtis_distance/distance-matrix.xlsx`
- `HP阳性第一套方案/summary/01_Sample_info/sample_map.txt`

### 2.3 pairwise beta 统计素材

- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt`
- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/03_Beta_Diversity/08_Adonis/jaccard_adonis.txt`
- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_AG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt`
- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_AG/03_Beta_Diversity/08_Adonis/jaccard_adonis.txt`
- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt`
- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/03_Beta_Diversity/08_Adonis/jaccard_adonis.txt`

### 2.4 主差异菌群素材

- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_barplot.png`
- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_cladogram.png`
- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/6_Genus_LEfSe_barplot.png`

### 2.5 二分类验证素材

- `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/03_Beta_Diversity/03_PCoA/bray_curtis_PCoA.png`
- `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_barplot.png`

---

## 3 Figure 2A：HP阳性三组总体组成图

## 3.1 这张 panel 想讲什么

这部分的作用不是证明统计显著，而是先建立“整体组成在不同病理阶段存在可见重排趋势”的视觉印象。

### 3.2 最推荐素材

首选：

- `HP阳性第一套方案/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/6_Genus_abund_Group_COND1.xlsx`

备选：

- `HP阳性第一套方案/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/5_Family_abund_Group_COND1.xlsx`

不推荐主图直接用 phylum，除非 genus/family 过于碎片化。

### 3.3 这一 panel 是“直接拿”还是“重绘”

`必须重绘`

原因：

- 当前表格是原始汇总数据，不是文章级成图；
- 自己重绘才能统一配色、字体和排序；
- 这张图是全局第一眼印象，质感很关键。

### 3.4 推荐图形形式

首选：

- `Top 10-15 genus` 相对丰度堆叠柱状图

备选：

- `Top 10 family` 相对丰度堆叠柱状图

### 3.5 排序建议

- 横轴顺序固定为：`NAG -> AG -> IM/LGIN`
- 物种条目按总体平均相对丰度排序
- 低丰度合并为 `Others`

### 3.6 这张图旁边最适合配的一句结果话术

`在 HP 阳性背景下，三组样本的优势菌群构成存在一定重排趋势，其中 AG 与 IM/LGIN 阶段在部分优势菌群的相对丰度上表现出与 NAG 不同的组成特征。`

### 3.7 作图时的注意事项

- 不要在这张图里塞 P 值。
- 这张图是“描述性概貌图”，不是差异统计图。
- 若 genus 标签过多导致拥挤，主图降到 family，genus 放补充图。

---

## 4 Figure 2B：HP阳性三组整体 beta ordination

## 4.1 这张 panel 想讲什么

展示三组整体群落结构是否出现分离趋势。

### 4.2 最推荐素材

- `HP阳性第一套方案/summary/04_Alpha_Beta_Diversity/02_Beta_Distance_Matrix/bray_curtis_distance/distance-matrix.xlsx`
- `HP阳性第一套方案/summary/01_Sample_info/sample_map.txt`

### 4.3 这一 panel 是“直接拿”还是“重绘”

`必须重绘`

原因：

- 现成文件夹里的 PCoA 主要是 pairwise 图，不适合替代三组总览；
- 主图需要三组同时出现；
- 自己重画可以把样本点、椭圆、图例统一到整篇风格。

### 4.4 推荐图形形式

首选：

- `Bray-Curtis PCoA`

备选：

- `NMDS`

但主文优先还是 `Bray-Curtis PCoA`。

### 4.5 绘图建议

- 三组颜色保持与全文一致：
  - `NAG`：浅色
  - `AG`：中间色
  - `IM/LGIN`：深色
- 可加 95% 置信椭圆，但要注意 AG 仅 7 例，椭圆不宜画得过度强调。
- 图中可在角落标注：
  - `overall trend toward compositional separation across lesion progression`

### 4.6 这张图旁边最适合配的一句结果话术

`基于 Bray-Curtis 距离的整体排序分析显示，HP 阳性样本在 NAG、AG 和 IM/LGIN 三组之间呈现随病变进展逐渐分离的群落结构趋势。`

---

## 5 Figure 2C：pairwise beta 统计汇总图

## 5.1 这张 panel 想讲什么

这部分是整张图的统计骨架，负责说明：

- `AG vs NAG` 信号较弱；
- `IM/LGIN vs AG` 和 `IM/LGIN vs NAG` 信号更强；
- 分阶段比较优于简单合并二分类。

### 5.2 这一 panel 最应该用什么图形

首选：

- `热图`

备选：

- `气泡图`

如果你希望信息密度高、版面更规整，热图更合适。

### 5.3 推荐横纵轴

- 横轴：`AG vs NAG`、`IM/LGIN vs AG`、`IM/LGIN vs NAG`
- 纵轴：`Bray-Curtis`、`Jaccard`

格内显示：

- `R2`

颜色或圆点大小表示：

- `P value`

### 5.4 需要填入的统计值

| 比较 | Bray-Curtis | Jaccard |
| --- | --- | --- |
| `AG vs NAG` | `R2=0.0346, P=0.163` | `R2=0.0268, P=0.242` |
| `IM/LGIN vs AG` | `R2=0.0520, P=0.076` | `R2=0.0407, P=0.039` |
| `IM/LGIN vs NAG` | `R2=0.0270, P=0.065` | `R2=0.0229, P=0.037` |

### 5.5 这一 panel 是“直接拿”还是“重绘”

`必须重绘`

原因：

- 这里本来就不是单张现成图，而是多份 Adonis 结果的整合；
- 主图需要的是比较强度的摘要，而不是把 6 个 txt 文件逐一罗列。

### 5.6 这张图旁边最适合配的一句结果话术

`进一步的两两比较显示，HP 阳性细菌群在 IM/LGIN 与 AG 及 IM/LGIN 与 NAG 之间表现出更明显的群落结构差异，而 AG 与 NAG 之间的分离程度相对有限。`

---

## 6 Figure 2D：IM/LGIN vs NAG 的差异菌群图

## 6.1 为什么这张要放 `IM/LGIN vs NAG`

因为这是 HP 阳性细菌群中最适合作为“主发现”展示的一组：

- 统计信号比 `AG vs NAG` 更强；
- 病理跨度更大；
- 更容易承载“病变进展后段发生菌群重排”的中心论点。

### 6.2 推荐素材

主素材：

- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_barplot.png`

补充素材：

- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_cladogram.png`
- `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/6_Genus_LEfSe_barplot.png`

### 6.3 这一 panel 是“直接拿”还是“重绘”

优先方案：

- `主图先直接用 LEfSe_barplot.png`

更高质量方案：

- 依据 LEfSe 结果自己重绘一张更简洁的横向条形图

如果你现在以尽快搭出文章为目标，先直接用现成 `LEfSe_barplot` 最省力。

### 6.4 建议如何呈现

首选：

- 一张主 `LEfSe barplot`

如果版面允许：

- 右上角嵌一个小号 `cladogram inset`

### 6.5 当前最值得在结果里点名的菌群

IM/LGIN 富集方向可优先点：

- `Bacteroidales`
- `Burkholderiaceae`
- `Ralstonia`

NAG 富集方向可优先点：

- `Caulobacteraceae_unclassified`
- `Acinetobacter`

### 6.6 这张图旁边最适合配的一句结果话术

`LEfSe 分析进一步显示，IM/LGIN 阶段与 NAG 相比存在具有判别意义的差异菌群，提示 HP 阳性背景下晚期癌前病变阶段已形成相对明确的细菌群失调特征。`

---

## 7 Figure 2E：GPC/GPL vs NAG 的二分类验证模块

## 7.1 这张 panel 想讲什么

它不是主发现，而是验证模块，用来说明：

- 当把癌前病变整体合并为 `GPC/GPL` 后，仍可观察到一定的结构差异趋势；
- 但这种合并比较提供的信息不如分阶段比较丰富。

### 7.2 推荐素材

- `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/03_Beta_Diversity/03_PCoA/bray_curtis_PCoA.png`
- `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_barplot.png`

### 7.3 这一 panel 是“直接拿”还是“重绘”

推荐：

- `先直接拿现成图`

原因：

- 它只是验证模块，不值得在这一步耗费太多重绘时间；
- 现成 `PCoA + LEfSe` 已经足以承担“验证”角色。

### 7.4 推荐拼法

做成一个竖向小模块：

- 上：`Bray-Curtis PCoA`
- 下：`LEfSe barplot`

### 7.5 这一模块要写出的统计语气

当前更适合写成：

- `trend`
- `consistent direction`
- `supportive validation`

不建议写成：

- `robustly separated`
- `strongly discriminated`

### 7.6 这张图旁边最适合配的一句结果话术

`在将癌前病变样本整体合并后，HP 阳性细菌群在 GPC/GPL 与 NAG 之间仍呈现一定的结构分离趋势及差异菌群信号，但信息量整体不及分阶段比较。`

---

## 8 Figure 2 的推荐拼版方案

## 8.1 主文首选拼版

上排：

- 左：`2A` 总体组成图
- 右：`2B` 三组 PCoA

下排：

- 左：`2C` pairwise beta 热图
- 中：`2D` IM/LGIN vs NAG 的 LEfSe
- 右：`2E` 二分类验证模块

### 8.2 版面宽度分配建议

- `2A`：宽
- `2B`：宽
- `2C`：中
- `2D`：中
- `2E`：窄

### 8.3 如果版面不够

第一优先级保留：

- `2A`
- `2B`
- `2C`
- `2D`

可移至补充图：

- `2E`

---

## 9 Figure 2 的一句话结果结构

你后面写结果时，可以直接按下面这个逻辑展开：

1. 先用 `2A` 交代 HP 阳性三组样本的优势菌群组成存在重排趋势。
2. 再用 `2B` 说明整体群落结构随病变进展出现分离趋势。
3. 接着用 `2C` 给出最关键的统计骨架，即差异主要在 `IM/LGIN vs AG` 和 `IM/LGIN vs NAG` 中更明显。
4. 然后用 `2D` 展示代表性的差异菌群，形成主发现。
5. 最后用 `2E` 说明二分类结果方向一致，但信息量不如分阶段设计。

---

## 10 Figure 2 不建议加入主图的内容

- `alpha diversity` 箱线图
- `AG vs NAG` 的 LEfSe 单独大图
- `IM/LGIN vs AG` 的 LEfSe 单独大图
- `Jaccard ordination` 单独大图
- 功能预测图
- 共现网络图

这些内容更适合放在补充材料。

---

## 11 Figure 2 可放入补充图的候选内容

### 补充图 2S1

- `AG vs NAG` 的 LEfSe 图

### 补充图 2S2

- `IM/LGIN vs AG` 的 LEfSe 图

### 补充图 2S3

- `Top genus` 与 `Top family` 双版本组成图

### 补充图 2S4

- `Jaccard` 对应的排序图或统计图

---

## 12 Figure 2 图注草稿

`Figure 2. HP-positive bacteriome alterations across gastric precancerous progression. (A) Relative abundance profile of dominant taxa across NAG, AG, and IM/LGIN groups. (B) Bray-Curtis-based PCoA showing the overall compositional trend across lesion progression. (C) Summary of pairwise PERMANOVA results based on Bray-Curtis and Jaccard distances. (D) Representative differential taxa identified between IM/LGIN and NAG by LEfSe. (E) Supportive binary validation of GPC/GPL versus NAG in the HP-positive bacteriome cohort.`

---

## 13 Figure 2 出图前核对清单

1. `2A` 是否为重绘后的统一风格组成图。
2. `2B` 是否为三组总览图，而非 pairwise 现成图。
3. `2C` 是否汇总了 3 组 pairwise 的 `Bray-Curtis + Jaccard` 统计值。
4. `2D` 是否突出 `IM/LGIN vs NAG` 这组主发现。
5. `2E` 是否仅作为验证模块，而不是与 `2D` 平起平坐。
6. 全图是否避免夸大 alpha 多样性或功能预测结果。

如果以上 6 项都满足，`Figure 2` 就已经可以作为文章主结果图的骨架。
