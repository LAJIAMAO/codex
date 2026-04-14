# Helicobacter pylori Status-Stratified Bacterial and Fungal Dysbiosis Across Gastric Precancerous Progression

## Document Status

- Status: working manuscript framework
- Intended use: internal scientific alignment, supervisor review, and drafting basis for a future submission
- Current evidentiary basis: existing reanalysis outputs and vendor reports in the workspace
- Current limitation: not yet a journal-ready submission and not yet supported by a unified raw-data rerun

## Quick Positioning

- This study should be framed as an **HP-stratified parallel bacteriome-mycobiome analysis**, not a fully paired multi-omics cohort.
- The strongest signal in the current dataset comes from the **HP-positive arm**, especially the fungal IM/LGIN versus NAG comparison.
- HP-negative bacteriome findings are useful as a contrastive arm, whereas HP-negative fungal findings should remain exploratory.
- The safest global message is **microbial ecological remodeling accompanies gastric precancerous progression**, rather than a causal claim.

## Title Page

**Proposed title**

Helicobacter pylori status-stratified bacterial and fungal dysbiosis across gastric precancerous progression

**Running title**

HP-stratified bacteriome and mycobiome in gastric precancerous lesions

**Article type**

Original Article

**Keywords**

Gastric precancerous lesions; Helicobacter pylori; 16S rRNA; ITS; bacteriome; mycobiome; gastric dysbiosis

## Abstract

### Background

Gastric carcinogenesis evolves through a stepwise precancerous cascade that includes non-atrophic gastritis (NAG), atrophic gastritis (AG), and intestinal metaplasia/low-grade intraepithelial neoplasia (IM/LGIN). Although *Helicobacter pylori* (HP) is a major driver of this process, accumulating evidence suggests that broader bacterial and fungal dysbiosis may also participate in lesion progression. However, few datasets simultaneously allow HP-stratified inspection of both bacteriome and mycobiome changes across gastric precancerous stages.

### Methods

This draft framework integrates existing vendor-generated 16S rRNA and ITS amplicon sequencing outputs from gastric lesion cohorts. The bacteriome was analyzed in HP-positive and HP-negative arms, while the mycobiome was primarily supported in the HP-positive arm and treated as exploratory in the HP-negative arm because of the limited sample size. Amplicon sequence variants were generated using a DADA2-based workflow, and downstream analyses included alpha diversity, Bray-Curtis/Jaccard-based beta diversity, Adonis/PERMANOVA, LEfSe, nonparametric differential testing, metagenomeSeq, and function-oriented annotation modules. All claims in this manuscript framework are anchored to existing result files listed in the companion evidence map.

### Results

The available material supports an original-research manuscript rather than a project summary. In the HP-positive bacteriome cohort, binary GPC/GPL versus NAG comparisons showed no significant alpha diversity differences after correction, whereas beta diversity demonstrated a modest but directional Bray-Curtis separation (R2 = 0.022, P = 0.109). LEfSe suggested NAG-associated enrichment of Chitinophagales and Holdemanella, while GPC/GPL samples showed enrichment of Phyllobacterium-related signatures. In stage-resolved HP-positive bacteriome analyses, Bray-Curtis separation approached significance for IM/LGIN versus AG (R2 = 0.052, P = 0.076) and IM/LGIN versus NAG (R2 = 0.027, P = 0.065), with IM/LGIN enriched for Bacteroidales-, Prevotellaceae-, and Veillonellaceae-related taxa. By contrast, HP-negative bacteriome comparisons showed weaker and statistically non-robust structure (all Bray-Curtis P values >= 0.712).

In the HP-positive mycobiome, AG showed lower richness-related alpha diversity than NAG, including ace, chao1, faith_pd, observed_features, and simpson_e. The strongest stage-level fungal beta-diversity signal was observed for IM/LGIN versus NAG (Bray-Curtis R2 = 0.023, P = 0.028). LEfSe indicated IM/LGIN-associated enrichment of Verrucoccum- and Pleosporales-related taxa, whereas NAG retained Malassezia restricta-associated signals. Binary HP-positive fungal comparisons also suggested directional ecological shifts, including nominal FUNGuild differences and random-forest candidate marker genera such as Sporobolomyces, Cryptococcus, Acaulium, Candida, and Efibula. HP-negative fungal observations were limited to six samples and therefore are included only as exploratory context.

### Conclusions

The current dataset supports a manuscript centered on HP-stratified microbial dysbiosis across gastric precancerous progression. The most defensible narrative is that bacterial alterations are assessable in both HP-positive and HP-negative arms, but stronger lesion-associated restructuring is concentrated in the HP-positive arm, particularly when fungal features are considered. The mycobiome signal is strongest for HP-positive IM/LGIN versus NAG and should be framed as complementary rather than universally paired with the bacteriome.

## 1. Introduction

Gastric cancer develops through a multistage sequence of histologic changes, classically progressing from chronic gastritis to AG, intestinal metaplasia, dysplasia, and ultimately invasive malignancy. This precancerous cascade creates a long window during which mucosal ecological remodeling may accompany or reinforce tissue injury and transformation. In addition to histologic progression, HP infection status remains a major biological stratifier of gastric mucosal inflammation and carcinogenic risk. Local reference materials in this project also emphasize that gastric precancerous lesions are biologically heterogeneous rather than a single transitional state.

Although HP remains central to gastric carcinogenesis, recent work has expanded the field toward whole-community dysbiosis. Several studies in the local reference library address bacterial shifts in gastritis, gastric precancerous lesions, and gastric cancer, including analyses of mucosa-associated microbial environments and HP-negative gastric dysbiosis. These reports suggest that microbial changes may extend beyond the simple presence or absence of HP and may evolve with lesion severity.

The fungal component of gastric dysbiosis is much less defined. The reference set available in this folder includes prior work on fungal dysbiosis in gastric cancer, Malassezia-associated gastric outcomes, and mechanistic fungal dysbiosis studies from other gastrointestinal and inflammatory diseases. Together, these papers support a biologically plausible rationale for incorporating a mycobiome layer, while also underscoring that fungal findings should be interpreted more cautiously than bacteriome results when cohort size is limited.

Accordingly, the goal of this manuscript is to present an HP-stratified analysis of bacterial and fungal dysbiosis across gastric precancerous progression. The most rigorous framing for the present data is a parallel multi-kingdom study using partially overlapping, but not fully matched, cohorts. The primary hypothesis is that microbial restructuring differs across NAG, AG, and IM/LGIN, and that these patterns are modified by HP status, with the strongest fungal evidence residing in the HP-positive arm.

## 2. Materials and Methods

### 2.1 Study design and lesion definitions

This manuscript framework is based on existing reanalysis outputs stored in the current workspace. The lesion groups were defined as NAG, AG, and IM/LGIN, with gastric precancerous conditions/lesions (GPC/GPL) treated as a binary collapsed category combining AG and IM/LGIN when appropriate. The interpretation follows the local project note in `说明.doc`, which explicitly defines the comparison structure used for reanalysis.

### 2.2 Cohort structure

The bacteriome and mycobiome were analyzed as parallel cohorts.

- HP-positive 16S progression arm: NAG 34, AG 7, IM/LGIN 27
- HP-positive 16S binary arm: NAG 34, GPC/GPL 34
- HP-negative 16S progression arm: NAG 10, AG 3, IM/LGIN 7
- HP-negative 16S binary arm: NAG 10, GPC/GPL 10
- HP-positive fungal progression arm: NAG 67, AG 19, IM/LGIN 19
- HP-positive fungal binary arm: NAG 54, GPC/GPL 26
- HP-negative fungal arm: total n = 6, exploratory only

Patient overlap between the HP-positive bacteriome and mycobiome datasets was partial rather than complete. A shared identifier check indicated overlap for 34 patient names, which is sufficient to support biological comparison at the study level but not to justify whole-cohort paired cross-kingdom inference.

### 2.3 Sequencing and bioinformatics workflow

According to the vendor reports bundled in the analysis folders, this project used 16S rRNA and ITS amplicon sequencing workflows with ASV generation based on DADA2 denoising. Taxonomic abundance summaries, alpha diversity, beta diversity, distance-based ordination, and ecological annotation were generated through the vendor's standard reporting pipeline. The report materials specifically indicate the use of Bray-Curtis and Jaccard distance metrics and Adonis/PERMANOVA-based group testing.

### 2.4 Differential and functional analyses

Differential taxonomic analyses available for the present draft include nonparametric testing, LEfSe, and metagenomeSeq outputs. Bacterial function-oriented modules include PICRUSt2, FAPROTAX, BugBase, and Tax4Fun2. Fungal ecological annotation includes FUNGuild and FungalTraits. Random-forest outputs are available for the binary HP-positive fungal comparison and were used here only to nominate candidate discriminatory genera and species rather than to claim validated diagnostic performance.

### 2.5 Statistical interpretation strategy

Because this is a manuscript framework generated from existing analysis outputs rather than a full raw-data rerun, the emphasis is placed on reproducible statements directly supported by the current result files. Adjusted P values were prioritized where available. Marginal beta-diversity results were retained as directional evidence only and are described as such throughout the text. HP-negative fungal observations were not given equal evidentiary weight because the total sample size was six.

## 3. Results

### 3.1 Cohort layout supports an HP-stratified, parallel multi-kingdom analysis

The available project material supports a structured manuscript built around both bacteriome and mycobiome data, but the analytic unit is not a fully paired multi-kingdom cohort. Instead, the most defensible structure is an HP-stratified parallel analysis in which stage progression is evaluated within each kingdom, and cross-kingdom interpretation is limited to convergent ecological patterns. This framing is especially important because the HP-positive fungal cohort is much larger than the directly shared subset with the HP-positive 16S cohort, while the HP-negative fungal cohort is too small for robust inferential comparison.

### 3.2 HP-positive bacteriome changes were directional across progression but globally modest in binary comparisons

In the binary HP-positive bacteriome comparison, no alpha diversity index differed significantly after correction between GPC/GPL and NAG. Bray-Curtis beta diversity showed only modest group separation (R2 = 0.022, F = 1.495, P = 0.109), indicating that any lesion-associated restructuring in the collapsed HP-positive comparison was subtle at the community level. Nevertheless, taxon-level outputs suggested directional compositional shifts. LEfSe nominated Chitinophagales- and Holdemanella-related signatures as NAG-associated features, while Phyllobacterium-related signals were relatively enriched in GPC/GPL.

When the HP-positive bacteriome was analyzed in a stage-resolved manner, the biological pattern became more coherent. AG versus NAG yielded an AG-associated LEfSe profile characterized by Lactobacillales/Lactobacillaceae-related genera such as Lentilactobacillus, Leuconostoc, Companilactobacillus, and Enterobacter. IM/LGIN versus AG showed a directional Bray-Curtis shift (R2 = 0.052, P = 0.076) together with IM/LGIN enrichment of Bacteroidales, Prevotellaceae, Veillonellaceae, and Burkholderiaceae-related taxa. IM/LGIN versus NAG also showed near-threshold Bray-Curtis separation (R2 = 0.027, P = 0.065), with IM/LGIN linked to Bacteroidales-related signals, whereas NAG retained Caulobacteraceae- and Acinetobacter-associated features.

Taken together, the HP-positive bacteriome results suggest that stage progression is better captured by taxon-level remodeling than by strong binary community-level separation. The ecological picture is therefore one of progressive compositional drift rather than an abrupt global transition.

### 3.3 HP-negative bacteriome signals were weaker and statistically non-robust

In the HP-negative arm, neither alpha diversity nor Bray-Curtis beta diversity supported strong lesion-associated bacterial restructuring. For the binary GPC/GPL versus NAG comparison, all alpha diversity indices were non-significant, and the Bray-Curtis Adonis result was weak (R2 = 0.036, F = 0.682, P = 0.723). LEfSe identified only a limited NAG-associated signal, including Ligilactobacillus- and Carnobacteriaceae-related taxa.

The stage-resolved HP-negative analyses showed similarly weak structure. AG versus NAG, IM/LGIN versus AG, and IM/LGIN versus NAG all remained non-robust by Bray-Curtis testing (P = 0.712, 0.925, and 0.843, respectively). Sparse LEfSe signals were still present, such as Roseburia in AG versus IM/LGIN and Rothia in NAG versus IM/LGIN, but these findings should be interpreted as low-confidence observations in a small subgroup rather than stable stage-defining features.

Overall, the HP-negative bacteriome data can be retained in the main text because they are part of the planned stratified design, but their function is primarily comparative: they show that the stronger lesion-associated restructuring in this dataset is concentrated in the HP-positive arm.

### 3.4 HP-positive mycobiome showed the clearest lesion-stage signal, especially for IM/LGIN versus NAG

The HP-positive fungal cohort provided the strongest multi-stage ecological signal in the current project. In AG versus NAG, several richness-related alpha diversity metrics differed after adjustment, with AG showing lower ace, chao1, faith_pd, observed_features, and simpson_e values than NAG. By contrast, evenness-oriented indices such as Shannon and Simpson were not clearly different, suggesting that lesion progression at this stage was accompanied more by reduced richness than by broad uniformity changes.

Binary HP-positive fungal comparisons between GPC/GPL and NAG were directionally informative but less definitive at the global community level. Bray-Curtis Adonis showed only modest separation (R2 = 0.015, F = 1.217, P = 0.147). LEfSe suggested that NAG retained Malassezia restricta- and Microbotryomycetes-related signals, while GPC/GPL showed Venturiales-associated enrichment. FungalTraits group-level abundance summaries also suggested ecological redistribution, with higher litter saprotroph and animal parasite proportions in GPC/GPL, and higher soil saprotroph and plant pathogen proportions in NAG. FUNGuild STAMP output showed nominal, but not multiple-testing-robust, differences for several guild categories, including Plant Pathogen.

The strongest fungal beta-diversity signal emerged in IM/LGIN versus NAG, where Bray-Curtis Adonis supported a statistically significant group difference (R2 = 0.023, F = 1.495, P = 0.028). LEfSe associated IM/LGIN with Dictyosporiaceae/Verrucoccum-related signals, while NAG retained Malassezia restricta and Sordariomycetes-related features. IM/LGIN versus AG also showed a directional fungal shift (R2 = 0.052, P = 0.094), with IM/LGIN enriched for Dothideomycetes and Cladosporium-related taxa. In contrast, AG versus NAG did not yield a strong Bray-Curtis separation (P = 0.359), even though alpha diversity differed, implying that richness loss may precede a more obvious whole-community spatial displacement.

Random-forest outputs were available for the binary HP-positive fungal comparison and further supported the presence of lesion-associated fungal markers at the candidate level. The genus-level classifier output highlighted Sporobolomyces, Cryptococcus, Acaulium, Candida, and Efibula among the variables carried forward in the model, which is useful for hypothesis generation but should not yet be presented as clinically validated discrimination.

### 3.5 HP-negative fungal observations were exploratory only

The HP-negative fungal material included only six samples in total, with four classified as intestinal metaplasia/atypia-like lesions, one as chronic superficial inflammation, and one as atrophic gastritis. This dataset is too small to support robust stage-stratified or binary inferential analysis and should therefore be described only as exploratory context. The present manuscript will mention this arm in the study-design section and limitations, but it should not rely on these data for any headline conclusion.

### 3.6 Integrated interpretation of HP-stratified bacterial and fungal dysbiosis

Viewed together, the current outputs support a consistent hierarchy of evidence. First, lesion-associated microbial restructuring is more detectable in HP-positive than in HP-negative cohorts. Second, bacteriome changes are present across multiple comparisons but are captured more convincingly at the taxon level than at the global community level. Third, the strongest fungal signal in this dataset is the HP-positive IM/LGIN versus NAG contrast, which suggests that the mycobiome may become increasingly relevant near the later precancerous stage rather than uniformly across all lesion transitions.

This integrated pattern supports the manuscript's central claim that HP status stratifies microbial dysbiosis across gastric precancerous progression and that fungal evidence is most informative in the HP-positive arm. At the same time, the parallel-cohort design requires restraint: the data support convergent cross-kingdom interpretation, but not a fully paired systems-level analysis.

## 4. Discussion

This manuscript framework supports a study in which HP-stratified ecological remodeling accompanies gastric precancerous progression, with the clearest evidence arising in the HP-positive arm. The bacteriome analyses indicate that stage progression from NAG to AG and IM/LGIN is associated with directional compositional change, although the global community-level separation remains modest in several binary comparisons. This is compatible with prior gastric mucosal microbiome studies in the local reference set, which suggest that precancerous lesions are accompanied by community restructuring that may be diffuse, context-dependent, and partly masked when histologic categories are collapsed.

The HP-positive bacteriome results are noteworthy because they suggest a shift from AG-associated Lactobacillales- and Enterobacter-related features toward IM/LGIN-associated Bacteroidales-, Prevotellaceae-, and Veillonellaceae-related signatures. This pattern may reflect a reorganization of the mucosal ecological niche as the tissue environment becomes more metabolically and structurally permissive to different microbial guilds. The fact that global Bray-Curtis results remained borderline rather than decisive in several stage comparisons argues against a single abrupt transition and instead favors gradual ecological drift across the precancerous continuum.

The fungal findings add a second layer to this interpretation. Compared with the bacteriome, the mycobiome showed a more clearly differentiated late-stage signal, especially for HP-positive IM/LGIN versus NAG. The persistence of Malassezia restricta-related signals in NAG and the emergence of Verrucoccum-, Dictyosporiaceae-, and Cladosporium-related patterns in more advanced lesions are biologically intriguing, particularly in light of the local reference library containing prior gastric cancer mycobiome studies and reports linking gastric Malassezia to clinical outcomes. Even so, the present dataset does not justify a causal statement. The most defensible wording is that fungal ecological restructuring accompanies lesion progression and may become more apparent in later HP-positive precancerous disease.

The HP-negative analyses provide an important contrast. Once the cohort is restricted to HP-negative lesions, the bacteriome results become much weaker and the fungal arm becomes underpowered. This does not prove that HP-negative lesions lack microbial remodeling. Rather, it suggests that within the available sample size, the dominant stage-associated microbial signal in this project is concentrated in HP-positive disease. That observation itself is informative and should be discussed alongside the possibility that HP status reshapes the ecological baseline from which later lesion-associated changes emerge.

From a translational perspective, this study design supports future efforts to build stage-aware microbial marker panels, but it is not yet a biomarker-validation study. The random-forest fungal outputs are best interpreted as candidate-marker screens, and the functional prediction results should be described as hypothesis-generating annotations rather than direct measurements of microbial activity. Future work will need raw-data reanalysis, metadata harmonization, larger HP-negative fungal cohorts, and preferably fully paired bacterial-fungal samples from the same patients.

## 5. Limitations

- This draft is based on vendor-generated result outputs rather than a raw FASTQ-level reanalysis.
- The bacteriome and mycobiome datasets are only partially overlapping at the patient level.
- The HP-negative fungal cohort is too small for inferential conclusions.
- Several functional outputs are exploratory and should not be interpreted as direct mechanistic assays.
- Clinical covariates beyond pathology grouping were not available in the current workspace.
- Reference files are sufficient for a first draft, but formal journal-format citations still need metadata standardization.

## 6. Figure and Table Plan

### Figures

- **Figure 1.** Study design, cohort stratification, and analytic workflow
- **Figure 2.** HP-positive bacteriome: diversity metrics, ordination, and representative differential taxa
- **Figure 3.** HP-negative bacteriome: diversity metrics and the relative attenuation of lesion-associated signals
- **Figure 4.** HP-positive mycobiome: alpha diversity, beta diversity, LEfSe signals, and random-forest candidate markers
- **Figure 5.** Integrated model summarizing HP-stratified bacterial and fungal dysbiosis across NAG, AG, and IM/LGIN

### Tables

- **Table 1.** Cohort composition, lesion definitions, and comparison design
- **Table 2.** Representative differential taxa from LEfSe and nonparametric comparisons
- **Table 3.** Functional and ecological annotation highlights, including BugBase, FAPROTAX, FUNGuild, FungalTraits, and fungal random-forest candidates

## 7. Candidate Local References for the First Draft

The following references are present in the local project folder and are appropriate starting points for the Introduction and Discussion. Journal-style formatting should be completed later.

1. *Pathogenesis of precancerous lesions of gastric cancer and treatment mechanism of Weifuchun Capsules via NF-kB/NLRP3 inflammasome signaling pathway*
2. *2025 SCI: Dysbiosis and functional changes of the gastric microbiota in chronic atrophic versus non-atrophic gastritis: an HP-negative observational study*
3. *2022 SCI: Enteric fungal microbiota dysbiosis and ecological alterations in gastric cancer*
4. *Linking dysbiosis to precancerous stomach through inflammation: deeper than and beyond imaging*
5. *Early gastric neoplastic and non-neoplastic lesions and the mucosal microbial microenvironment*
6. *Gastric precancerous conditions, carcinogenic risk, and pathogenic mechanisms: a review*
7. *Identification of Malassezia globosa as a gastric fungus associated with PD-L1 expression and overall survival of patients with gastric cancer*
8. *Gastrointestinal microbiota in treatment of gastric precancerous lesions and gastric cancer by Western and traditional Chinese medicine*
9. *Efficacy and safety of Saccharomyces boulardii as an adjuvant therapy for the eradication of Helicobacter pylori: a meta-analysis*
10. *Comparisons Between Bacterial ...* (local PDF title to be standardized)
11. *Relationship between Helicobacter pylori colonization and microbial structure in duodenal ulcer*
12. Non-gastric fungal dysbiosis papers in colorectal cancer, inflammatory bowel disease, and tuberculosis for mechanistic support only

## 8. Drafting Notes

- Do not describe this study as a fully paired multi-omics design.
- Keep HP-positive fungal findings in the main mechanistic narrative.
- Keep HP-negative fungal material in a short exploratory subsection only.
- If this manuscript is expanded into a full journal draft, the next step should be to convert the candidate local references into standard citation format and then refine each Results paragraph against the corresponding figure panels.
