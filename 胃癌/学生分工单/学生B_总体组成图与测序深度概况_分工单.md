# 学生B分工单：总体组成图与测序深度概况

## 1. 你的任务定位

你负责把 `HP阳性第一套方案` 的整体 ASV 概况和总体分类学组成整理清楚，并完成主文 `Figure 2A`。

你的工作要解决两个问题：

1. 这批样本的测序深度和 ASV 概况如何
2. 三组样本在属水平上的总体组成是否存在可见重排趋势

## 2. 你只处理哪些文件

### 2.1 ASV 与测序概况

路径：

`C:\Users\tcj20\Desktop\codex\胃癌\HP阳性第一套方案\summary\03_ASV_Taxonomy\01_ASV_Tax`

必须打开：

- `feature-table_statistics.txt`
- `ASV_table_with_taxonomy_rarefied.txt`

### 2.2 总体分类学丰度

路径：

`C:\Users\tcj20\Desktop\codex\胃癌\HP阳性第一套方案\summary\03_ASV_Taxonomy\02_Taxonomy_Abund\02_Relative_abund`

必须打开：

- `6_Genus_abund_Group_COND1.txt`

建议同步查看：

- `5_Family_abund_Group_COND1.txt`
- `2_Phylum_abund_Group_COND1.txt`

## 3. 你要完成什么

### 3.1 做测序深度与 ASV 概况摘要

你需要从 `feature-table_statistics.txt` 提炼：

- 样本数
- ASV 总数
- 总计数
- 每样本计数范围
- 每样本计数中位数或平均水平

这部分不用画复杂图，但要整理成可写进方法/结果的摘要。

### 3.2 为 Figure 2A 整理属水平原始取数表

你需要打开 `6_Genus_abund_Group_COND1.txt`，按以下流程整理：

1. 核对列名为 `Genus、AG、IM_LGIN、NAG`
2. 按三组平均相对丰度高低排序
3. 选前 `15-20` 个属
4. 其余合并为 `Others`
5. 输出一张绘图表，列顺序固定改成 `NAG、AG、IM_LGIN`

### 3.3 画 Figure 2A

推荐图型：

- 属水平相对丰度堆叠柱图

固定要求：

- 横轴顺序必须是 `NAG -> AG -> IM_LGIN`
- 必须保留 `Helicobacter`
- 配色要固定，不要使用默认随机色板
- `Others` 要放在图例最后

### 3.4 补一版 family 级备选图

如果 genus 级别过于碎片化，你需要再用 `5_Family_abund_Group_COND1.txt` 做一版 family 级备选图，以便后续老师比较。

## 4. 当前已知可关注的总体趋势

当前总体丰度表显示，以下属值得优先关注：

- `Helicobacter`
- `Sphingomonas`
- `Pseudomonas`
- `Veillonella`
- `Prevotella`
- `Ralstonia`

其中 `IM_LGIN` 组中 `Sphingomonas、Pseudomonas、Veillonella、Prevotella、Ralstonia` 相对丰度更高，后续是否写进正文需要再与 LEfSe 结果核对。

## 5. 你不需要做什么

- 不需要做 alpha 显著性比较
- 不需要做 beta 排序图
- 不需要做 LEfSe 差异菌图
- 不需要做功能预测

## 6. 你必须提交的文件

- `B01_ASV概况摘要.xlsx`
- `B02_Figure2A_原始取数表.xlsx`
- `B03_Figure2A_genus_图稿`
- `B04_Figure2A_family_备选图稿`
- `B05_2句结果说明.docx` 或 `.txt`

结果说明建议包括：

- 三组总体组成的直观趋势
- 是否存在几个在 IM_LGIN 中升高的候选属

## 7. 验收标准

1. `Figure 2A` 必须来自 `6_Genus_abund_Group_COND1.txt`，不能直接截图供应商图。
2. 横轴顺序必须统一为 `NAG -> AG -> IM_LGIN`。
3. `Others` 合并规则要清楚写在取数表里。
4. 主要高丰度属不能遗漏 `Helicobacter`。
5. 测序深度摘要与 ASV 概况摘要必须可以单独被引用到文章中。

## 8. 注意事项

1. 不能因为某个属丰度太高而直接删掉。
2. 不能把 phylum 图拿来替代主图。
3. 不能直接使用原始文件中的列顺序，必须统一为文章顺序。
4. 图稿和取数表必须能对应得上，不能图是一版、表是另一版。

## 9. 一句话提醒

你的任务是把“这三组样本整体长什么样”讲清楚，让读者第一眼就建立总体组成随病变进展而变化的印象。
