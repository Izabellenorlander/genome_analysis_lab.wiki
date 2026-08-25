# Genome Analysis Project: *Niphotrichum japonicum* chromosome 3

This wiki documents my Genome Analysis project based on Paper II, Zhou et al. (2023).

## Project overview

This project is based on the genome analysis study by Zhou et al. (2023), where the authors generated and analysed a chromosome-level genome assembly of the desiccation- and heat-tolerant moss *Niphotrichum japonicum*. The original study investigated genome structure, gene annotation, comparative genomics and gene expression responses to heat stress.

In this project, selected parts of the original workflow were reproduced and extended using the provided course data. The analysis focused on chromosome 3 rather than the full genome. A de novo assembly was generated from long-read data, evaluated with multiple quality metrics, structurally and functionally annotated, and used for RNA-seq analysis comparing control and heat-treated samples.

The project wiki contains both the initial workflow and a corrected downstream RNA-seq analysis. The initial workflow was performed mainly using the original Flye assembly and included an exploratory DESeq2 analysis based on one control sample and one heat-treated sample. After feedback, the downstream RNA-seq analysis was repeated using the Pilon-polished assembly and all six available RNA-seq samples. This corrected analysis is presented on page 10 and should be used for the final biological interpretation.

GO enrichment and MUMmer comparative analysis were part of earlier project plans or exploratory work, but they are not included in the final corrected workflow presented in this wiki.

Because only chromosome 3 was analysed, the results are not directly comparable to the chromosome-level whole-genome assembly in the original study. However, the workflow still allowed evaluation of assembly quality, annotation and heat stress-related expression patterns within the chromosome 3 dataset.

---

## Aim

The main aim was to assemble and analyse chromosome 3 of *Niphotrichum japonicum* and investigate whether heat stress-related biological signals could be detected from the RNA-seq data.

More specifically, the project aimed to:

1. Assess the quality of the provided Illumina reads.
2. Assemble chromosome 3 using long-read sequencing data.
3. Evaluate the assembly using QUAST, BUSCO and Merqury.
4. Polish the assembly with Pilon and evaluate the effect of polishing.
5. Mask repetitive regions in the assembly.
6. Perform structural gene annotation using BRAKER.
7. Functionally annotate predicted proteins using EggNOG-mapper.
8. Map RNA-seq reads from control and heat-treated samples to the chromosome 3 assembly.
9. Count reads per predicted gene using featureCounts.
10. Perform differential expression analysis using DESeq2.

After feedback, the DESeq2-based downstream analysis was corrected by using all available biological replicates. The corrected replicated analysis is described on page 10.

---

## Biological background

*Niphotrichum japonicum* is a moss species of interest because of its stress tolerance, including tolerance to heat and desiccation. Understanding its genome and transcriptional response to heat stress can provide insight into how mosses respond to environmental stress.

In the original study, heat stress response was an important part of the biological interpretation. Genes related to heat stress, protein folding and heat shock proteins were identified as part of the response to elevated temperature. In this project, the RNA-seq analysis was used to investigate whether similar heat-related signals could be detected from the chromosome 3 subset.

---

## Data used in this project

The project used several types of sequencing data:

| Data type | Used for |
|---|---|
| Illumina short reads | Quality control, trimming, Pilon polishing and k-mer based assembly evaluation with Merqury |
| Nanopore long reads | De novo chromosome 3 assembly with Flye |
| RNA-seq reads from control samples | RNA mapping, gene annotation evidence, read counting and expression analysis |
| RNA-seq reads from heat-treated samples | RNA mapping, gene annotation evidence, read counting and expression analysis |

The analysis focused on chromosome 3. This is important when interpreting results such as BUSCO completeness, RNA-seq mapping rate and total gene number, since these metrics are normally more meaningful for whole-genome analyses.

---

## Workflow summary

The wiki is organised around an initial workflow and a corrected downstream RNA-seq workflow.

The initial workflow documented the first version of the analysis:

```text
Raw reads
   ↓
FastQC quality control
   ↓
Trimmomatic read preprocessing
   ↓
FastQC after trimming
   ↓
Flye genome assembly
   ↓
QUAST, BUSCO and Merqury assembly evaluation
   ↓
Pilon polishing and polished assembly evaluation
   ↓
RepeatMasker repeat masking of original Flye assembly
   ↓
HISAT2 RNA-seq mapping to original Flye assembly
   ↓
BRAKER structural annotation
   ↓
featureCounts read counting
   ↓
Initial exploratory DESeq2 analysis
   ↓
EggNOG-mapper functional annotation
```

The initial RNA-seq and DESeq2 analysis was based on one control sample and one heat-treated sample. Since DESeq2 requires biological replicates to estimate biological variation and dispersion, this initial analysis should only be treated as exploratory.

After feedback, the downstream RNA-seq analysis was corrected:

```text
Pilon-polished chromosome 3 assembly
   ↓
RepeatMasker repeat masking
   ↓
HISAT2 RNA-seq mapping of all six RNA-seq samples
   ↓
BRAKER structural annotation using all RNA-seq samples as evidence
   ↓
EggNOG-mapper functional annotation
   ↓
featureCounts read counting for all six samples
   ↓
DESeq2 differential expression analysis with biological replicates
```

The corrected downstream analysis is described in [10. Corrected downstream analysis using all RNA-seq replicates](https://github.com/Izabellenorlander/genome_analysis_lab/wiki/10.-Corrected-downstream-analysis-using-all-RNA%E2%80%90seq-replicates) and should be used for the final biological interpretation.

---

## Project structure

The project was organised into separate folders for scripts and results. The earlier scripts document the initial workflow and assembly-related analyses, while scripts 21–27 describe the corrected downstream RNA-seq analysis.

```text
genome_analysis_lab/
├── code/
│   ├── 01_fastqc.sh
│   ├── 02_trimmomatic.sh
│   ├── 03_fastqc_trimmed.sh
│   ├── 04_flye.sh
│   ├── 05_quast.sh
│   ├── 06_busco.sh
│   ├── 07_repeatmasker.sh
│   ├── 08_hisat2_index.sh
│   ├── 09_hisat2_mapping.sh
│   ├── 10_braker.sh
│   ├── 11_featurecounts.sh
│   ├── 12_deseq2_analysis.R
│   ├── 13_eggnog.sh
│   ├── 15_merqury.sh
│   ├── 17_pilon.sh
│   ├── 18_quast_pilon_comparison.sh
│   ├── 19_merqury_pilon.sh
│   ├── 20_rnaseq_coverage.sh
│   ├── 21_repeatmasker_pilon.sh
│   ├── 22_hisat2_index_pilon.sh
│   ├── 23_hisat2_mapping_all.sh
│   ├── 24_braker_pilon_allrna.sh
│   ├── 25_eggnog_pilon.sh
│   ├── 26_featurecounts_all.sh
│   ├── 27_deseq2_all_replicates.R
│   └── 27_run_deseq2_all_replicates.sh
│
└── results/
    ├── 01_fastqc_raw/
    ├── 02_trimmomatic/
    ├── 03_fastqc_trimmed/
    ├── 04_flye_run2/
    ├── 05_quast/
    ├── 06_busco/
    ├── 08_repeatmasker/
    ├── 09_hisat2_index/
    ├── 10_hisat2_mapping/
    ├── 11_braker/
    ├── 12_featurecounts/
    ├── 13_eggnog/
    ├── 14_deseq2/
    ├── 15_merqury/
    ├── 17_pilon/
    ├── 18_quast_pilon_comparison/
    ├── 19_merqury_pilon/
    ├── 21_repeatmasker_pilon/
    ├── 22_hisat2_index_pilon/
    ├── 23_hisat2_mapping_all/
    ├── 24_braker_pilon_allrna/
    ├── 25_eggnog_pilon/
    ├── 26_featurecounts_all/
    └── 27_deseq2_all_replicates/
```

The older RNA-seq result folders are kept as documentation of the initial workflow, while the corrected final RNA-seq interpretation is based on the results from folders 21–27.

---

## Main results

The main results from the project are summarised below.

| Analysis step | Main result |
|---|---|
| FastQC | Illumina reads were generally high quality, with no major quality failures or adapter contamination |
| Trimmomatic | Most reads were retained; approximately 1.86% of single reads were discarded |
| Flye assembly | 16.9 Mb assembly, 48 contigs and N50 of 2.10 Mb |
| QUAST | Confirmed assembly length, contiguity and 0 Ns per 100 kbp |
| BUSCO | 9.9% complete BUSCOs, expected to be low because only chromosome 3 was analysed |
| Merqury on Flye assembly | Assembly QV was 20.591 and k-mer completeness was 72.0% |
| Pilon polishing | Pilon made 156,658 changes and improved base-level assembly quality |
| Merqury on Pilon-polished assembly | Assembly QV increased to 26.437 and k-mer completeness increased to 81.9% |
| Corrected RepeatMasker analysis | 1.12% of the Pilon-polished assembly was masked |
| Corrected HISAT2 analysis | RNA-seq mapping rates across all six samples were 8.34–9.25% |
| Corrected BRAKER annotation | 3,453 genes and 4,089 proteins/transcripts were predicted |
| Corrected EggNOG-mapper annotation | 2,117 predicted proteins/transcripts received functional annotations |
| Corrected featureCounts analysis | 1.60–1.81 million fragments were assigned per RNA-seq sample |
| Corrected DESeq2 analysis | 741 significant differentially expressed genes were identified using three control and three heat-treated samples |
| Main candidate genes | HSP70 genes, especially g611 and g610, were strongly upregulated in heat-treated samples |

---

## Main biological interpretation

The most important biological result was that the corrected replicated RNA-seq analysis captured a heat stress-related expression signal. This was supported by clear separation between control and heat-treated samples in the PCA plot and by the identification of 741 significant differentially expressed genes.

The strongest gene-level evidence for a heat response came from HSP70-related genes. In particular, g611 and g610 were strongly upregulated in heat-treated samples and annotated as HSP70 family genes.

This agrees with the biological interpretation of the original study, where heat stress-related genes and heat shock proteins were important components of the response to high temperature.

The initial RNA-seq analysis with one control sample and one heat-treated sample is kept in the wiki as documentation of the original workflow, but it should not be used for the final biological interpretation. The final interpretation is based on the corrected replicated analysis on page 10.

---

## Main limitations

The main limitation was that only chromosome 3 was analysed. Therefore, whole-genome metrics such as BUSCO completeness, total gene number and RNA-seq mapping rate should be interpreted cautiously.

Another limitation is that the RNA-seq reads represent the whole transcriptome, while the reference used for the corrected analysis only contains chromosome 3. This explains the low RNA-seq mapping rates and means that the expression analysis only reflects genes represented in the chromosome 3 assembly.

The first RNA-seq analysis was also limited because it used only one control sample and one heat-treated sample. This was addressed in the corrected analysis, where all six available RNA-seq samples were used.

Finally, functional annotation was computationally predicted, so gene functions should be interpreted as putative rather than experimentally validated.

---

## Summary

In summary, this project generated and evaluated a chromosome 3 assembly of *Niphotrichum japonicum*, annotated predicted genes, performed RNA-seq analysis and detected a heat stress-related expression signal. Although the analysis was limited by the chromosome-only scope, the corrected replicated RNA-seq analysis provided stronger support for a heat response than the initial exploratory analysis.

Pilon polishing improved the assembly at the base level, increasing the Merqury QV from 20.591 to 26.437 and k-mer completeness from 72.0% to 81.9%. These Merqury analyses were part of the assembly evaluation, not part of the corrected RNA-seq workflow.

After feedback, the downstream RNA-seq workflow was repeated using the Pilon-polished assembly and all available RNA-seq replicates. The final biological interpretation is based on this corrected replicated analysis, which identified 741 significant differentially expressed genes and showed strong upregulation of HSP70 genes in heat-treated samples.

---

## AI use

AI was used as support for debugging, scripting and structuring the wiki pages.

