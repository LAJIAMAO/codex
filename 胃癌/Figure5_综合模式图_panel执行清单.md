# Figure 5：综合模式图 panel 执行清单

## 0 这张图的核心任务

`Figure 5` 不是新的原始结果图，而是整篇文章的“总收束图”。

这张图最重要的作用是把前 4 张图的关键信息压缩成一套统一的生物学叙事：

1. `HP阳性细菌群`：随病变进展出现更明确的渐进性重排。
2. `HP阴性细菌群`：也有变化，但整体失调强度明显较弱。
3. `真菌群`：AG 阶段先出现 richness 下降，IM/LGIN 阶段再出现更明显的结构重塑。
4. `支持性结果`：真菌二分类随机森林和生态注释提供补充支持，但不改变主线。

所以，`Figure 5` 的本质是：

`把“HP状态影响细菌群失调强度”与“真菌群存在阶段性变化”整合成一张可直接支撑 Discussion 和 Conclusion 的总结图。`

---

## 1 Figure 5 最推荐的最终构成

最推荐版本：

- 做成 `4-panel` 的综合模式图

建议结构：

- `Figure 5A`：HP阳性细菌群进展模式
- `Figure 5B`：HP阴性细菌群对照模式
- `Figure 5C`：真菌群阶段性变化模式
- `Figure 5D`：整合结论与支持性证据框

推荐拼版：

- 上排：`5A + 5B + 5C`
- 下排：`5D` 横跨整排

如果你更偏好一张大图，也可以把这 4 个 panel 画在同一个大框架里，但逻辑上仍然建议保留这 4 个模块。

---

## 2 Figure 5 的总原则

### 2.1 这张图必须自己绘制

`必须全部自己绘制`

原因：

- 这是概念整合图，不存在可以直接复用的供应商原始图；
- 需要统一颜色、箭头语义、病理阶段表达方式；
- 这张图要服务于全文收束，而不是重复展示统计细节。

### 2.2 这张图不要做成什么样

- 不要做成新的统计柱状图合集。
- 不要把 `FungalTraits + FUNGuild + Random forest + 功能预测` 全堆在一页。
- 不要把它画成“机制模型图”，因为当前数据是相关性证据，不支持机制推断。
- 不要在图里暗示“细菌和真菌为全样本严格配对”。

### 2.3 这张图应该画成什么样

建议画成：

- `stage-wise conceptual summary figure`

也就是：

- 每条主线都以 `NAG -> AG -> IM/LGIN` 或 `NAG -> GPC/GPL` 为主轴；
- 用箭头、颜色深浅、关键词标签表达“变化方向”和“强弱差异”；
- 用少量关键统计结果作为证据注脚，而不是铺满 P 值。

---

## 3 Figure 5 的证据映射总表

这张图虽然是概念图，但每个箭头和标签都必须能回到真实结果。

### 3.1 HP阳性细菌群主线

可用于支撑 `5A` 的证据：

- `AG vs NAG`
  - `Bray-Curtis: R2=0.0346, P=0.163`
  - `Jaccard: R2=0.0268, P=0.242`
- `IM/LGIN vs AG`
  - `Bray-Curtis: R2=0.0520, P=0.076`
  - `Jaccard: R2=0.0407, P=0.039`
- `IM/LGIN vs NAG`
  - `Bray-Curtis: R2=0.0270, P=0.065`
  - `Jaccard: R2=0.0229, P=0.037`
- 差异菌群代表：
  - `IM/LGIN` 方向：`Bacteroidales`、`Burkholderiaceae`、`Ralstonia`
  - `NAG` 方向：`Acinetobacter`

最适合转换成图中的一句话：

`HP-positive bacteriome shows progressive compositional remodeling, with stronger separation toward IM/LGIN.`

### 3.2 HP阴性细菌群对照主线

可用于支撑 `5B` 的证据：

- `AG vs NAG`
  - `Bray-Curtis: R2=0.0525, P=0.712`
- `IM/LGIN vs AG`
  - `Bray-Curtis: R2=0.0673, P=0.925`
- `IM/LGIN vs NAG`
  - `Bray-Curtis: R2=0.0373, P=0.843`
- `GPC/GPL vs NAG`
  - `Bray-Curtis: R2=0.0365, P=0.723`
  - `Jaccard: R2=0.0558, P=0.244`

最适合转换成图中的一句话：

`HP-negative bacteriome exhibits comparatively limited remodeling across lesion progression.`

### 3.3 真菌群阶段性主线

可用于支撑 `5C` 的证据：

- `AG vs NAG`
  - `observed_features: p.adj=0.00459`
  - `chao1: p.adj=0.00459`
  - `faith_pd: p.adj=0.00459`
  - `Jaccard: R2=0.0244, P=0.001`
- `IM/LGIN vs AG`
  - `Bray-Curtis: R2=0.0523, P=0.094`
  - `Jaccard: R2=0.0474, P=0.077`
- `IM/LGIN vs NAG`
  - `Bray-Curtis: R2=0.0232, P=0.028`
  - `Jaccard: R2=0.0199, P=0.049`
- 差异真菌代表：
  - `IM/LGIN` 方向：`Dictyosporiaceae`、`Verrucoccum`、`Aspergillus`
  - `NAG` 方向：`Malassezia_restricta`、`Coprinellus`

最适合转换成图中的一句话：

`The mycobiome undergoes stage-dependent remodeling, beginning with richness loss in AG and becoming structurally stronger toward IM/LGIN.`

### 3.4 支持性验证与生态信息

可用于支撑 `5D` 的证据：

- 真菌二分类：
  - `GPC/GPL vs NAG`
  - `Bray-Curtis: R2=0.0154, P=0.147`
  - `Jaccard: R2=0.0198, P=0.003`
- 随机森林：
  - `6_Genus_Random_Forests_MeanDecreaseAccuracy.png`
  - `6_Genus_ROC_MeanDecreaseAccuracy.png`
- FungalTraits 方向性差异：
  - `GPC/GPL` 较高：`litter_saprotroph`、`animal_parasite`
  - `NAG` 较高：`soil_saprotroph`、`plant_pathogen`

图中最适合的表达方式：

- `Supportive evidence only`
- `candidate fungal markers`
- `ecological shifts in the binary fungal cohort`

---

## 4 Figure 5A：HP阳性细菌群进展模式

## 4.1 这张 panel 想讲什么

这一 panel 要用最简洁的方式表达：

- 在 HP 阳性背景下，细菌群随病变进展逐渐偏离；
- 其中 `IM/LGIN` 阶段信号更强；
- 这条线是整篇文章的主发现主轴。

### 4.2 推荐画法

用一条横向病理进展轴：

- `NAG -> AG -> IM/LGIN`

每个阶段上方放一个小菌群图标或抽象圆团，表示群落状态。

变化表达建议：

- `NAG`：轮廓规则、颜色浅
- `AG`：轻度重排
- `IM/LGIN`：重排更明显、颜色更深

### 4.3 可以直接放进图里的标签

主标题：

- `HP-positive bacteriome`

阶段标签：

- `NAG`
- `AG`
- `IM/LGIN`

阶段说明：

- `early shift`
- `progressive remodeling`
- `stronger separation at advanced precancerous stage`

差异菌 callout：

- `Ralstonia / Burkholderiaceae / Bacteroidales`

### 4.4 推荐附在 panel 角落的小证据

- `IM/LGIN vs AG: Jaccard P=0.039`
- `IM/LGIN vs NAG: Jaccard P=0.037`

### 4.5 这一 panel 是“直接拿”还是“重绘”

`必须自己绘制`

---

## 5 Figure 5B：HP阴性细菌群对照模式

## 5.1 这张 panel 想讲什么

不是说 HP 阴性完全没有变化，而是要表达：

- 同样的病理进展路径下；
- HP 阴性队列的结构重排强度明显弱于 HP 阳性。

### 5.2 推荐画法

同样使用：

- `NAG -> AG -> IM/LGIN`

但变化程度要明显画得更轻：

- 可以用更短的箭头
- 更浅的颜色梯度
- 更少的“扰动”图形

### 5.3 可以直接放进图里的标签

主标题：

- `HP-negative bacteriome`

阶段说明：

- `limited shift`
- `weak stage-wise remodeling`

### 5.4 推荐附在 panel 角落的小证据

- `all Bray-Curtis P > 0.7`

如果想更完整：

- `AG vs NAG: P=0.712`
- `IM/LGIN vs AG: P=0.925`
- `IM/LGIN vs NAG: P=0.843`

### 5.5 这一 panel 最重要的设计提醒

- 不能把这条线画成“完全平直无变化”。
- 也不能画得和 `5A` 一样强。
- 最好用视觉强弱对比，而不是绝对有/无对比。

### 5.6 这一 panel 是“直接拿”还是“重绘”

`必须自己绘制`

---

## 6 Figure 5C：真菌群阶段性变化模式

## 6.1 这张 panel 想讲什么

这一 panel 负责总结真菌群和细菌群不同的节律：

- `AG` 阶段先出现 richness 下降；
- `IM/LGIN` 阶段再出现更明显的结构重塑；
- 真菌主线不是 HP 分层，而是 `stage-dependent remodeling`。

### 6.2 最推荐画法

仍然用一条横向轴：

- `NAG -> AG -> IM/LGIN`

但变化表达与细菌不同：

- 在 `NAG -> AG` 之间重点标 `richness loss`
- 在 `AG -> IM/LGIN` 之间重点标 `structural remodeling`

可视化建议：

- `NAG`：群落云团较丰满
- `AG`：群落云团缩小，表示 richness 降低
- `IM/LGIN`：群落形态改变更明显，表示结构重塑增强

### 6.3 可以直接放进图里的标签

主标题：

- `Mycobiome`

阶段说明：

- `richness loss in AG`
- `stronger compositional shift toward IM/LGIN`
- `stage-dependent remodeling`

代表性差异真菌 callout：

- `Verrucoccum / Dictyosporiaceae / Aspergillus`
- `Malassezia restricta`

### 6.4 推荐附在 panel 角落的小证据

- `AG vs NAG: observed_features P.adj=0.00459`
- `IM/LGIN vs NAG: Bray-Curtis P=0.028`
- `IM/LGIN vs NAG: Jaccard P=0.049`

### 6.5 这一 panel 是“直接拿”还是“重绘”

`必须自己绘制`

---

## 7 Figure 5D：整合结论与支持性证据框

## 7.1 这张 panel 想讲什么

这一 panel 不是重复前三条线，而是做最后的总收束：

- HP 状态主要调节细菌群失调强度；
- 真菌群提供独立于 HP 分层细菌结果之外的阶段性生态信息；
- 二分类随机森林和生态注释提供支持性补充。

### 7.2 推荐画法

做成一个大号结论框，内部可分成左右两部分。

左侧放 2 条总结句：

- `HP status stratifies bacteriome remodeling strength.`
- `Mycobiome alterations follow a stage-dependent pattern during precancerous progression.`

右侧放支持性信息小标签：

- `Binary fungal cohort: candidate markers by random forest`
- `Supportive ecological shifts by FungalTraits`

### 7.3 如果你想加一个小 inset

推荐最多加一个小 inset，不要超过一个。

首选 inset：

- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/03_Random_Forests/6_Genus_ROC_MeanDecreaseAccuracy.png`

原因：

- 这张图最容易作为“支持性判别能力”展示；
- 比 FUNGuild 图更容易被读者快速理解。

### 7.4 如果不用 inset，图里可直接写的支持性文字

- `Binary fungal comparison showed significant Jaccard-based separation (P=0.003).`
- `Random forest identified candidate fungal markers in the GPC/GPL cohort.`
- `Ecological annotation suggested higher litter saprotroph and animal parasite signals in GPC/GPL.`

### 7.5 这一 panel 是“直接拿”还是“重绘”

主框：

- `必须自己绘制`

可选 inset：

- `可直接引用现成 ROC 图`

---

## 8 Figure 5 的推荐拼版方案

### 8.1 主文首选版本

- 上排：`5A`、`5B`、`5C`
- 下排：`5D`

这样做的优点：

- 三条主线并列，结构一眼清楚；
- 最下方统一收束，适合承接 Discussion；
- 与前 4 张图形成自然逻辑闭环。

### 8.2 版面宽度建议

- `5A`：中
- `5B`：中
- `5C`：中
- `5D`：宽

### 8.3 如果你想做成一张整合大图

可以画成三条横向轨道：

- 上轨：HP阳性细菌群
- 中轨：HP阴性细菌群
- 下轨：真菌群

底部再加一个结论条带。

这种版本更像 `graphical summary figure`，也很好用。

---

## 9 Figure 5 的一句话结果结构

后面写结果或讨论时，可以按下面这个逻辑：

1. HP 阳性背景下，细菌群在病变进展过程中呈现更明显的渐进性重排，并在 IM/LGIN 阶段形成更强的分离趋势。
2. 与之相比，HP 阴性背景下的细菌群变化整体较弱，提示 HP 状态可能影响细菌群失调强度。
3. 真菌群则表现出不同于细菌群的阶段性节律，即 AG 阶段先出现丰富度下降，而 IM/LGIN 阶段再出现更明确的结构重塑。
4. 二分类真菌随机森林和生态注释结果为上述趋势提供了支持性补充。

---

## 10 Figure 5 图内建议文字

如果你后面想直接交给作图人员，这里有一版可以照抄的英文标签：

### 10.1 Figure 5A

- `HP-positive bacteriome`
- `Progressive remodeling`
- `Stronger separation toward IM/LGIN`

### 10.2 Figure 5B

- `HP-negative bacteriome`
- `Limited remodeling`
- `Weaker compositional divergence`

### 10.3 Figure 5C

- `Mycobiome`
- `Richness loss in AG`
- `Enhanced structural shift in IM/LGIN`

### 10.4 Figure 5D

- `Integrated interpretation`
- `HP status stratifies bacteriome remodeling`
- `Mycobiome shows stage-dependent ecological alteration`
- `Supportive fungal markers and ecological trends`

---

## 11 Figure 5 图注草稿

`Figure 5. Integrated model summarizing microbial remodeling across gastric precancerous progression. (A) Conceptual summary of progressive bacteriome remodeling in the HP-positive cohort, with stronger compositional separation toward IM/LGIN. (B) Comparative summary of the HP-negative bacteriome, showing relatively limited stage-wise remodeling. (C) Conceptual model of mycobiome alterations, characterized by early richness loss in AG and enhanced structural remodeling toward IM/LGIN. (D) Integrated interpretation showing that HP status stratifies bacteriome dysbiosis strength, whereas the mycobiome provides a parallel stage-dependent ecological signal with supportive candidate fungal markers and ecological trends in the binary cohort.`

---

## 12 Figure 5 出图前核对清单

1. 是否明确把这张图定位为“概念总结图”，而不是“新统计结果图”。
2. 是否把 `HP阳性细菌群 / HP阴性细菌群 / 真菌群` 三条主线分开表达。
3. 是否突出“HP影响细菌群失调强度”而不是“HP决定全部微生态变化”。
4. 是否突出“AG richness loss -> IM/LGIN structural remodeling”这一真菌主线。
5. 是否把随机森林和生态注释控制在支持性层级。
6. 是否避免暗示细菌和真菌为全样本严格配对设计。

如果以上 6 项都满足，`Figure 5` 就可以作为全文合格的综合收束图。

---

## 13 如果编辑更偏好“数据型 Figure 5”

虽然主文最推荐做综合模式图，但如果你后续遇到偏爱“结果图胜过概念图”的期刊或导师，也可以采用备选版本：

- `Figure 5A`：`FungalTraits_primaryMode_Group_stackedbar` 重绘版
- `Figure 5B`：`guild_stamp.png` 精简版或重绘版
- `Figure 5C`：真菌二分类 `ROC` 小模块

但从现在这篇文章的整体叙事成熟度来看，仍然更推荐：

`Figure 5 做综合模式图，功能/生态结果转补充材料。`
