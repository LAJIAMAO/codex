# Figure 4：真菌群 panel 执行清单

## 0 这张图的核心任务

`Figure 4` 的核心任务是把真菌群的阶段性变化讲清楚，而不是简单复制细菌群的写法。

这张图最应该传递的一句话是：

`真菌群在胃癌前病变进展中呈现阶段性重塑特征，AG 阶段首先表现为丰富度下降，而 IM/LGIN 阶段进一步出现更明确的群落结构分离与差异分类群改变。`

同时必须注意：

- 当前真菌数据应作为 `parallel mycobiome analysis` 书写；
- 不要把这张图命名或解读为“HP分层真菌群主结果图”；
- 二分类随机森林和生态注释是支持模块，不应盖过分阶段主线。

---

## 1 Figure 4 最推荐的最终构成

建议采用 `6-panel` 主结构：

- `Figure 4A`：真菌三组总体组成图
- `Figure 4B`：AG vs NAG 的 alpha 多样性模块
- `Figure 4C`：真菌三组整体 beta ordination
- `Figure 4D`：pairwise beta 统计汇总图
- `Figure 4E`：IM/LGIN vs NAG 的差异真菌图
- `Figure 4F`：GPC/GPL vs NAG 的随机森林验证模块

推荐拼版：

- 上排：`4A + 4B`
- 中排：`4C + 4D`
- 下排：`4E + 4F`

如果版面偏紧，可以把 `4A` 或 `4F` 缩小，但尽量保留：

- `4B`
- `4D`
- `4E`

因为这三部分最能体现真菌群的阶段性主线。

---

## 2 Figure 4 总体素材清单

### 2.1 三组总体组成图素材

- `真菌第一套方案/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/6_Genus_abund_Group_COND1.xlsx`
- `真菌第一套方案/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/5_Family_abund_Group_COND1.xlsx`
- `真菌第一套方案/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/2_Phylum_abund_Group_COND1.xlsx`

### 2.2 alpha 多样性素材

- `真菌第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/02_Alpha_Diversity/02_Alpha_plot/alpha_diversity.boxplot.observed_features.png`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/02_Alpha_Diversity/02_Alpha_plot/alpha_diversity.boxplot.chao1.png`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/02_Alpha_Diversity/02_Alpha_plot/alpha_diversity.boxplot.faith_pd.png`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/02_Alpha_Diversity/02_Alpha_plot/alpha_diversity.boxplot.simpson_e.png`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/02_Alpha_Diversity/03_Alpha_Diff/alpha_diversity_pval.txt`

### 2.3 三组整体 beta 素材

- `真菌第一套方案/summary/04_Alpha_Beta_Diversity/02_Beta_Distance_Matrix/bray_curtis_distance/distance-matrix.xlsx`
- `真菌第一套方案/summary/01_Sample_info/sample_map.txt`

### 2.4 pairwise beta 统计素材

- `真菌第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/03_Beta_Diversity/08_Adonis/jaccard_adonis.txt`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_AG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_AG/03_Beta_Diversity/08_Adonis/jaccard_adonis.txt`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/03_Beta_Diversity/08_Adonis/jaccard_adonis.txt`

### 2.5 主差异真菌素材

- `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_barplot.png`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_cladogram.png`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe.txt`

### 2.6 随机森林验证素材

- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/03_Random_Forests/6_Genus_Random_Forests_MeanDecreaseAccuracy.png`
- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/03_Random_Forests/6_Genus_ROC_MeanDecreaseAccuracy.png`
- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt`
- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/03_Beta_Diversity/08_Adonis/jaccard_adonis.txt`

### 2.7 可选生态注释素材

- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/FungalTraits/01_Stacked_bar/FungalTraits_primaryMode_Group_stackedbar.png`
- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/FungalTraits/00_Abund/FungalTraits_primaryMode_Group.txt`
- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/FUNGuild/02_STAMP/guild_stamp.png`
- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/FUNGuild/02_STAMP/guild_stamp.txt`

---

## 3 Figure 4A：真菌三组总体组成图

## 3.1 这张 panel 想讲什么

这张图的功能是建立一个总体印象：

- 真菌群在不同病理阶段并不是完全静止的；
- 但主故事仍然要落在多样性和结构重塑上，而不是单纯的丰度柱状图。

### 3.2 最推荐素材

首选：

- `真菌第一套方案/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/6_Genus_abund_Group_COND1.xlsx`

备选：

- `真菌第一套方案/summary/03_ASV_Taxonomy/02_Taxonomy_Abund/02_Relative_abund/5_Family_abund_Group_COND1.xlsx`

### 3.3 这一 panel 是“直接拿”还是“重绘”

`必须重绘`

原因：

- 需要与细菌群主图风格统一；
- 文章主图更适合统一配色、排序和字体。

### 3.4 推荐图形形式

首选：

- `Top 10-12 genus` 相对丰度堆叠柱状图

如果 genus 标签太碎：

- 改用 `family`

### 3.5 这张图旁边最适合配的一句结果话术

`真菌群在 NAG、AG 和 IM/LGIN 三组之间表现出一定的优势分类群组成差异，为后续多样性与结构分析提供了总体背景。`

---

## 4 Figure 4B：AG vs NAG 的 alpha 多样性模块

## 4.1 为什么这张 panel 很关键

这是整张真菌图最能体现“阶段性变化”的第一步：

- AG 阶段首先出现 richness 下降；
- 因而这里应作为真菌主线的开篇结果。

### 4.2 最推荐素材

主推荐 3 个指标：

- `alpha_diversity.boxplot.observed_features.png`
- `alpha_diversity.boxplot.chao1.png`
- `alpha_diversity.boxplot.faith_pd.png`

可选第 4 个指标：

- `alpha_diversity.boxplot.simpson_e.png`

统计来源：

- `alpha_diversity_pval.txt`

### 4.3 当前可直接写入的显著性信息

`AG vs NAG`：

- `observed_features: p.adj=0.00459`
- `chao1: p.adj=0.00459`
- `faith_pd: p.adj=0.00459`
- `ace: p.adj=0.00459`
- `goods_coverage: p.adj=0.00556`
- `simpson_e: p.adj=0.00556`

### 4.4 这一 panel 是“直接拿”还是“重绘”

推荐两种策略：

快速出稿：

- `直接拼接现成 boxplot 图`

正式投稿前：

- `按选定的 3 个指标统一重绘`

如果你当前重点是先把文章框架搭稳，建议先直接使用现成图。

### 4.5 推荐拼法

做成一个 `3-panel` 小模块：

- 左：`observed_features`
- 中：`chao1`
- 右：`faith_pd`

若要加 evenness：

- 在右下角增加一个小号 `simpson_e`

### 4.6 这张图旁边最适合配的一句结果话术

`与 NAG 相比，AG 阶段真菌群的丰富度及系统发育多样性指标已出现显著下降，提示真菌生态变化可在癌前病变早期阶段即被观察到。`

---

## 5 Figure 4C：真菌三组整体 beta ordination

## 5.1 这张 panel 想讲什么

说明三组真菌群在整体结构上存在随病变进展逐步重排的趋势。

### 5.2 最推荐素材

- `真菌第一套方案/summary/04_Alpha_Beta_Diversity/02_Beta_Distance_Matrix/bray_curtis_distance/distance-matrix.xlsx`
- `真菌第一套方案/summary/01_Sample_info/sample_map.txt`

### 5.3 这一 panel 是“直接拿”还是“重绘”

`必须重绘`

原因：

- 主图需要三组总览；
- 当前现成 PCoA 文件主要是 pairwise 结果。

### 5.4 推荐图形形式

首选：

- `Bray-Curtis PCoA`

### 5.5 绘图建议

- 三组颜色沿用全文同一病理配色。
- 可加 95% 置信椭圆，但不宜画得过度饱满。
- 图中可加小字：
  - `stage-dependent compositional remodeling of the mycobiome`

### 5.6 这张图旁边最适合配的一句结果话术

`整体排序分析提示真菌群在不同病理阶段之间存在随病变进展逐渐增强的群落结构重排趋势。`

---

## 6 Figure 4D：pairwise beta 统计汇总图

## 6.1 这张 panel 想讲什么

这张图负责把真菌故事的“阶段顺序”讲清楚：

- `AG vs NAG`：首先出现 alpha 下降，并伴随 Jaccard 差异；
- `IM/LGIN vs AG`：进入过渡阶段，结构差异开始增强；
- `IM/LGIN vs NAG`：形成目前最强的真菌结构差异信号。

### 6.2 最推荐图形

首选：

- `热图`

备选：

- `气泡图`

### 6.3 推荐横纵轴

- 横轴：`AG vs NAG`、`IM/LGIN vs AG`、`IM/LGIN vs NAG`
- 纵轴：`Bray-Curtis`、`Jaccard`

格内显示：

- `R2`

颜色或点大小表示：

- `P value`

### 6.4 需要填入的统计值

| 比较 | Bray-Curtis | Jaccard |
| --- | --- | --- |
| `AG vs NAG` | `R2=0.0153, P=0.359` | `R2=0.0244, P=0.001` |
| `IM/LGIN vs AG` | `R2=0.0523, P=0.094` | `R2=0.0474, P=0.077` |
| `IM/LGIN vs NAG` | `R2=0.0232, P=0.028` | `R2=0.0199, P=0.049` |

### 6.5 这一 panel 是“直接拿”还是“重绘”

`必须重绘`

原因：

- 这是对整条进展线的统计摘要；
- 用一张汇总图比堆砌 6 份原始 txt 更清楚。

### 6.6 这张图旁边最适合配的一句结果话术

`进一步的两两比较显示，真菌群在 AG 与 NAG 之间首先表现为以存在/缺失为主的群落差异，而到 IM/LGIN 阶段则出现更明确的整体结构重排。`

---

## 7 Figure 4E：IM/LGIN vs NAG 的差异真菌图

## 7.1 为什么这张 panel 要选 `IM/LGIN vs NAG`

因为这是当前真菌主线中最适合作为“主差异真菌”展示的一组：

- Bray-Curtis 与 Jaccard 均达到显著或接近显著；
- 病理跨度最大；
- 与文章主旨中的“晚期癌前病变阶段真菌群重塑增强”最一致。

### 7.2 推荐素材

主素材：

- `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_barplot.png`

补充素材：

- `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe_cladogram.png`
- `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe.txt`

### 7.3 这一 panel 是“直接拿”还是“重绘”

优先方案：

- `主图先直接用 LEfSe_barplot.png`

更高质量方案：

- 基于 LEfSe 结果重绘一张更简洁的横向条形图

### 7.4 当前最值得点名的差异真菌

`IM/LGIN` 方向可优先点：

- `Dictyosporiaceae`
- `Verrucoccum`
- `Verrucoccum_coppinsii`
- `Aspergillus`

`NAG` 方向可优先点：

- `Sordariomycetes`
- `Malassezia_restricta`
- `Coprinellus`

### 7.5 这张图旁边最适合配的一句结果话术

`LEfSe 分析提示，IM/LGIN 阶段与 NAG 相比已形成较为明确的差异真菌群谱，支持晚期癌前病变阶段真菌群重塑进一步增强。`

---

## 8 Figure 4F：GPC/GPL vs NAG 的随机森林验证模块

## 8.1 这张 panel 想讲什么

这部分承担“二分类验证 + 候选标志物探索”的角色：

- 在将病变样本合并后，真菌群仍可形成一定区分能力；
- 但这部分应被写成支持性验证，而不是替代三组进展主线。

### 8.2 推荐素材

- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/03_Random_Forests/6_Genus_Random_Forests_MeanDecreaseAccuracy.png`
- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/03_Random_Forests/6_Genus_ROC_MeanDecreaseAccuracy.png`

支持性统计可在图注或正文补一句：

- `Bray-Curtis: R2=0.0154, P=0.147`
- `Jaccard: R2=0.0198, P=0.003`

### 8.3 这一 panel 是“直接拿”还是“重绘”

推荐：

- `直接拿现成图`

原因：

- 随机森林和 ROC 已经是可直接拼版的现成输出；
- 这部分主要承担验证作用。

### 8.4 推荐拼法

一个横向双 panel 模块：

- 左：`Random forest importance`
- 右：`ROC`

主图优先选择：

- `6_Genus` 版本

`7_Species` 版本可放补充图。

### 8.5 这张图旁边最适合配的一句结果话术

`在将病变样本整体合并为 GPC/GPL 后，属水平随机森林模型仍可提供一定的分类支持，提示真菌群具备作为候选判别标志物的潜力。`

---

## 9 真菌生态注释的推荐去向

## 9.1 是否建议放入 Figure 4 主图

`不建议优先塞进 Figure 4 主图`

因为主图已经包含：

- 组成
- alpha
- beta
- LEfSe
- random forest

再加入生态注释会显得过满。

### 9.2 最推荐的去向

- 放补充图
- 或并入 `Figure 5` 的综合模式图解释

### 9.3 如果你确实想加一个生态支持小 panel

优先选择：

- `FungalTraits_primaryMode_Group_stackedbar.png`

因为这张图比 `guild_stamp.png` 更容易转化为讨论语句。

### 9.4 当前最适合写进讨论的生态方向

`GPC/GPL` 相对更高：

- `litter_saprotroph`
- `animal_parasite`

`NAG` 相对更高：

- `soil_saprotroph`
- `plant_pathogen`

但必须注明：

- 这些生态注释更适合作为支持性趋势；
- 不宜拔高为机制结论。

---

## 10 Figure 4 的推荐拼版方案

主文首选：

- 上排：`4A` + `4B`
- 中排：`4C` + `4D`
- 下排：`4E` + `4F`

如果版面偏紧：

- 保留 `4B + 4D + 4E + 4F`
- 将 `4A` 移至补充图

---

## 11 Figure 4 的一句话结果结构

后面写结果时，可以按下面这个逻辑：

1. 先用 `4A` 交代真菌群总体组成存在阶段差异背景。
2. 再用 `4B` 说明 AG 阶段首先出现丰富度下降。
3. 接着用 `4C` 和 `4D` 说明真菌群结构差异随病变进展逐渐增强，并在 `IM/LGIN vs NAG` 中最清楚。
4. 然后用 `4E` 展示代表性的差异真菌群谱。
5. 最后用 `4F` 说明二分类随机森林提供了支持性判别信息。

---

## 12 Figure 4 不建议加入主图的内容

- 所有 alpha 指标全部铺满
- `AG vs NAG` 的 LEfSe 大图
- `IM/LGIN vs AG` 的 LEfSe 大图
- FUNGuild 与 FungalTraits 同时并入主图
- 共现网络图

这些内容更适合放补充图。

---

## 13 Figure 4 可放入补充图的候选内容

### 补充图 4S1

- `AG vs NAG` 的 LEfSe 图

### 补充图 4S2

- `IM/LGIN vs AG` 的 LEfSe 图

### 补充图 4S3

- `7_Species_Random_Forests_MeanDecreaseAccuracy.png`
- `7_Species_ROC_MeanDecreaseAccuracy.png`

### 补充图 4S4

- `FungalTraits_primaryMode_Group_stackedbar.png`
- `guild_stamp.png`

---

## 14 Figure 4 图注草稿

`Figure 4. Stage-dependent mycobiome alterations across gastric precancerous progression. (A) Relative abundance profile of dominant fungal taxa across NAG, AG, and IM/LGIN groups. (B) Representative alpha-diversity indices showing reduced fungal richness in AG compared with NAG. (C) Bray-Curtis-based PCoA showing the overall compositional trend across lesion progression. (D) Summary of pairwise PERMANOVA results based on Bray-Curtis and Jaccard distances. (E) Representative differential fungal taxa identified between IM/LGIN and NAG by LEfSe. (F) Supportive binary validation of GPC/GPL versus NAG using genus-level random forest and ROC analysis.`

---

## 15 Figure 4 出图前核对清单

1. 是否明确将真菌群定位为 `parallel mycobiome analysis`，而非 HP 分层真菌队列。
2. `4B` 是否真正突出“AG 先出现 richness 下降”的阶段性信息。
3. `4D` 是否清楚体现“IM/LGIN 阶段结构差异增强”的主线。
4. `4E` 是否使用 `IM/LGIN vs NAG` 作为主差异真菌展示。
5. `4F` 是否仅作为支持性验证，而未盖过三组进展主线。
6. 是否把生态注释控制在支持性层级。

如果这 6 项都满足，`Figure 4` 的主线就已经很清楚了。
