## Overview
After the chromosome 3 assembly had been repeat-masked and annotated, RNA-seq reads were mapped to the assembly. This was done to determine which RNA-seq reads originated from genes located on the chromosome 3 assembly. The mapped reads were then used for read counting with featureCounts, which produced a gene count table for differential expression analysis.

The RNA-seq part of the project used one control sample and one heat-treated sample:

* Control_1
* Heat_treated_42_12h_1

The scripts used for this part of the analysis were:

code/08_hisat2_index.sh

code/09_hisat2_mapping.sh

code/11_featurecounts.sh

The main output folders were:

results/09_hisat2_index/

results/10_hisat2_mapping/

results/12_featurecounts/

## HISAT2 indexing
Before RNA-seq reads could be mapped, the repeat-masked assembly was indexed using HISAT2. The indexed reference was based on the repeat-masked chromosome 3 assembly.

The input file was:

results/08_repeatmasker/assembly.fasta.masked

The output folder was:

results/09_hisat2_index/

This step generated the HISAT2 index files needed for RNA-seq mapping.

## RNA-seq mapping with HISAT2
The RNA-seq reads were mapped to the repeat-masked chromosome 3 assembly using HISAT2. HISAT2 was chosen because it is a splice-aware aligner, which is important for eukaryotic RNA-seq data. In eukaryotes, RNA-seq reads may span exon-exon junctions, so the aligner must be able to account for introns.

The RNA-seq reads came from two conditions:


<!--StartFragment--><html><head></head><body>
Sample | Condition
-- | --
Control_1 | Control
Heat_treated_42_12h_1 | Heat-treated sample, 42°C for 12 h

</body></html><!--EndFragment-->

The main output files from HISAT2 and SAMtools were sorted and indexed BAM files:

results/10_hisat2_mapping/Control_1.sorted.bam

results/10_hisat2_mapping/Control_1.sorted.bam.bai

results/10_hisat2_mapping/Heat_treated_42_12h_1.sorted.bam

results/10_hisat2_mapping/Heat_treated_42_12h_1.sorted.bam.bai

The BAM files were then used for downstream read counting and for BRAKER annotation evidence.

## HISAT2 mapping results
The HISAT2 mapping rates were low for both samples.


<!--StartFragment--><html><head></head><body>
Sample | Overall alignment rate
-- | --
Control_1 | 9.29%
Heat_treated_42_12h_1 | 8.74%

</body></html><!--EndFragment-->

More detailed HISAT2 results are shown below.


<!--StartFragment--><html><head></head><body>
Metric | Control_1 | Heat_treated_42_12h_1
-- | -- | --
Read pairs | 21,684,383 | 22,254,075
Aligned concordantly 0 times | 19,840,559 | 20,423,620
Aligned concordantly exactly 1 time | 1,713,327 | 1,693,720
Aligned concordantly >1 time | 130,497 | 136,735
Overall alignment rate | 9.29% | 8.74%

</body></html><!--EndFragment-->

## Interpretation of RNA-seq mapping
The mapping rates were low, but this result was expected because the RNA-seq reads represent the whole transcriptome, while the reference used for mapping was only the chromosome 3 assembly. Reads originating from genes on other chromosomes could not map to the chromosome 3 reference.

Therefore, the low mapping rate should not be interpreted as a general failure of the RNA-seq data. Instead, it mainly reflects the fact that the reference assembly only contains a subset of the genome.

The reads that did map were still useful because they provided information about genes located on the chromosome 3 assembly.

## Merged RNA-seq BAM file for BRAKER
For structural annotation with BRAKER, the RNA-seq evidence from the mapped samples was merged into a single BAM file. This merged BAM file was used to provide transcript evidence for gene prediction.

The merged RNA-seq BAM file was:

results/10_hisat2_mapping/merged_rnaseq.bam

This RNA-seq evidence helped BRAKER predict gene models in the chromosome 3 assembly.

## Read counting with featureCounts

After mapping, featureCounts was used to count how many RNA-seq reads were assigned to each predicted gene from the BRAKER annotation.

The input files were:

results/11_braker/braker.gtf

results/10_hisat2_mapping/Control_1.sorted.bam

results/10_hisat2_mapping/Heat_treated_42_12h_1.sorted.bam

The main output file was:

results/12_featurecounts/gene_counts.txt

featureCounts used the gene annotation from BRAKER and counted reads assigned to gene features. This produced the count matrix used as input for DESeq2.

## featureCounts results
The featureCounts summary is shown below.

<!--StartFragment--><html><head></head><body>
Category | Control_1 | Heat_treated_42_12h_1
-- | -- | --
Assigned | 3,101,981 | 2,935,990
Unassigned_Unmapped | 39,340,775 | 40,618,188
Unassigned_Read_Type | 0 | 0
Unassigned_Singleton | 0 | 0
Unassigned_MappingQuality | 0 | 0
Unassigned_Chimera | 0 | 0
Unassigned_FragmentLength | 0 | 0
Unassigned_Duplicate | 0 | 0
Unassigned_MultiMapping | 764,469 | 743,599
Unassigned_Secondary | 0 | 0
Unassigned_NonSplit | 0 | 0
Unassigned_NoFeatures | 580,934 | 596,741
Unassigned_Overlapping_Length | 0 | 0
Unassigned_Ambiguity | 59,526 | 64,165

</body></html><!--EndFragment-->

Around 3 million reads were assigned to predicted genes in each sample. This was enough to continue with exploratory differential expression analysis.

## Interpretation of featureCounts results

Most unassigned reads were classified as Unassigned_Unmapped, which is consistent with the low HISAT2 mapping rates. This was expected because most RNA-seq reads likely came from genes outside chromosome 3.

The number of assigned reads was similar between the two samples:

* Control_1: 3,101,981 assigned reads
* Heat_treated_42_12h_1: 2,935,990 assigned reads

This suggests that the mapped and assigned fraction was reasonably balanced between the two samples. The resulting gene count table could therefore be used for DESeq2, although the differential expression analysis should be interpreted cautiously because only one sample per condition was available.

## Count matrix for DESeq2
The featureCounts output contained gene-level counts for the two samples. The count columns were extracted in R and renamed as:

<!--StartFragment--><html><head></head><body>
Original sample | Name used in DESeq2
-- | --
Control_1.sorted.bam | Control
Heat_treated_42_12h_1.sorted.bam | Heat

</body></html><!--EndFragment-->

The count matrix contained 3,474 genes, corresponding to the genes predicted by BRAKER.

This count matrix was used as the input for DESeq2 in the next step of the analysis.

## Why mapping and read counting were important

RNA-seq mapping and read counting connect the genome assembly to gene expression analysis.

The workflow can be summarised as:

RNA-seq reads
   ↓
HISAT2 mapping to chromosome 3 assembly
   ↓
Sorted and indexed BAM files
   ↓
featureCounts using BRAKER gene annotation
   ↓
Gene count table
   ↓
DESeq2 differential expression analysis

Without read mapping and read counting, it would not be possible to estimate expression levels for predicted genes or compare gene expression between the control and heat-treated samples.

## Limitations
There are several important limitations in this part of the analysis.

<!--StartFragment--><html><head></head><body>
Limitation | Consequence
-- | --
The reference was only chromosome 3 | Most RNA-seq reads from other chromosomes could not map
Mapping rates were low | Expression analysis only reflects genes represented in the chromosome 3 assembly
The assembly was fragmented | Some genes may be split across contigs or missing
Annotation was computationally predicted | Some reads may not be assigned if gene models are incomplete
Only one control and one heat-treated sample were used | Differential expression analysis lacks biological replication
RNA-seq evidence came from only selected samples | Genes not expressed in these samples may be difficult to annotate or quantify

</body></html><!--EndFragment-->

## Conclusion
RNA-seq reads from one control sample and one heat-treated sample were mapped to the repeat-masked chromosome 3 assembly using HISAT2. The mapping rates were 9.29% for the control sample and 8.74% for the heat-treated sample, which was expected because the reference only contained chromosome 3. Despite the low mapping rate, featureCounts assigned around 3 million reads per sample to predicted genes. This produced a gene count table for 3,474 BRAKER-predicted genes, which was used for exploratory differential expression analysis with DESeq2.
