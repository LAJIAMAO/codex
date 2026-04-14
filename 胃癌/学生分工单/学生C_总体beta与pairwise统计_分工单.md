# 学生C分工单：总体 beta 与 pairwise 统计

## 1. 你的任务定位

你负责完成 `Figure 2B`、`Figure 2C` 和 `Supplementary Figure S2`，也就是这套数据中最重要的群落结构分析部分。

你的核心任务不是找差异菌，而是把“群落结构变化强度”讲清楚。

## 2. 你只处理哪些文件

### 2.1 三组总体 beta

路径：

`C:\Users\tcj20\Desktop\codex\胃癌\HP阳性第一套方案\summary\04_Alpha_Beta_Diversity`

必须打开：

- `02_Beta_Distance_Matrix\bray_curtis_distance\distance-matrix.tsv`
- `02_Beta_Distance_Matrix\jaccard_distance\distance-matrix.tsv`

同时需要：

- `C:\Users\tcj20\Desktop\codex\胃癌\HP阳性第一套方案\summary\01_Sample_info\sample_map.txt`

### 2.2 三个 pairwise 比较的 beta 统计

你需要分别进入：

- `AG_vs_NAG\03_Beta_Diversity`
- `IM_LGIN_vs_AG\03_Beta_Diversity`
- `IM_LGIN_vs_NAG\03_Beta_Diversity`

每个比较必须打开：

- `08_Adonis\bray_curtis_adonis.txt`
- `08_Adonis\jaccard_adonis.txt`

建议同步查看：

- `03_PCoA`
- `04_NMDS`

## 3. 你要完成什么

### 3.1 重绘 Figure 2B：三组总体 beta 排序图

你需要用整体距离矩阵自己重建三组总体 PCoA。

流程如下：

1. 读取 `sample_map.txt`
2. 读取 `Bray-Curtis distance-matrix.tsv`
3. 计算 PCoA 坐标
4. 合并分组信息
5. 重绘三组总体 PCoA
6. 用同样方法处理 `Jaccard`

主文默认使用 `Bray-Curtis`，`Jaccard` 可作为补充或小 panel。

### 3.2 制作 Figure 2C：三个比较的 beta 统计汇总图

你需要从三个比较的 `Adonis` 结果中提取：

- `R2`
- `F`
- `P`

然后整理成一张 `3 x 2` 的汇总图。

推荐两种画法：

1. 热图：颜色表示 `R2`，格内写 `P`
2. 点图：横轴 `R2`，点颜色区分 `Bray/Jaccard`

默认优先做热图。

### 3.3 做 Supplementary Figure S2

你需要核对各比较下的：

- `03_PCoA`
- `04_NMDS`

如果现成图质量还可以，就整理成补充图；如果风格差异太大，再统一重绘。

## 4. 当前已核对统计结果

这些数字你必须再自己核一遍，但当前已知结果如下：

- `AG_vs_NAG`：Bray `R2=0.0346, P=0.163`；Jaccard `R2=0.0268, P=0.242`
- `IM_LGIN_vs_AG`：Bray `R2=0.0520, P=0.076`；Jaccard `R2=0.0407, P=0.039`
- `IM_LGIN_vs_NAG`：Bray `R2=0.0270, P=0.065`；Jaccard `R2=0.0229, P=0.037`

这组结果说明：

- `AG_vs_NAG` 结构差异较弱
- `IM_LGIN_vs_AG` 与 `IM_LGIN_vs_NAG` 的 Jaccard 结果达到显著
- 病变越往后，群落结构差异越容易被捕捉

## 5. 你不需要做什么

- 不需要做 alpha 差异图
- 不需要做 LEfSe 差异菌图
- 不需要做功能预测

## 6. 你必须提交的文件

- `C01_Figure2B_bray_坐标表.xlsx`
- `C02_Figure2B_bray_PCoA`
- `C03_Figure2B_jaccard_PCoA`
- `C04_Figure2C_beta统计汇总表.xlsx`
- `C05_Figure2C_热图或点图`
- `C06_SupplementaryFigureS2`
- `C07_2句结果说明.docx` 或 `.txt`

## 7. 验收标准

1. `Figure 2B` 必须来自整体距离矩阵，不能拿 pairwise 图拼接冒充。
2. `Figure 2C` 中所有统计数字必须来自 `txt/xlsx`，不能从图上估读。
3. 三个比较都必须纳入汇总，不能只展示显著的两个。
4. 主文图中必须把 `AG_vs_NAG` 放进去，即使结果不显著。
5. 图中组名与比较方向必须与原始文件一致。

## 8. 注意事项

1. `总体三组 beta` 和 `pairwise beta` 是两件不同的事，不能混着画。
2. `P` 值和 `R2` 要一起交代，不能只报 `P`。
3. 如果你重绘 PCoA，图例和颜色必须与全项目统一。
4. 不要在结果说明里写“证实”或“导致”。

## 9. 一句话提醒

你的任务是把“群落结构有没有变、在哪一步更明显地变”讲清楚，这是全文里最重要的一组统计支撑。
