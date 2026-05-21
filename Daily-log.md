

| Date | What I did |
|---|---|
| 2026-04-06 | Created the GitHub repository  |
| 2026-04-08 | Started setting up the project structure and documentation. |
| 2026-04-15 | Ran FastQC on raw Illumina reads. Performed read trimming with Trimmomatic. Ran FastQC again on the trimmed reads. Added FastQC and Trimmomatic scripts/results to GitHub. |
| 2026-04-16 | Tested Flye assembly runs. Several early Flye jobs failed or timed out due to resource or runtime limits. Adjusted the assembly setup. |
| 2026-04-17 | Successfully ran the final Flye assembly. Generated the main assembly file `assembly.fasta` and assembly summary files. |
| 2026-04-22 | Ran QUAST to evaluate the Flye assembly. Ran BUSCO to assess conserved gene content in the chromosome 3 assembly. Added assembly evaluation results to GitHub. |
| 2026-04-27 | Tested STAR indexing and mapping. This approach was later not used as the final RNA-seq mapping method. |
| 2026-04-28 | Ran RepeatMasker on the Flye assembly. Built a HISAT2 index and mapped RNA-seq reads to the repeat-masked chromosome 3 assembly. |
| 2026-05-06 | Continued RNA-seq mapping and generated sorted/indexed BAM files. Merged RNA-seq BAM files for BRAKER. Ran BRAKER for structural gene annotation. |
| 2026-05-08 | Ran featureCounts to count reads assigned to predicted genes. Added repeat masking, HISAT2, BRAKER and featureCounts scripts to GitHub. |
| 2026-05-10 | Ran DESeq2 analysis in R using the featureCounts output. Generated `DESeq2_results.csv` and the MA plot. |
| 2026-05-11 | Ran EggNOG-mapper for functional annotation of predicted proteins/transcripts. Added DESeq2 and EggNOG scripts to GitHub. |
| 2026-05-14 | Cleaned and updated the R scripts for DESeq2 and GO enrichment. Ran Merqury on the original Flye assembly. Ran MUMmer comparison against the *Ceratodon purpureus* reference genome. Added Merqury and MUMmer scripts to GitHub. |
| 2026-05-15 | Re-ran raw FastQC using corrected project paths. Organised DESeq2 and GO enrichment outputs into result folders. Updated R scripts and pushed cleaned versions to GitHub. |
| 2026-05-21 | Ran Pilon polishing of the Flye assembly using Illumina reads. Ran QUAST to compare the original Flye assembly and the Pilon-polished assembly. Ran Merqury again on the Pilon-polished assembly to evaluate improvement after polishing. Added Pilon and polished assembly evaluation scripts to GitHub. |
