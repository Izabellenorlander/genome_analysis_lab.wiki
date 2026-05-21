# Genome Analysis Project: *Niphotrichum japonicum* chromosome 3

This wiki documents my Genome Analysis project based on Paper II, Zhou et al. (2023).

## Project overview

This project is based on the genome analysis study by Zhou et al. (2023), where the authors generated and analysed a chromosome-level genome assembly of the desiccation- and heat-tolerant moss *Niphotrichum japonicum*. The original study investigated genome structure, gene annotation, comparative genomics and gene expression responses to heat stress.

In this project, selected parts of the original workflow were reproduced and extended using the provided course data. The analysis focused on chromosome 3 rather than the full genome. A de novo assembly was generated from long-read data, evaluated with multiple quality metrics, structurally and functionally annotated, and used for exploratory RNA-seq analysis comparing control and heat-treated samples.

Because only chromosome 3 was analysed, the results are not directly comparable to the chromosome-level whole-genome assembly in the original study. However, the workflow still allowed evaluation of assembly quality, annotation and heat stress-related expression patterns within the chromosome 3 dataset.

---

## Aim

The main aim was to assemble and analyse chromosome 3 of *Niphotrichum japonicum* and investigate whether heat stress-related biological signals could be detected from the RNA-seq data.

More specifically, the project aimed to:

1. Assess the quality of the provided Illumina reads.
2. Assemble chromosome 3 using long-read sequencing data.
3. Evaluate the assembly using QUAST, BUSCO and Merqury.
4. Mask repetitive regions in the assembly.
5. Perform structural gene annotation using BRAKER.
6. Functionally annotate predicted proteins using EggNOG-mapper.
7. Map RNA-seq reads from control and heat-treated samples to the chromosome 3 assembly.
8. Count reads per predicted gene using featureCounts.
9. Perform exploratory differential expression analysis using DESeq2.
10. Perform GO enrichment analysis of differentially expressed genes.
11. Perform comparative analysis against a related moss genome using MUMmer.

---

## Biological background

*Niphotrichum japonicum* is a moss species of interest because of its stress tolerance, including tolerance to heat and desiccation. Understanding its genome and transcriptional response to heat stress can provide insight into how mosses respond to environmental stress.

In the original study, heat stress response was an important part of the biological interpretation. Genes related to heat stress, protein folding and heat shock proteins were identified as part of the response to elevated temperature. In this project, the RNA-seq analysis was used to investigate whether similar heat-related signals could be detected from the chromosome 3 subset.

---

## Data used in this project

The project used several types of sequencing data:

| Data type | Used for |
|---|---|
| Illumina short reads | Quality control, trimming and k-mer based assembly evaluation with Merqury |
| Nanopore long reads | De novo chromosome 3 assembly with Flye |
| RNA-seq reads from control sample | RNA mapping, gene annotation evidence, read counting and expression analysis |
| RNA-seq reads from heat-treated sample | RNA mapping, gene annotation evidence, read counting and expression analysis |
| *Ceratodon purpureus* reference genome | Comparative analysis with MUMmer |

The analysis focused on chromosome 3. This is important when interpreting results such as BUSCO completeness, RNA-seq mapping rate and total gene number, since these metrics are normally more meaningful for whole-genome analyses.

---


## Workflow summary

The full workflow was organised into numbered scripts and result folders.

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
RepeatMasker repeat masking
   ↓
HISAT2 RNA-seq mapping
   ↓
BRAKER structural annotation
   ↓
featureCounts read counting
   ↓
DESeq2 differential expression analysis
   ↓
EggNOG-mapper functional annotation
   ↓
GO enrichment analysis
   ↓
MUMmer comparative analysis
```


## Project structure

The project was organised into separate folders for scripts and results.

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
│   ├── 14_go_enrichment.R
│   ├── 15_merqury.sh
│   └── 16_mummer.sh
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
    ├── 14_go_enrichment/
    ├── 15_merqury/
    └── 16_mummer/
```
## Main results
The main results from the project are summarised below.



| Analysis step | Main result |
|---|---|
| FastQC | Illumina reads were generally high quality, with no major quality failures or adapter contamination |
| Trimmomatic | Most reads were retained; approximately 1.86% of single reads were discarded |
| Flye assembly | 16.9 Mb assembly, 48 contigs and N50 of 2.10 Mb |
| QUAST | Confirmed assembly length, contiguity and 0 Ns per 100 kbp |
| BUSCO | 9.9% complete BUSCOs, expected to be low because only chromosome 3 was analysed |
| RepeatMasker | 1.12% of the assembly was masked, mainly simple repeats |
| HISAT2 | RNA-seq mapping rates were 9.29% for control and 8.74% for heat-treated sample |
| BRAKER | 3,474 genes and 24,887 exons were predicted |
| featureCounts | Around 3 million reads per sample were assigned to predicted genes |
| DESeq2 | 611 differentially expressed genes were identified at adjusted p-value < 0.1 |
| EggNOG-mapper | 2,033 predicted proteins/transcripts received functional annotations |
| GO enrichment | `response to heat` was significantly enriched among differentially expressed genes |
| Merqury | Assembly QV was 20.591 and k-mer completeness was 72.0% |
| MUMmer | 2,545 local alignments were found against *Ceratodon purpureus*, with mean identity of 88.28% |



## Main biological interpretation
The most important biological result was that the expression analysis captured a heat stress-related signal. GO enrichment identified the term response to heat among differentially expressed genes, and one of the most significant upregulated genes was annotated as a small heat shock protein / HSP20 family protein.

This agrees with the biological interpretation of the original study, where heat stress-related genes and heat shock proteins were important components of the response to high temperature.

However, the expression analysis in this project should be interpreted cautiously because only one control sample and one heat-treated sample were used. Therefore, the DESeq2 analysis was exploratory rather than a fully replicated statistical analysis.


## Main limitations

The main limitations were that only chromosome 3 was analysed, no Hi-C scaffolding was performed, and the differential expression analysis was based on one control and one heat-treated sample. Therefore, whole-genome metrics and statistical significance in the RNA-seq analysis should be interpreted cautiously.


## Summary
In summary, this project successfully generated and evaluated a chromosome 3 assembly of Niphotrichum japonicum, annotated predicted genes, performed exploratory RNA-seq analysis and detected a heat stress-related expression signal. Although the analysis was limited by the chromosome-only scope and lack of RNA-seq replicates, the results were biologically meaningful and partly consistent with the original study, especially regarding heat stress response and heat shock proteins.

## AI use

AI was used for generating scripts, generating tables in the wiki page and structuring the wiki page. 

