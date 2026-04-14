# Figure 1 素材表与结构图

## 0 这张图的定位

`Figure 1` 不是结果图，而是整篇文章的“读图说明书”。

这张图最重要的任务不是展示统计学差异，而是先把下面三件事说清楚：

1. 当前数据由 6 套分析方案组成，但本质上对应 3 条研究主线。
2. 细菌群结果是按 `HP阳性 / HP阴性` 分层设计的，而真菌群是独立主线。
3. 三组进展分析与二分类验证分析承担的是不同角色，且现有数据不支持把全文写成“全样本完全配对的细菌-真菌联合分析”。

如果 `Figure 1` 画得清楚，后面的 `Figure 2-4` 就会很顺。

---

## 1 Figure 1 的最终构成

建议做成横向三联图：

- `Figure 1A`：六套方案关系图
- `Figure 1B`：分析队列与样本量构成图
- `Figure 1C`：技术路线图

推荐版式：

- 左侧放 `1A`
- 中间放 `1B`
- 右侧放 `1C`

如果版面较窄，也可以改成：

- 上排：`1A + 1B`
- 下排：`1C`

但无论怎么拼，`1A` 和 `1B` 都应该在同一视觉区域内，因为这两部分共同承担“研究设计解释”功能。

---

## 2 Figure 1 锁定口径

### 2.1 六套方案与样本量

| 主线 | 文件夹 | 比较设计 | 分组 | 样本量 |
| --- | --- | --- | --- | --- |
| 16S细菌群 | `HP阳性第一套方案` | 三组进展分析 | `NAG / AG / IM_LGIN` | `34 / 7 / 27` |
| 16S细菌群 | `HP阳性第二套方案` | 二分类验证 | `NAG / GPC_GPL` | `34 / 34` |
| 16S细菌群 | `HP阴性第一套方案` | 三组进展分析 | `NAG / AG / IM_LGIN` | `10 / 3 / 7` |
| 16S细菌群 | `HP阴性第二套方案` | 二分类验证 | `NAG / GPC_GPL` | `10 / 10` |
| ITS真菌群 | `真菌第一套方案` | 三组进展分析 | `NAG / AG / IM_LGIN` | `67 / 19 / 19` |
| ITS真菌群 | `真菌第二套方案` | 二分类验证 | `NAG / GPC_GPL` | `54 / 26` |

### 2.2 细菌与真菌之间的“重叠”如何表述

当前只能稳妥地说：

- `HP阳性第一套方案` 与 `真菌第一套方案` 基于 `送样名称` 可识别出约 `34` 例共享样本来源；
- 其中细菌组别分布为：`NAG 22 / AG 4 / IM_LGIN 8`；
- 真菌组别分布为：`NAG 23 / AG 3 / IM_LGIN 8`；
- 交叉后可见 `AG/NAG` 存在 1 例不一致，因此不能把整篇文章写成“严格的一一配对双菌界分析”。

图中建议用一句小字标注：

`Bacterial and fungal cohorts were partially overlapping rather than fully paired across the whole study.`

中文作图备注可写为：

`细菌群与真菌群仅存在部分样本重叠，不构成全队列严格配对设计。`

### 2.3 Figure 1 不能出现的表达

- 不要写“纳入 xx 例患者后分为……”这类临床流程语句，因为当前没有完整的病例筛选流程数据。
- 不要画成 `16S + ITS` 从同一批样本同时分流、且完全一一对应的流程图。
- 不要在这张图里暗示“真菌也做了 HP 阳性 / HP 阴性全镜像分层”，因为现有六套方案不支持这一点。

---

## 3 数据来源与取数路径

### 3.1 Figure 1A / 1B 取数文件

| 用途 | 文件路径 |
| --- | --- |
| HP阳性三组样本信息 | `HP阳性第一套方案/summary/01_Sample_info/sample_info.txt` |
| HP阳性二分类样本信息 | `HP阳性第二套方案/summary/01_Sample_info/sample_map.txt` |
| HP阴性三组样本信息 | `HP阴性第一套方案/Summary/summary/01_Sample_info/sample_info.txt` |
| HP阴性二分类样本信息 | `HP阴性第二套方案/Summary/summary/01_Sample_info/sample_map.txt` |
| 真菌三组样本信息 | `真菌第一套方案/summary/01_Sample_info/sample_info.txt` |
| 真菌二分类样本信息 | `真菌第二套方案/Summary/summary/01_Sample_info/sample_map.txt` |

### 3.2 Figure 1C 方法来源

| 用途 | 文件路径 |
| --- | --- |
| 16S/ITS 分析报告方法描述 | `HP阳性第一套方案/Report/final_report/ACGT101_16SRNA_ITS_PCR_report.html` |
| 真菌方案分析报告方法描述 | `真菌第二套方案/Report/final_report/ACGT101_16SRNA_ITS_PCR_report.html` |

### 3.3 建议写进图里的方法关键词

- `16S rRNA / ITS amplicon sequencing`
- `ASV denoising by DADA2`
- `taxonomy annotation`
- `alpha diversity`
- `beta diversity`
- `PCoA / NMDS`
- `PERMANOVA / Adonis`
- `LEfSe / metagenomeSeq`
- `PICRUSt2 / FAPROTAX / BugBase / Tax4Fun2`
- `FUNGuild / FungalTraits`
- `Random forest`

---

## 4 Figure 1A：六套方案关系图

## 4.1 这一 panel 想表达什么

把“六个文件夹”翻译成读者能看懂的研究结构：

- 主线 1：HP阳性细菌群
- 主线 2：HP阴性细菌群
- 主线 3：真菌群

每条主线下面再分成：

- 三组进展分析
- 二分类验证分析

### 4.2 最推荐画法

用“三列分支框图”。

每一列代表一条主线，每列内部上下两个框：

- 上框：三组进展分析
- 下框：二分类验证

### 4.3 可以直接照着画的文字

左列：

- `HP-positive bacteriome`
- `Progression cohort: NAG (34), AG (7), IM/LGIN (27)`
- `Binary validation: NAG (34) vs GPC/GPL (34)`

中列：

- `HP-negative bacteriome`
- `Progression cohort: NAG (10), AG (3), IM/LGIN (7)`
- `Binary validation: NAG (10) vs GPC/GPL (10)`

右列：

- `Mycobiome`
- `Progression cohort: NAG (67), AG (19), IM/LGIN (19)`
- `Binary validation: NAG (54) vs GPC/GPL (26)`

### 4.4 画图细节

- 细菌群两列用同一色系不同深浅，例如蓝色系。
- 真菌列用另一色系，例如橙色系。
- 每列标题加上小字说明：
  - 细菌列：`16S`
  - 真菌列：`ITS`
- 两个细菌列之间可以用细虚线括起来，并在上方加小标题：`HP-stratified bacteriome analysis`
- 真菌列单独标注：`parallel mycobiome analysis`

---

## 5 Figure 1B：分析队列与样本量构成图

## 5.1 这一 panel 想表达什么

这部分不是临床病例筛选流程，而是“文章实际分析队列由哪些比较集合组成”。

所以建议画成：

- 样本构成图
- 或 analysis cohorts 图

不建议伪装成 CONSORT 流程图。

### 5.2 最推荐画法

推荐两种方案，优先选方案 A。

#### 方案 A：分析队列框图

顶部总标题：

`Analysis cohorts used for manuscript construction`

下方分成 3 个模块：

1. `HP-positive bacteriome`
2. `HP-negative bacteriome`
3. `Mycobiome`

每个模块内列出：

- progression cohort
- binary validation cohort

并在模块下方补一句该模块在文章中的角色：

- HP阳性细菌群：`primary discovery arm`
- HP阴性细菌群：`HP-stratified comparison arm`
- 真菌群：`parallel ecological support arm`

#### 方案 B：分组堆叠条形图

如果你更想视觉化，可以把 6 套方案画成 6 根横向堆叠条形图，条内按 NAG、AG、IM/LGIN、GPC/GPL 分色。

但从文章阅读效率上看，方案 A 更适合主文。

### 5.3 Figure 1B 必须出现的说明

建议在右下角或图注中加一句：

`The fungal dataset was analyzed as a parallel cohort and was not fully HP-stratified in the current study design.`

以及：

`Partial overlap was observed between the HP-positive bacteriome progression cohort and the fungal progression cohort.`

### 5.4 可直接照抄的框图内容

模块 1：

- `HP-positive bacteriome`
- `Primary discovery arm`
- `Progression cohort: NAG 34, AG 7, IM/LGIN 27`
- `Binary validation cohort: NAG 34, GPC/GPL 34`

模块 2：

- `HP-negative bacteriome`
- `Comparison arm`
- `Progression cohort: NAG 10, AG 3, IM/LGIN 7`
- `Binary validation cohort: NAG 10, GPC/GPL 10`

模块 3：

- `Mycobiome`
- `Parallel support arm`
- `Progression cohort: NAG 67, AG 19, IM/LGIN 19`
- `Binary validation cohort: NAG 54, GPC/GPL 26`

---

## 6 Figure 1C：技术路线图

## 6.1 这一 panel 想表达什么

把文章的分析过程压缩成一条简洁路线，让读者知道：

- 数据来自 16S 与 ITS 扩增子测序；
- 先做群落概貌，再做差异筛选，再做功能/生态支持；
- 真菌还有随机森林标志物探索。

### 6.2 最推荐画法

用一条纵向或横向流程图，尽量不要画太复杂的“软件流程树”。

推荐 7 个步骤：

1. `Gastric mucosal samples`
2. `16S / ITS amplicon sequencing`
3. `ASV denoising and taxonomic annotation`
4. `Community profiling`
5. `Differential taxonomic analysis`
6. `Functional / ecological annotation`
7. `Candidate marker exploration and integrated interpretation`

### 6.3 每一步下面可放的小字

#### Step 1

- `grouped by pathology and HP status`

#### Step 2

- `16S rRNA for bacteriome`
- `ITS for mycobiome`

#### Step 3

- `DADA2`
- `ASV construction`
- `taxonomy assignment`

#### Step 4

- `relative abundance`
- `alpha diversity`
- `beta diversity`
- `PCoA / NMDS`
- `PERMANOVA / Adonis`

#### Step 5

- `Wilcoxon / Kruskal-Wallis`
- `LEfSe`
- `metagenomeSeq`

#### Step 6

- `PICRUSt2`
- `FAPROTAX`
- `BugBase`
- `Tax4Fun2`
- `FUNGuild`
- `FungalTraits`

#### Step 7

- `Random forest`
- `ROC`
- `HP-stratified interpretation`
- `stage-specific ecological remodeling`

### 6.4 这部分的绘图提醒

- 细菌和真菌流程可以在 Step 2 用两条细线并列，不必从头到尾分成两套平行大流程。
- 真菌独有的 `Random forest / ROC` 可在最后一步用一个橙色小标签突出。
- 细菌功能模块较多，建议统一收在 `Functional annotation` 一个盒子里，不要把图画得过满。

---

## 7 可直接交给作图人员的结构草图

```mermaid
flowchart LR
    A["Figure 1A<br/>Study branches"] --> B["Figure 1B<br/>Analysis cohorts and sample sizes"]
    B --> C["Figure 1C<br/>Analytical workflow"]
```

### 7.1 Figure 1A 草图

```mermaid
flowchart LR
    A1["HP-positive bacteriome<br/>16S"] --> A2["Progression cohort<br/>NAG 34 / AG 7 / IM_LGIN 27"]
    A1 --> A3["Binary validation<br/>NAG 34 / GPC_GPL 34"]
    B1["HP-negative bacteriome<br/>16S"] --> B2["Progression cohort<br/>NAG 10 / AG 3 / IM_LGIN 7"]
    B1 --> B3["Binary validation<br/>NAG 10 / GPC_GPL 10"]
    C1["Mycobiome<br/>ITS"] --> C2["Progression cohort<br/>NAG 67 / AG 19 / IM_LGIN 19"]
    C1 --> C3["Binary validation<br/>NAG 54 / GPC_GPL 26"]
```

### 7.2 Figure 1C 草图

```mermaid
flowchart TD
    S1["Gastric mucosal samples"] --> S2["16S / ITS amplicon sequencing"]
    S2 --> S3["ASV denoising and taxonomy annotation<br/>DADA2"]
    S3 --> S4["Community profiling<br/>abundance, alpha, beta, PCoA / NMDS, Adonis"]
    S4 --> S5["Differential taxa analysis<br/>Wilcoxon, Kruskal-Wallis, LEfSe, metagenomeSeq"]
    S5 --> S6["Functional / ecological annotation<br/>PICRUSt2, FAPROTAX, BugBase, Tax4Fun2, FUNGuild, FungalTraits"]
    S6 --> S7["Marker exploration and interpretation<br/>Random forest, ROC, HP-stratified ecological remodeling"]
```

---

## 8 Figure 1 图注建议写法

可以先写成下面这个版本，后续再根据期刊风格压缩：

`Figure 1. Study design, analysis cohorts, and analytical workflow. (A) Six analysis schemes were organized into three major branches, including HP-positive bacteriome, HP-negative bacteriome, and mycobiome cohorts. Each branch contained a progression cohort and a binary validation cohort. (B) Cohort composition and sample sizes used for manuscript construction. The bacteriome analysis was stratified by HP status, whereas the fungal analysis was performed as a parallel cohort. (C) Overview of the analytical workflow, including ASV construction, taxonomic profiling, diversity analysis, differential taxon identification, functional or ecological annotation, and candidate marker exploration.`

---

## 9 Figure 1 绘制时的核对清单

在正式出图前，请逐项确认：

1. 是否明确区分了 `HP阳性细菌群 / HP阴性细菌群 / 真菌群` 三条主线。
2. 是否把 `三组进展分析` 与 `二分类验证分析` 分开表现。
3. 是否避免暗示“全部样本严格细菌-真菌配对”。
4. 是否在图中或图注里说明“真菌为并行队列，而非完整 HP 镜像设计”。
5. 是否没有伪造病例筛选或排除流程。
6. 是否把 `DADA2`、`Adonis`、`LEfSe`、`Random forest` 等关键分析方法放入技术路线图。

如果以上 6 项都满足，这张图就能作为全文的合格 `Figure 1`。
