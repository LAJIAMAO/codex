# 学生D分工单：主差异菌群与阶段整合

## 1. 你的任务定位

你负责完成 `Figure 2D`、`Figure 2E` 和 `Supplementary Figure S3`，也就是差异菌群主结果部分。

你的任务不是机械地把 LEfSe 图搬出来，而是把三个比较中的代表性差异菌整理成文章能直接使用的结果。

## 2. 你只处理哪些文件

你需要分别进入以下三个比较目录：

- `AG_vs_NAG`
- `IM_LGIN_vs_AG`
- `IM_LGIN_vs_NAG`

### 2.1 差异菌主来源

每个比较必须打开：

- `05_Diff_Taxa\01_LEfSe\LEfSe.txt`

建议同步查看：

- `05_Diff_Taxa\01_LEfSe\LEfSe_barplot.png`
- `05_Diff_Taxa\01_LEfSe\LEfSe_cladogram.png`

### 2.2 交叉验证来源

每个比较建议打开：

- `05_Diff_Taxa\00_NonparametricTests\00_Diff_result\6_Genus_abund_diff.txt`
- `05_Diff_Taxa\02_MetagenomeSeq\6_Genus_metagenomeSeq_result.txt`

### 2.3 特别提醒

`IM_LGIN_vs_NAG` 目录下额外存在：

- `05_Diff_Taxa\03_Random_Forests`

这一块可以了解，但不是你当前主任务，不要因为它存在就把工作重点带偏。

## 3. 你要完成什么

### 3.1 完成 Figure 2D：IM_LGIN_vs_NAG 主差异菌群图

主比较固定为 `IM_LGIN_vs_NAG`。

你需要：

1. 以 `LEfSe.txt` 为准提取 `Taxa、Group、LDA、P.adj`
2. 标记重复的父子层级
3. 优先保留解释力更强的 `genus/family/order`
4. 重绘成横向 LDA barplot

### 3.2 完成 Figure 2E：三个比较的阶段性差异菌整合图

你需要把三个比较的 LEfSe 结果整合到一张标准化表中，然后做：

- 气泡图，或
- 整合表

优先保留代表性条目，而不是把所有层级一股脑塞进去。

### 3.3 完成 Supplementary Figure S3：交叉验证

你需要用非参数检验和 MetagenomeSeq 去核对主文准备展示的差异菌方向是否一致。

重点核对：

- 主文展示条目是否在其他方法中方向一致
- 是否出现相反结论
- 是否存在只在单一方法中出现、但缺少支持的条目

## 4. 当前建议优先关注的结果

### 4.1 `AG_vs_NAG`

建议优先关注：

- `AG` 富集：`Lactobacillus_buchneri、Leuconostoc、Enterobacter、Sphingobacterium`
- `NAG` 富集：`Rhodocyclaceae、Weeksellaceae`

### 4.2 `IM_LGIN_vs_AG`

建议优先关注：

- `IM_LGIN` 富集：`Bacteroidales、Prevotellaceae、Veillonellaceae、Burkholderiaceae、Ralstonia`
- `AG` 富集：`Lactobacillus_buchneri、Weissella、Terrimonas、Enterobacter`

### 4.3 `IM_LGIN_vs_NAG`

建议优先关注：

- `IM_LGIN` 富集：`Bacteroidales、Burkholderiaceae、Ralstonia、Phyllobacterium`
- `NAG` 富集：`Caulobacteraceae_unclassified、Acinetobacter、Terrimonas`

## 5. 你不需要做什么

- 不需要做总体组成图
- 不需要做 beta 排序图
- 不需要做 alpha 图
- 不需要做功能预测主筛

## 6. 你必须提交的文件

- `D01_Figure2D_LEfSe原始整理表.xlsx`
- `D02_Figure2D_LDA_barplot`
- `D03_Figure2E_三比较整合表.xlsx`
- `D04_Figure2E_整合图`
- `D05_SupplementaryFigureS3_交叉验证表.xlsx`
- `D06_2句结果说明.docx` 或 `.txt`

## 7. 验收标准

1. 主文差异菌必须优先依据 `LEfSe.txt`，不能只看 `png`。
2. 父子层级重复条目必须去重后再进主文。
3. `Figure 2D` 主比较必须固定为 `IM_LGIN_vs_NAG`。
4. `Figure 2E` 必须同时包含三个比较，不能只保留最显著的一组。
5. 交叉验证只用于增强稳健性，不能凭新方法再额外扩张出全新的主结论。

## 8. 注意事项

1. 不要把一个菌在不同层级重复写成多个独立发现。
2. 不要把随机森林结果误当成与 LEfSe 同等优先级的主证据。
3. 结果说明中不能用“导致”“驱动”“机制证明”之类表述。
4. 如果某个主文候选菌在交叉验证中方向相反，要单独标出来。

## 9. 一句话提醒

你的任务是把“哪些菌随病变进展而偏移、这些偏移出现在哪个阶段”整理清楚，让差异菌结果既精简又站得住。
