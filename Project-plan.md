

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

## Changes made during the project

The original project plan was written before the analyses were performed. Most of the planned workflow was completed, but some steps were adjusted during the project.

| Planned step | What changed | Reason/comment |
|---|---|---|
| RNA-seq alignment with STAR | HISAT2 was used as the final RNA-seq aligner | STAR was tested, but HISAT2 was used in the final workflow because it worked better for the downstream analysis |
| Assembly polishing before downstream analyses | Pilon polishing was performed after the main downstream workflow | This was not the ideal order. The polished assembly was therefore used to evaluate improvement, while repeat masking, annotation, RNA-seq mapping and differential expression were based on the original Flye assembly |
| Merqury as extra assembly evaluation | Merqury was run both before and after Pilon polishing | This made it possible to compare the original Flye assembly with the Pilon-polished assembly |
| GO enrichment as functional extra analysis | GO enrichment was performed after DESeq2 using clusterProfiler | This helped interpret the differentially expressed genes biologically |
| Assembly comparison with MUMmer | MUMmer was used to compare the assembly to *Ceratodon purpureus* | This was used to investigate local sequence similarity to a related moss genome |
| Full chromosome-level scaffolding | Not performed | Hi-C scaffolding was outside the final workflow, so the assembly remained contig-level |
| Full-genome analysis | Not performed | The project focused on chromosome 3 due to the project scope and time constraints |

The most important deviation from the original plan was that Pilon polishing was added after the main downstream workflow had already been completed. Ideally, polishing should be performed before repeat masking, annotation and RNA-seq mapping. In this project, the polished assembly was instead used as an additional assembly improvement and evaluation step.

---

## Time frame

| Day | Process | Status | Data type | Software | Estimated time / comment |
|---|---|---|---|---|---|
| 28/3 | Intro seminar | Completed | - | - | 2 h |
| 8/4 | GitHub seminar | Completed | - | GitHub | 4 h |
| 10/4 | Write project plan (deadline) | Completed | - | GitHub | 4 h |
| 15/4 | Quality control (before trimming) | Completed | Illumina (FASTQ) | FastQC | Raw Illumina reads were checked |
| 15/4 | Read trimming | Completed | Illumina (FASTQ) | Trimmomatic | Trimmed paired and unpaired reads were generated |
| 15/4 | Quality control (after trimming) | Completed | Illumina (FASTQ) | FastQC | Trimmed reads were checked |
| 16/4–17/4 | Genome assembly (chr3) | Completed | Nanopore (FASTQ/FASTA) | Flye | Several test jobs failed or timed out before the final successful run on 17/4 |
| 21/5 | Mapping for polishing | Completed, but performed after main downstream workflow | Illumina + assembly | BWA + SAMtools | Illumina reads were mapped to the Flye assembly for Pilon polishing |
| 21/5 | Assembly polishing | Completed, but performed after main downstream workflow | Assembly + Illumina | Pilon | Polished assembly was generated and used for additional evaluation |
| 22/4 | Assembly evaluation | Completed | Assembly (FASTA) | QUAST | Original Flye assembly was evaluated |
| 22/4 | Assembly completeness | Completed | Assembly (FASTA) | BUSCO | BUSCO was run on the chromosome 3 assembly |
| 14/5 and 21/5 | Extra evaluation (k-mer based) | Completed | Reads + assembly | Merqury | Merqury was run on both the original Flye assembly and the Pilon-polished assembly |
| 6/5 | Structural annotation | Completed | Assembly (FASTA) + RNA-seq BAM | BRAKER | BRAKER was used for structural gene annotation |
| 11/5 | Functional annotation | Completed | Predicted proteins/transcripts | EggNOG-mapper | Functional annotation was performed with EggNOG-mapper |
| 27/4–28/4 | RNA-seq alignment | Completed with changed method | RNA-seq (FASTQ) | STAR tested; HISAT2 used finally | STAR was tested, but HISAT2 was used in the final workflow |
| 28/4 and 6/5 | Alignment processing | Completed | BAM files | SAMtools | BAM files were sorted, indexed and merged |
| 8/5 | Read counting | Completed | BAM files + GTF | featureCounts | Read counts per predicted gene were generated |
| 10/5 | Differential expression analysis | Completed | Count matrix | DESeq2 | DESeq2 was run in R |
| 14/5–15/5 | GO enrichment analysis (extra) | Completed | DEG list + EggNOG annotations | clusterProfiler | GO enrichment analysis was run in R |
| 14/5 | Assembly comparison (extra) | Completed | Assembly + related reference genome | MUMmer | Assembly was compared to *Ceratodon purpureus* |
| 22/5 | Submit GitHub Wiki (deadline) | To be completed | - | GitHub | Final wiki link submitted |
| 25/5 | Submit presentation (deadline) | To be completed | - | - | Final presentation submitted |
| 26/5 | Final presentation | To be completed | - | - | 10 + 5 min |---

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
