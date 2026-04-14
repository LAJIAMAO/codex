# Manuscript Evidence Map

This file maps the current manuscript framework to the exact analysis outputs available in the workspace. It is intended to keep the written claims aligned with the existing result files.

## 1. Cohort Definitions

| Cohort | Source file(s) | Definition |
| --- | --- | --- |
| HP-positive 16S progression | `HP阳性第一套方案/summary/01_Sample_info/sample_info.txt` | NAG 34, AG 7, IM_LGIN 27 |
| HP-positive 16S binary | `20260108-16S重分析.xls` sheet `HP+` | NAG 34, GPC_GPL 34 |
| HP-negative 16S progression | `HP阴性第一套方案/Summary/summary/01_Sample_info/sample_info.txt` | NAG 10, AG 3, IM_LGIN 7 |
| HP-negative 16S binary | `HP阴性第二套方案/Summary/summary/01_Sample_info/sample_info.txt` | NAG 10, GPC_GPL 10 |
| HP-positive fungi progression | `真菌第一套方案/summary/01_Sample_info/sample_info.txt` | NAG 67, AG 19, IM_LGIN 19 |
| HP-positive fungi binary | `真菌第二套方案/Summary/summary/01_Sample_info/sample_map.txt` | NAG 54, GPC_GPL 26 |
| HP-negative fungi exploratory arm | `20260108-真菌重分析.xls` sheet `HP-` | total n = 6 |
| Partial cross-kingdom overlap | name comparison between HP-positive 16S and fungal sample sheets | 34 shared identifiers |

## 2. Results-to-File Mapping

| Manuscript subsection | Key statement | Primary file(s) | Evidence pulled into draft |
| --- | --- | --- | --- |
| 3.2 HP-positive bacteriome binary | No corrected alpha-diversity difference in GPC/GPL vs NAG | `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/02_Alpha_Diversity/03_Alpha_Diff/alpha_diversity_pval.txt` | all alpha metrics `ns` after adjustment |
| 3.2 HP-positive bacteriome binary | Bray-Curtis separation is modest | `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt` | R2 = 0.0221, F = 1.4948, P = 0.109 |
| 3.2 HP-positive bacteriome binary | Representative LEfSe taxa differ between NAG and GPC/GPL | `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe.txt` | NAG: Chitinophagales, Holdemanella; GPC/GPL: Phyllobacterium |
| 3.2 HP-positive bacteriome progression | AG vs NAG retains AG-associated Lactobacillales/Enterobacter signatures | `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe.txt` | Lentilactobacillus, Leuconostoc, Enterobacter, Companilactobacillus |
| 3.2 HP-positive bacteriome progression | IM/LGIN vs AG shows directional beta-diversity shift | `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_AG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt` | R2 = 0.0520, P = 0.076 |
| 3.2 HP-positive bacteriome progression | IM/LGIN vs AG taxa shift toward Bacteroidales/Prevotellaceae/Veillonellaceae | `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_AG/05_Diff_Taxa/01_LEfSe/LEfSe.txt` | Bacteroidales, Prevotellaceae, Veillonellaceae, Burkholderiaceae |
| 3.2 HP-positive bacteriome progression | IM/LGIN vs NAG is near-threshold in Bray-Curtis | `HP阳性第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt` | R2 = 0.0270, P = 0.065 |
| 3.3 HP-negative bacteriome binary | HP-negative binary comparison is weak | `HP阴性第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt` | R2 = 0.0365, F = 0.6815, P = 0.723 |
| 3.3 HP-negative bacteriome progression | HP-negative stage-resolved comparisons are non-robust | `HP阴性第一套方案/Summary/summary/06_Comparative_analysis/COND1/*/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt` | AG vs NAG P = 0.712; IM_LGIN vs AG P = 0.925; IM_LGIN vs NAG P = 0.843 |
| 3.4 HP-positive mycobiome binary | HP-positive fungal binary beta-diversity is modest | `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt` | R2 = 0.0154, F = 1.2174, P = 0.147 |
| 3.4 HP-positive mycobiome binary | Binary fungal LEfSe nominates Malassezia restricta and Venturiales-related changes | `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe.txt` | NAG: Malassezia restricta, Microbotryomycetes; GPC/GPL: Venturiales |
| 3.4 HP-positive mycobiome binary | FUNGuild nominal differences are present but not robust after multiple testing | `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/FUNGuild/02_STAMP/guild_stamp.txt` | Plant Pathogen estimate = -0.0457, P = 0.0031, q = 0.1297 |
| 3.4 HP-positive mycobiome binary | FungalTraits suggests ecological redistribution between GPC/GPL and NAG | `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/FungalTraits/00_Abund/FungalTraits_primaryMode_Group.txt` | GPC/GPL higher litter_saprotroph and animal_parasite; NAG higher soil_saprotroph and plant_pathogen |
| 3.4 HP-positive mycobiome progression | AG vs NAG shows reduced fungal richness in AG | `真菌第一套方案/summary/06_Comparative_analysis/COND1/AG_vs_NAG/02_Alpha_Diversity/03_Alpha_Diff/alpha_diversity_pval.txt` and `alpha_diversity_statistics.txt` | ace, chao1, faith_pd, observed_features, simpson_e adjusted P < 0.01; means lower in AG |
| 3.4 HP-positive mycobiome progression | IM/LGIN vs AG shows directional shift | `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_AG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt` and `05_Diff_Taxa/01_LEfSe/LEfSe.txt` | R2 = 0.0523, P = 0.094; IM/LGIN enriched for Dothideomycetes and Cladosporium |
| 3.4 HP-positive mycobiome progression | IM/LGIN vs NAG is the strongest fungal beta-diversity signal | `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/03_Beta_Diversity/08_Adonis/bray_curtis_adonis.txt` | R2 = 0.0232, F = 1.4946, P = 0.028 |
| 3.4 HP-positive mycobiome progression | IM/LGIN vs NAG differential fungi | `真菌第一套方案/summary/06_Comparative_analysis/COND1/IM_LGIN_vs_NAG/05_Diff_Taxa/01_LEfSe/LEfSe.txt` | IM/LGIN: Dictyosporiaceae/Verrucoccum; NAG: Malassezia restricta, Sordariomycetes |
| 3.4 HP-positive mycobiome binary | Random-forest fungal candidate markers are available | `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/05_Diff_Taxa/03_Random_Forests/6_Genus_Random_Forests_MeanDecreaseAccuracy.txt` and ROC plots in same folder | candidate genera shown in output matrix: Sporobolomyces, Cryptococcus, Acaulium, Candida, Efibula |
| 3.5 HP-negative fungi | Exploratory only because of sample size | `20260108-真菌重分析.xls` sheet `HP-` | CHS = 4, MXYZ = 1, WY = 1; total n = 6 |

## 3. Function-Oriented Outputs Worth Reusing Later

### Bacteriome

- `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/BugBase/03_Diff`
- `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/FAPROTAX/02_STAMP`
- `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/PICRUSt2`
- `HP阳性第二套方案/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/Tax4Fun2`

### Mycobiome

- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/FUNGuild/02_STAMP`
- `真菌第二套方案/Summary/summary/06_Comparative_analysis/COND1/GPC_GPL_vs_NAG/06_Function_Prediciton/FungalTraits/00_Abund`

## 4. Local Reference Library To Normalize Later

The manuscript currently uses these local titles as citation placeholders. They should be converted to standard journal citations in the next drafting round.

1. `Linking dysbiosis to precancerous stomach through inflammation_ Deeper than and beyond imaging.pdf`
2. `※※2025SCI慢性萎缩性与非萎缩性胃炎的胃微生物群落失调和功能变化：一项幽门螺杆菌阴性观察性研究.pdf`
3. `※2022SCI胃癌中真菌微生物群失调和生态改变.pdf`
4. `早期胃肿瘤性病变及非肿瘤性病变背后的黏膜菌群微环境_李福冬.pdf`
5. `胃癌前状态的癌变风险及其发病机制的研究进展_王宇新.pdf`
6. `Identification of Malassezia globosa as a Gastric Fungus Associated with PD-L1 Expression and Overall Survival of Patients with Gastric Cancer.pdf`
7. `Gastrointestinal microbiota in treatment of gastric precancerous lesions and gastric cancer by Western and traditional Chinese medicine.pdf`
8. `Efficacy and safety of Saccharomyces boulardii as an adjuvant therapy for the eradication of Helicobacter pylori_ a meta-analysis.pdf`
9. `31 Comparisons Between Bacterial.pdf`
10. `35 十二指肠溃疡中幽门螺杆菌定植与菌群结构的关系.pdf`
