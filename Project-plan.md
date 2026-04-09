# Project Plan

## Introduction

This project is based on the study "Chromosome-level genome assembly of Niphotrichum japonicum provides insights into the evolution of bryophytes and heat stress response" (Zhou et al. 2023), which investigates genome structure and gene expression in response to heat stress in moss.

In the study, a high-quality genome assembly was generated using a combination of long-read and short-read sequencing data, followed by annotation and transcriptome analysis. The authors identified genes and pathways involved in heat stress response.

In this project, parts of these analyses will be reproduced using the available sequencing data, with a focus on chromosome 3 due to time constraints.


---

## Aim

The aim of this project is to reproduce key steps of genome assembly and RNA-seq analysis for Niphotrichum japonicum, focusing on chromosome 3.

The project will evaluate read quality and preprocessing, generate and assess a genome assembly, and perform structural and functional annotation.

Furthermore, RNA-seq data will be analyzed to identify differentially expressed genes under heat stress conditions.

To extend the analysis, additional methods will be used to compare assemblies and assess assembly quality, as well as to investigate the biological functions of differentially expressed genes.

The goal is to answer questions related to data quality, assembly performance, annotation accuracy, and gene expression patterns.


---

## Samples and data types

<html>
<body>

Data type | Sample | Technology | Notes
-- | -- | -- | --
DNA-seq | Niphotrichum japonicum (chromosome 3) | Illumina | Short reads, requires trimming
DNA-seq | Niphotrichum japonicum (chromosome 3) | Nanopore | Long reads, higher error rate
RNA-seq | Niphotrichum japonicum under heat stress conditions | Illumina | Already preprocessed (trimmed)

---

## Data description

The dataset consists of both genomic DNA sequencing data and RNA-seq data. The genomic data includes both short-read Illumina data and long-read Nanopore data. Illumina reads provide high accuracy but shorter read lengths, while Nanopore reads provide longer reads that can help resolve repetitive regions, albeit with higher error rates.

The RNA-seq data is generated from Niphotrichum japonicum under heat stress conditions and is used to study differential gene expression. These reads are already trimmed and do not require preprocessing.

Due to time constraints, the analyses will primarily focus on chromosome 3 rather than the entire genome.

The combination of short and long reads allows for improved genome assembly, while RNA-seq data enables downstream functional analysis of gene expression changes.

---

## Analyses and softwares

### Genome data processing

* FastQC – quality control of Illumina reads (before and after trimming)
* Trimmomatic – trimming of Illumina genomic reads

### Genome assembly

* Flye – de novo assembly using Nanopore long reads
* BWA – mapping Illumina reads to the assembly (for polishing)
* SAMtools – processing alignment files for polishing
* Pilon – polishing of the assembly using Illumina reads

### Assembly evaluation

* QUAST – assembly statistics (N50, contigs, total length)
* BUSCO – completeness assessment based on conserved genes

### Additional assembly evaluation (extra analysis)

* Merqury – k-mer based assembly quality evaluation

### Annotation

* BRAKER3 (if available) or AUGUSTUS – structural annotation (gene prediction)
* EggNOG-mapper – functional annotation of predicted genes

### RNA-seq analysis

* STAR – RNA-seq alignment to the genome
* SAMtools – processing RNA alignments
* featureCounts – read counting per gene
* DESeq2 – differential expression analysis

### Functional analysis (extra analysis)

* clusterProfiler – GO enrichment analysis of differentially expressed genes

### Comparative genomics (extra analysis)

* MUMmer – genome alignment and comparison between assemblies


---

<!--StartFragment--><html><head></head><body><h2>Time frame</h2>
Day | Process | Status | Data type | Software | Estimated time
-- | -- | -- | -- | -- | --
28/3 | Intro seminar | Completed | - | - | 2 h
8/4 | GitHub seminar | Completed | - | GitHub | 4 h
10/4 | Write project plan (deadline) | Completed | - | GitHub | 4 h
  | Quality control (before trimming) |   | Illumina (FASTQ) | FastQC | ~10 min / file
  | Read trimming |   | Illumina (FASTQ) | Trimmomatic | ~50 min / file
  | Quality control (after trimming) |   | Illumina (FASTQ) | FastQC | ~10 min / file
  | Genome assembly (chr3) |   | Nanopore (FASTA) | Flye | ~2–4 h
  | Mapping for polishing |   | Illumina + assembly | BWA | ~30 min
  | Assembly polishing |   | Assembly + Illumina | Pilon | ~1 h
  | Assembly evaluation |   | Assembly (FASTA) | QUAST | <15 min
  | Assembly completeness |   | Assembly (FASTA) | BUSCO | ~10–30 min
  | Extra evaluation (k-mer based) |   | Reads + assembly | Merqury | ~30–60 min
  | Structural annotation |   | Assembly (FASTA) | BRAKER3 / AUGUSTUS | ~1–2 h
  | Functional annotation |   | Proteins | EggNOG-mapper | ~1–2 h
  | RNA-seq alignment |   | RNA-seq (FASTQ) | STAR | ~30 min
  | Alignment processing |   | BAM files | SAMtools | ~10–20 min
  | Read counting |   | BAM files | featureCounts | ~1–2 h
  | Differential expression analysis |   | Count matrix | DESeq2 | <10 min
  | GO enrichment analysis (extra) |   | DEG list | clusterProfiler | ~1 h
  | Assembly comparison (extra) |   | Assemblies | MUMmer | ~30–60 min
22/5 | Submit GitHub Wiki (deadline) |   | - | GitHub | -
25/5 | Submit presentation (deadline) |   | - | - | -
26/5 | Final presentation |   | - | - | 10 + 5 min

---

## Data management plan

### Naming convention

All files will be named using clear and descriptive names. File names will not contain spaces, special characters, or inconsistent capitalization. Underscores will be used to separate words.

Dates will follow the ISO 8601 format (YYYYMMDD). File names will include relevant information such as data type, processing step, and sample name.

Example:
* 20260409_sample1_trimmed_RNAseq.fastq.gz



### Directory structure

The project will be organized into three main directories:

* data/
* code/
* results/

The data directory will contain subfolders for:

* raw_data/ (original files, unchanged)
* trimmed_data/
* intermediate_data/
* metadata/

The code directory will contain all scripts used in the project. Scripts will be named using a consistent format:

number_step_description.sh

Example:
* 01_qc_fastqc.sh
* 02_trimming_trimmomatic.sh

The results directory will contain outputs from each analysis step, such as assembly files, annotation results, and differential expression outputs.



### Data storage and large files

Large files such as FASTQ, BAM and assembly files will not be stored in the GitHub repository. Instead, they will be stored on UPPMAX project storage.

Symbolic links will be used to access large files from the working directories. This allows efficient storage use and avoids duplication of large datasets.

Raw data files will not be modified and will always be kept in their original form.


---

## Challenges and limitations

This project includes several challenges related to both the data and the analysis steps.

One challenge is the difference between sequencing technologies. Nanopore reads are long and useful for assembly, but they have a higher error rate than Illumina reads. Polishing with Illumina data can reduce errors, but some mistakes may still remain.

Another limitation is that only chromosome 3 is analyzed instead of the whole genome. This makes the analysis faster, but it may limit the biological interpretation.

Genome assembly is also difficult because of repetitive regions and uneven coverage. These can lead to fragmented or incorrect assemblies.

For RNA-seq analysis, results depend on the quality of the genome assembly and annotation. If genes are missing or incorrectly predicted, this can affect read counting and differential expression results.

The choice of parameters during trimming and assembly can also affect the results. Poor parameter choices may reduce data quality or assembly accuracy.



</body></html><!--EndFragment-->
</body>
</html>
