# HP阳性第一套方案取数与作图任务书

## 1. 文档定位

这份任务书只对应 `HP阳性第一套方案`，目的是把这一套数据拆解成可以直接分派给学生执行的取数、核对、作图和结果整理任务。

这套方案是全文中“HP阳性背景下细菌群随病变进展变化”的核心证据，主要服务于主文 `Figure 2`，同时为全文 `Figure 1` 提供样本量、分析层级和技术路线信息。

本任务书不处理下列内容：

- `HP阳性第二套方案` 的二分类 `GPC_GPL_vs_NAG`
- HP阴性细菌群结果
- 真菌结果
- 跨菌界配对分析

本方案固定样本构成为：

- `NAG 34`
- `AG 7`
- `IM_LGIN 27`

本方案固定比较为：

- `AG_vs_NAG`
- `IM_LGIN_vs_AG`
- `IM_LGIN_vs_NAG`

## 2. 先把这套数据的角色讲清楚

这套数据不是验证队列，而是“进展轨迹队列”。

它最适合回答的问题是：

`在 HP 阳性背景下，胃黏膜由 NAG 进展到 AG，再进展到 IM/LGIN 的过程中，细菌群组成和群落结构是否发生阶段性变化。`

因此，文章主线必须围绕“分阶段比较”来写，而不是围绕简单二分类来写。

按照当前结果强弱，建议的叙事优先级如下：

1. `IM_LGIN_vs_NAG` 作为主比较，承担最强结果展示。
2. `IM_LGIN_vs_AG` 作为中后期变化补充。
3. `AG_vs_NAG` 作为早期变化提示。

当前已核对的重要统计结果如下：

- `AG_vs_NAG`：Bray-Curtis Adonis `R2=0.0346, P=0.163`；Jaccard Adonis `R2=0.0268, P=0.242`
- `IM_LGIN_vs_AG`：Bray-Curtis Adonis `R2=0.0520, P=0.076`；Jaccard Adonis `R2=0.0407, P=0.039`
- `IM_LGIN_vs_NAG`：Bray-Curtis Adonis `R2=0.0270, P=0.065`；Jaccard Adonis `R2=0.0229, P=0.037`

Alpha 多样性三组两两比较当前均未见稳定显著性，因此 alpha 只放补充，不放主文核心 panel。

## 3. 文件夹总览与打开顺序

建议学生按下面顺序打开文件夹，不要一上来就直接点差异菌图。

### 3.1 第一步：先开样本信息文件夹

路径：

`C:\Users\tcj20\Desktop\codex\胃癌\HP阳性第一套方案\summary\01_Sample_info`

必须先打开的文件：

- `sample_info.txt`
- `sample_map.txt`
- `Group_color.txt`

这一步的任务不是作图，而是建立样本台账。

每个文件的用途如下：

- `sample_info.txt`：核对送样名称、文库名称、分析名称、分组名称，确认样本总数和分组是否正确。
- `sample_map.txt`：后续重绘 PCoA、整理比较组时使用，重点看 `#SampleID` 和 `COND1`。
- `Group_color.txt`：供应商默认配色文件，后续可参考但不必完全沿用。

这一步必须产出：

- 一份样本台账
- 一份样本数核对结果
- 一份分组名称统一表

验收标准：

- 分组必须核对为 `NAG 34 / AG 7 / IM_LGIN 27`
- `sample_info.txt` 与 `sample_map.txt` 中的样本命名必须一一对应
- 后续所有图的分组顺序固定为 `NAG -> AG -> IM_LGIN`

### 3.2 第二步：开质控文件夹

路径：

`C:\Users\tcj20\Desktop\codex\胃癌\HP阳性第一套方案\summary\02_QC`

优先打开：

- `CleanData_stat.txt`
- `total_stat.txt`
- `all_samples_len_dist.xlsx`

这一步主要是给方法和结果补“测序质量概况”，不直接承担主文图。

每个文件的作用如下：

- `CleanData_stat.txt`：给出每个样本的 `Raw_Reads、Valid_Tags、Valid%、Q20%、Q30%、GC%`
- `total_stat.txt`：给出所有样本整体测序量、平均有效序列数和标准差
- `all_samples_len_dist.xlsx`：给出序列长度分布，主要用于方法补充

这一步建议只做一份 QC 摘要表，不要花太多时间做漂亮图片。

### 3.3 第三步：开整体 ASV 与分类学文件夹

路径：

`C:\Users\tcj20\Desktop\codex\胃癌\HP阳性第一套方案\summary\03_ASV_Taxonomy`

必须先开的文件：

- `01_ASV_Tax\feature-table_statistics.txt`
- `02_Taxonomy_Abund\02_Relative_abund\6_Genus_abund_Group_COND1.txt`

建议同步了解但不作为第一轮重点的文件：

- `01_ASV_Tax\ASV_table_with_taxonomy_rarefied.txt`
- `02_Taxonomy_Abund\02_Relative_abund\5_Family_abund_Group_COND1.txt`
- `02_Taxonomy_Abund\02_Relative_abund\2_Phylum_abund_Group_COND1.txt`

这一步承担两个任务：

1. 核对测序深度和 ASV 概况
2. 为 `Figure 2A` 提供三组整体属水平相对丰度数据

### 3.4 第四步：开整体 alpha/beta 文件夹

路径：

`C:\Users\tcj20\Desktop\codex\胃癌\HP阳性第一套方案\summary\04_Alpha_Beta_Diversity`

必须先开的文件：

- `01_Alpha_Index\01_Alpha_Index\alpha_diversity.txt`
- `02_Beta_Distance_Matrix\bray_curtis_distance\distance-matrix.tsv`
- `02_Beta_Distance_Matrix\jaccard_distance\distance-matrix.tsv`

这一步的关键点是：

- `alpha_diversity.txt` 是整体样本层面的 alpha 原值
- `distance-matrix.tsv` 是三组总体 beta 的距离矩阵
- 这里没有现成的“三组总体 PCoA 最终图”，因此 `Figure 2B` 需要根据距离矩阵重新计算坐标并重绘

### 3.5 第五步：开比较分析总文件夹

路径：

`C:\Users\tcj20\Desktop\codex\胃癌\HP阳性第一套方案\summary\06_Comparative_analysis\COND1`

这里面只有三个比较：

- `AG_vs_NAG`
- `IM_LGIN_vs_AG`
- `IM_LGIN_vs_NAG`

每个比较下面都包含：

- `00_ASV_Tax_table`
- `01_Taxonomy`
- `02_Alpha_Diversity`
- `03_Beta_Diversity`
- `04_Venn`
- `05_Diff_Taxa`
- `06_Function_Prediciton`
- `07_Co_occurrenc_Network`

需要学生明确：

- `00_ASV_Tax_table` 是该比较的原始子集数据
- `02_Alpha_Diversity` 用来拿 alpha 显著性
- `03_Beta_Diversity` 用来拿 Adonis 和排序图
- `05_Diff_Taxa` 用来拿 LEfSe、MetagenomeSeq 和非参数差异结果
- `06_Function_Prediciton` 只是支持性功能结果
- `04_Venn` 和 `07_Co_occurrenc_Network` 默认不进主文

## 4. 文件优先级

为了防止学生陷入“目录很多但不知道先做什么”的状态，建议把文件分成三层优先级。

### 4.1 一级文件：必须优先处理

- `01_Sample_info\sample_info.txt`
- `01_Sample_info\sample_map.txt`
- `03_ASV_Taxonomy\01_ASV_Tax\feature-table_statistics.txt`
- `03_ASV_Taxonomy\02_Taxonomy_Abund\02_Relative_abund\6_Genus_abund_Group_COND1.txt`
- 各比较目录下 `02_Alpha_Diversity\03_Alpha_Diff\alpha_diversity_pval.txt`
- 各比较目录下 `03_Beta_Diversity\08_Adonis\bray_curtis_adonis.txt`
- 各比较目录下 `03_Beta_Diversity\08_Adonis\jaccard_adonis.txt`
- 各比较目录下 `05_Diff_Taxa\01_LEfSe\LEfSe.txt`
- `Report\final_report\ACGT101_16SRNA_ITS_PCR_report.html`

### 4.2 二级文件：主图完成后再处理

- 各比较目录下 `05_Diff_Taxa\00_NonparametricTests\00_Diff_result\6_Genus_abund_diff.txt`
- 各比较目录下 `05_Diff_Taxa\02_MetagenomeSeq\6_Genus_metagenomeSeq_result.txt`
- 各比较目录下 `03_Beta_Diversity\03_PCoA`
- 各比较目录下 `03_Beta_Diversity\04_NMDS`
- `02_QC` 内的长度分布和 FastQC 压缩包

### 4.3 三级文件：最后再看

- 各比较目录下 `06_Function_Prediciton`
- 各比较目录下 `04_Venn`
- 各比较目录下 `07_Co_occurrenc_Network`

## 5. 主文 Figure 2 的完整作图路线

`Figure 2` 建议固定为 `5-panel` 结构：

1. `Figure 2A`：三组属水平相对丰度堆叠柱图
2. `Figure 2B`：三组总体 beta 多样性排序图
3. `Figure 2C`：三个两两比较的 beta 统计汇总图
4. `Figure 2D`：`IM_LGIN_vs_NAG` 的主差异菌群图
5. `Figure 2E`：三组阶段性差异菌群整合图

主图不建议放 alpha，多余的验证结果放补充材料。

## 6. Figure 2A 任务书：三组属水平相对丰度堆叠柱图

### 6.1 目的

这张图的任务是先建立总体印象，即三组样本在属水平的组成存在可见重排趋势。

### 6.2 需要打开的文件夹

- `03_ASV_Taxonomy`
- `03_ASV_Taxonomy\02_Taxonomy_Abund\02_Relative_abund`

### 6.3 需要打开的文件

- `6_Genus_abund_Group_COND1.txt`
- 备选：`5_Family_abund_Group_COND1.txt`

### 6.4 具体怎么取数

1. 打开 `6_Genus_abund_Group_COND1.txt`
2. 核对列名是否为 `Genus、AG、IM_LGIN、NAG`
3. 以三组平均相对丰度之和或平均值进行排序
4. 选择前 `15-20` 个属
5. 剩余低丰度属合并为 `Others`
6. 输出一张绘图用整理表，列顺序固定为 `NAG、AG、IM_LGIN`

### 6.5 图形要求

- 图形类型：堆叠柱图
- 水平：属水平
- 横轴顺序：`NAG -> AG -> IM_LGIN`
- 颜色：固定一套颜色，不要每次自动换色
- 图中必须保留 `Helicobacter`，即便它非常高丰度也不能删

### 6.6 这张图不能怎么做

- 不能直接截图供应商现成图
- 不能把列顺序保留成 `AG、IM_LGIN、NAG`
- 不能因为 `Helicobacter` 占比高就直接删除
- 不能把 phylum 图拿来代替 genus 图

### 6.7 建议写进结果里的提示

当前总体丰度表显示，`Helicobacter` 在三组中均占较高比例；此外 `Sphingomonas、Pseudomonas、Veillonella、Prevotella、Ralstonia` 在 IM_LGIN 组相对丰度更高，适合作为观察性描述的候选对象，但是否写成差异菌还要以后续 LEfSe 为准。

### 6.8 学生交付物

- `Figure2A_原始取数表.xlsx`
- `Figure2A_作图源文件`
- `Figure2A_2句结果说明.docx` 或文本稿

## 7. Figure 2B 任务书：三组总体 beta 多样性排序图

### 7.1 目的

这张图用于展示三组样本在整体群落结构层面是否出现分离趋势。

### 7.2 需要打开的文件夹

- `04_Alpha_Beta_Diversity`
- `01_Sample_info`

### 7.3 需要打开的文件

- `02_Beta_Distance_Matrix\bray_curtis_distance\distance-matrix.tsv`
- `02_Beta_Distance_Matrix\jaccard_distance\distance-matrix.tsv`
- `sample_map.txt`

### 7.4 具体怎么取数

1. 先用 `sample_map.txt` 确认每个 `#SampleID` 对应的分组
2. 读取 `bray_curtis_distance\distance-matrix.tsv`
3. 基于距离矩阵重新计算 PCoA 坐标
4. 把样本分组信息映射到坐标文件中
5. 重绘三组总体 PCoA 图
6. `Jaccard` 重复同样流程，作为备选或补充图

### 7.5 图形要求

- 主文优先使用 `Bray-Curtis`
- `Jaccard` 可以放补充或作为小 panel
- 每组点颜色固定
- 尽量标注解释度百分比
- 图例顺序必须与正文一致，即 `NAG、AG、IM_LGIN`

### 7.6 重要提醒

`Figure 2B` 不能直接用三组 pairwise 目录下的 PCoA 图来拼，因为那样得到的是多个两组图，不是整体三组图。

### 7.7 学生交付物

- `Figure2B_bray_坐标表.xlsx`
- `Figure2B_bray_PCoA`
- `Figure2B_jaccard_PCoA`
- `Figure2B_2句结果说明`

## 8. Figure 2C 任务书：三个两两比较的 beta 统计汇总图

### 8.1 目的

这张图是这套数据里最适合交代“群落结构变化强度”的数值图。

### 8.2 需要打开的文件夹

- `AG_vs_NAG\03_Beta_Diversity\08_Adonis`
- `IM_LGIN_vs_AG\03_Beta_Diversity\08_Adonis`
- `IM_LGIN_vs_NAG\03_Beta_Diversity\08_Adonis`

### 8.3 需要打开的文件

- `bray_curtis_adonis.txt`
- `jaccard_adonis.txt`

### 8.4 具体怎么取数

每个比较都要提取：

- `R2`
- `F`
- `Pr(>F)` 即 `P`

提取完成后，整理成一个 `3 x 2` 的汇总表：

- 行：`AG_vs_NAG`、`IM_LGIN_vs_AG`、`IM_LGIN_vs_NAG`
- 列：`Bray-Curtis`、`Jaccard`

### 8.5 已核对结果

- `AG_vs_NAG`：Bray `R2=0.0346, P=0.163`；Jaccard `R2=0.0268, P=0.242`
- `IM_LGIN_vs_AG`：Bray `R2=0.0520, P=0.076`；Jaccard `R2=0.0407, P=0.039`
- `IM_LGIN_vs_NAG`：Bray `R2=0.0270, P=0.065`；Jaccard `R2=0.0229, P=0.037`

### 8.6 图形要求

优先推荐两种画法二选一：

1. 热图：颜色表示 `R2`，格内标注 `P`
2. 点图：横轴 `R2`，点形或颜色区分 `Bray/Jaccard`，旁边标 `P`

建议默认用热图，因为一页里更紧凑。

### 8.7 这张图要传达的结论

- `AG_vs_NAG` 结构差异弱
- `IM_LGIN_vs_AG` 和 `IM_LGIN_vs_NAG` 在 Jaccard 距离下达到统计学显著
- 病变进展越靠后，结构差异越容易被捕捉

### 8.8 学生交付物

- `Figure2C_beta统计汇总表.xlsx`
- `Figure2C_热图或点图`
- `Figure2C_2句结果说明`

## 9. Figure 2D 任务书：IM_LGIN_vs_NAG 主差异菌群图

### 9.1 目的

这张图是全文里 HP 阳性细菌群最重要的差异菌群展示图。

### 9.2 为什么固定选 IM_LGIN_vs_NAG

因为这个比较最能代表“病变终末阶段相对于非萎缩性胃炎的整体偏移”，同时当前 beta 结果和 LEfSe 结果都更适合承担主发现。

### 9.3 需要打开的文件夹

- `IM_LGIN_vs_NAG\05_Diff_Taxa\01_LEfSe`

### 9.4 需要打开的文件

- `LEfSe.txt`
- `LEfSe_barplot.png`
- `LEfSe_cladogram.png`

### 9.5 具体怎么取数

1. 先以 `LEfSe.txt` 为准，不要先看 png
2. 提取字段 `Taxa、Group、LDA、P.adj`
3. 把同一分支的重复层级先标记出来
4. 主图优先保留最有解释力的 `genus/family/order` 层级
5. 物种层级和完全重复的父子节点可以挪到补充材料

### 9.6 当前可优先关注的菌群

`IM_LGIN` 倾向升高的候选信号：

- `Bacteroidales`
- `Burkholderiaceae`
- `Ralstonia`
- `Phyllobacterium`
- `Ruminococcaceae_unclassified`
- `Roseateles`
- `Bacteroidaceae`

`NAG` 倾向升高的候选信号：

- `Caulobacteraceae_unclassified`
- `Acinetobacter`
- `Chitinophagales`
- `Chitinophagaceae`
- `Terrimonas`

### 9.7 图形要求

- 主文建议重绘为横向 LDA 柱图
- 每侧保留 `5-8` 个代表性条目即可
- 左右两边分别对应 `NAG` 和 `IM_LGIN`
- `LEfSe_cladogram` 可放补充，不建议直接放主文

### 9.8 这张图不能怎么做

- 不能把所有层级一股脑全部塞进主文
- 不能只看 `LEfSe_barplot.png` 就抄结论
- 不能把父子层级重复条目当作多个独立发现

### 9.9 学生交付物

- `Figure2D_LEfSe原始整理表.xlsx`
- `Figure2D_LDA_barplot`
- `Figure2D_2句结果说明`

## 10. Figure 2E 任务书：阶段性差异菌群整合图

### 10.1 目的

这张图的作用是把三个比较放到同一页里，讲清楚哪些菌出现在早期变化，哪些菌出现在中后期变化，哪些菌出现在终末比较。

### 10.2 需要打开的文件夹

- `AG_vs_NAG\05_Diff_Taxa\01_LEfSe`
- `IM_LGIN_vs_AG\05_Diff_Taxa\01_LEfSe`
- `IM_LGIN_vs_NAG\05_Diff_Taxa\01_LEfSe`

### 10.3 需要打开的文件

- 三个比较的 `LEfSe.txt`

### 10.4 具体怎么取数

1. 三个比较都提取 `Taxa、Group、LDA、P.adj`
2. 先做一张“完整 LEfSe 表”
3. 再做一张“展示层级表”，优先保留 genus，其次 family，再次 order
4. 同一个菌如果在多个比较中出现，要统一名字和层级
5. 整理出一张适合气泡图或整合表的标准化结果表

### 10.5 当前建议优先保留的代表性结果

`AG_vs_NAG`：

- `AG` 侧优先关注 `Lactobacillus_buchneri、Leuconostoc、Enterobacter、Sphingobacterium`
- `NAG` 侧优先关注 `Rhodocyclaceae、Weeksellaceae`

`IM_LGIN_vs_AG`：

- `IM_LGIN` 侧优先关注 `Bacteroidales、Prevotellaceae、Veillonellaceae、Burkholderiaceae、Ralstonia`
- `AG` 侧优先关注 `Lactobacillus_buchneri、Weissella、Terrimonas、Enterobacter`

`IM_LGIN_vs_NAG`：

- `IM_LGIN` 侧优先关注 `Bacteroidales、Burkholderiaceae、Ralstonia、Phyllobacterium`
- `NAG` 侧优先关注 `Caulobacteraceae_unclassified、Acinetobacter、Terrimonas`

### 10.6 图形要求

优先推荐两种表达方式：

1. 气泡图：横轴比较组，纵轴菌名，点大小表示 LDA 或效应强度，颜色表示富集方向
2. 整合表：按比较列出代表菌群、富集方向和统计值

如果学生作图能力参差不齐，优先先做整合表，再决定是否升级成气泡图。

### 10.7 学生交付物

- `Figure2E_三比较LEfSe整合表.xlsx`
- `Figure2E_整合图`
- `Figure2E_2句结果说明`

## 11. Supplementary Figure S1 任务书：alpha 多样性补充图

### 11.1 需要打开的文件夹

- 各比较目录下 `02_Alpha_Diversity`

### 11.2 需要打开的文件

- `03_Alpha_Diff\alpha_diversity_pval.txt`
- `02_Alpha_plot`

### 11.3 具体要求

只保留以下四个指标：

- `Shannon`
- `Simpson`
- `Observed_features`
- `Chao1`

当前三组比较 `p.adj` 均未达到显著，因此该组图只用于补充，不承担主结论。

### 11.4 已核对结论

- `AG_vs_NAG`：全部 `ns`
- `IM_LGIN_vs_AG`：全部 `ns`
- `IM_LGIN_vs_NAG`：全部 `ns`

## 12. Supplementary Figure S2 任务书：pairwise 排序图补充

### 12.1 需要打开的文件夹

- 各比较目录下 `03_Beta_Diversity`

### 12.2 需要打开的文件

- `03_PCoA`
- `04_NMDS`

### 12.3 任务要求

这组图的作用只是为 `Figure 2C` 提供可视化支持。

如果现成图质量尚可，可以直接留作补充；如果风格不统一，再统一重绘。

## 13. Supplementary Figure S3 任务书：非参数检验和 MetagenomeSeq 交叉验证

### 13.1 需要打开的文件夹

- 各比较目录下 `05_Diff_Taxa\00_NonparametricTests\00_Diff_result`
- 各比较目录下 `05_Diff_Taxa\02_MetagenomeSeq`

### 13.2 需要打开的文件

- `6_Genus_abund_diff.txt`
- `6_Genus_metagenomeSeq_result.txt`

### 13.3 任务要求

这一步不是重新发现新菌，而是核对 LEfSe 主结果的方向是否一致。

优先核对：

- 主文已准备展示的菌
- 方向是否一致
- 是否存在完全相反的结论

如果方向一致，可在正文或补充材料中作为稳健性说明。

## 14. Supplementary Figure S4 任务书：功能预测初筛

### 14.1 需要打开的文件夹

- 各比较目录下 `06_Function_Prediciton`

### 14.2 需要关注的模块

- `PICRUSt2`
- `FAPROTAX`
- `BugBase`
- `Tax4Fun2`

### 14.3 任务要求

功能预测只做初筛，不在第一轮主图中占位置。

第一轮只回答三个问题：

1. 是否存在多个方法都支持的稳定功能信号
2. 是否存在与病变进展方向一致的通路提示
3. 是否值得在讨论中用一句话带过

若不同模块结果互相矛盾，则先不写进主文。

## 15. Supplementary Figure S5 任务书：Venn 与共现网络备用图

### 15.1 需要打开的文件夹

- 各比较目录下 `04_Venn`
- 各比较目录下 `07_Co_occurrenc_Network`

### 15.2 任务要求

这一组默认不进入主文，不作为第一轮工作重点。

只有在导师明确要求增加生态网络描述时，才继续往下做。

## 16. 报告方法部分需要从哪里取信息

方法描述不要凭记忆写，统一从供应商报告核对关键词。

路径：

`C:\Users\tcj20\Desktop\codex\胃癌\HP阳性第一套方案\Report\final_report\ACGT101_16SRNA_ITS_PCR_report.html`

必须核对的方法关键词：

- `DADA2`
- `ASV`
- `Bray-Curtis`
- `Jaccard`
- `Adonis`
- `LEfSe`
- `MetagenomeSeq`
- `PICRUSt2`
- `FAPROTAX`
- `BugBase`

学生A的任务不是照抄整段，而是把这些方法写成论文方法语言的提纲。

## 17. 学生分工建议

### 17.1 学生A：样本与方法底稿

负责文件：

- `01_Sample_info`
- `02_QC`
- `Report\final_report\ACGT101_16SRNA_ITS_PCR_report.html`

必须交付：

- 样本台账
- QC 摘要
- 方法学关键词提纲

### 17.2 学生B：总体组成图与测序深度概况

负责文件：

- `03_ASV_Taxonomy\01_ASV_Tax`
- `03_ASV_Taxonomy\02_Taxonomy_Abund\02_Relative_abund`

必须交付：

- `Figure 2A`
- 测序深度摘要
- ASV 概况摘要

### 17.3 学生C：总体 beta 与 pairwise beta

负责文件：

- `04_Alpha_Beta_Diversity`
- 各比较目录下 `03_Beta_Diversity`

必须交付：

- `Figure 2B`
- `Figure 2C`
- `Supplementary Figure S2`

### 17.4 学生D：主差异菌群与阶段整合

负责文件：

- 各比较目录下 `05_Diff_Taxa\01_LEfSe`
- 各比较目录下 `05_Diff_Taxa\00_NonparametricTests`
- 各比较目录下 `05_Diff_Taxa\02_MetagenomeSeq`

必须交付：

- `Figure 2D`
- `Figure 2E`
- `Supplementary Figure S3`

### 17.5 学生E：支持性结果与总质控

负责文件：

- 各比较目录下 `06_Function_Prediciton`
- 各比较目录下 `04_Venn`
- 各比较目录下 `07_Co_occurrenc_Network`

必须交付：

- 功能预测初筛摘要
- 是否值得进补充材料的判断意见
- 全部图件的统一核对意见

## 18. 统一交付规范

每位学生必须提交三类材料：

1. 一份原始取数表
2. 一份可编辑图稿
3. 一份 `2-3` 句结果说明

原始取数表必须注明：

- 来源文件路径
- 使用的是 `txt` 还是 `xlsx`
- 使用了哪些列
- 是否删除了重复层级
- 是否合并为 `Others`
- 是否做过标准化或对数转换

建议统一命名规则：

- `A01_样本台账`
- `A02_QC摘要`
- `B01_Figure2A_取数表`
- `B02_Figure2A_图稿`
- `C01_Figure2B_bray坐标`
- `C02_Figure2C_beta统计汇总`
- `D01_Figure2D_LEfSe整理表`
- `D02_Figure2E_三比较整合表`
- `E01_功能预测初筛`

## 19. 易错点清单

以下问题必须提前提醒学生：

1. 不要把 `HP阳性第二套方案` 的 `GPC_GPL_vs_NAG` 混入本轮结果。
2. 不要只看现成 `png`，统计数字必须从 `txt/xlsx` 中提取。
3. 不要把三组总体 beta 和两组 pairwise beta 混为一谈。
4. 不要因为 alpha 无显著就删掉 alpha 原始整理工作，但也不要把 alpha 放进主文核心 panel。
5. `IM_LGIN_vs_NAG` 下存在 `03_Random_Forests`，但另外两组没有，不能强行要求三组都出机器学习图。
6. `LEfSe.txt` 中存在父子层级重复条目，主图必须去重。
7. 结果表述中不能使用“导致”“驱动”“证实机制”等因果用语。

## 20. 推荐完成顺序

若时间有限，建议严格按下面顺序推进：

1. 样本台账与方法关键词核对
2. `Figure 2A`
3. `Figure 2C`
4. `Figure 2D`
5. `Figure 2B`
6. `Figure 2E`
7. `Supplementary Figure S1-S3`
8. `Supplementary Figure S4-S5`

## 21. 最终验收标准

这一轮任务完成时，至少应满足以下条件：

1. 已形成一份可直接用于文章 `Figure 2` 制作的完整素材包。
2. 样本数、组别名称、比较方向全部统一。
3. 主文四个核心层面已经具备素材：总体组成、总体结构、pairwise beta 统计、主差异菌群。
4. 三个比较都已经完成 LEfSe 原始整理和 beta 统计整理。
5. 补充结果与支持性结果已经区分优先级，没有挤占主结论。

## 22. 一句话总结给学生

这套 `HP阳性第一套方案` 的工作，不是把所有目录都做成图，而是先用最关键的文件把 `Figure 2` 做扎实：先讲总体组成，再讲整体结构，再讲两两比较强度，最后讲主差异菌群和阶段性差异菌群。
