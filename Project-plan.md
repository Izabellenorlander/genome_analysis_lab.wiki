# Project Plan

## Introduction

The selected paper is "Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress
responses in mosses" (Zhou et al. 2023). The study investigates genome structure and heat stress responses in moss.

## Aim

The aim of this project is to reproduce parts of the genome assembly and transcriptome analysis of Niphotrichum japonicum, focusing on chromosome 3, and to investigate gene expression changes under heat stress.

## Samples and data types

<html>
<body>

Data type | Sample | Technology | Notes
-- | -- | -- | --
DNA-seq | Niphotrichum japonicum (chromosome 3) | Illumina | Short reads, requires trimming
DNA-seq | Niphotrichum japonicum (chromosome 3) | Nanopore | Long reads, higher error rate
RNA-seq | Niphotrichum japonicum under heat stress conditions | Illumina | Already preprocessed (trimmed)



## Data description

The dataset consists of both genomic DNA sequencing data and RNA-seq data. The genomic data includes both short-read Illumina data and long-read Nanopore data. Illumina reads provide high accuracy but shorter read lengths, while Nanopore reads provide longer reads that can help resolve repetitive regions, albeit with higher error rates.

The RNA-seq data is generated from Niphotrichum japonicum under heat stress conditions and is used to study differential gene expression. These reads are already trimmed and do not require preprocessing.

Due to time constraints, the analyses will primarily focus on chromosome 3 rather than the entire genome.

The combination of short and long reads allows for improved genome assembly, while RNA-seq data enables downstream functional analysis of gene expression changes.


## Analyses pipeline



</body></html><!--EndFragment-->
</body>
</html>
