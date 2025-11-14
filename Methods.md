### 1. Quality control and trimming
[Click to see the results](Quality-control-and-trimming)

An initial quality control report of the raw sequencing reads, generated with `FastQC` and summarized with `MultiQC`, was provided with the dataset and used to assess overall sequencing quality, adapter presence, and base composition. Only reads that passed the reception control (RC) status were retained for further analysis.

Quality filtering and adapter removal were performed with `Trimmomatic` (v0.39) in paired-end mode using the following parameters:

`ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 SLIDINGWINDOW:4:20 TRAILING:3 MINLEN:50`

These parameters were selected to ensure light trimming, removing low-quality trailing bases and adapter contamination while preserving high-quality sequences. Light trimming is preferred for RNA-seq analysis, as aggressive quality-based trimming has been shown to introduce expression bias and reduce accuracy in differential expression estimates (Williams et al., 2016). Specifically, `SLIDINGWINDOW:4:20` trimmed reads when the average quality within a 4 base window fell below a Phred score of 20, `TRAILING:3` removed low-quality bases at the 3′ end, and `MINLEN:50` discarded reads shorter than 50 bp after trimming. The `ILLUMINACLIP` step removed Illumina adapter sequences using the default TruSeq3 database.

Post-trimming quality was assessed again with `FastQC`, the results were aggregated using `MultiQC`, and compared to the raw reads assessment to confirm the effectiveness of the trimming process.

#### Scripts
[QC raw read](https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/code/01_preprocessing/01_fast_qc_raw_reads.sh) | [Trimming script](https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/code/01_preprocessing/02_trimming_all.sh) | [QC trimmed reads](https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/code/01_preprocessing/03_1_fast_qc_post_trim.sh) | [MultiQC](https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/code/01_preprocessing/03_2_multiqc.sh)
