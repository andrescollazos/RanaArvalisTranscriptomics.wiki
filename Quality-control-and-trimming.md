## Sequence counts

After trimming, the total number of reads decreased by approximately 24% across samples. This reduction resulted from the removal of low-quality bases, adapter sequences, and fragments shorter than 50 bp by Trimmomatic. The duplication rate remained nearly unchanged, with only about 0.19% variation between the raw and trimmed datasets, confirming that trimming did not affect library complexity. (See [script](https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/code/01_preprocessing/postprocessing/sequence_counts_diff.py))

## Per base sequence quality

The overall quality profile remained high before and after trimming (Figure 1). In both datasets, the mean Phred scores were consistently above 35 across nearly all positions, indicating excellent base-calling accuracy. In the raw reads (Figure 1.a), a slight decline in quality was observed toward the 3′ ends, a common pattern caused by the accumulation of sequencing errors during later cycles. After trimming (Figure 1.b), the curve became more uniform, with the 3′ drop largely removed. This improvement reflects the removal of low-quality trailing bases by the `SLIDINGWINDOW:4:20` and `TRAILING:3` parameters.

<table>
<tr>
  <td align="center" width="50%">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/01_preprocessing/per_base_seq_quality_1.png?raw=true" width="95%" height="280px"/>
    <div>Figure 1.a. Sequence quality histogram of the raw reads.</div>
  </td>
  <td align="center" width="50%">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/01_preprocessing/per_base_seq_quality_2.png?raw=true" width="95%" height="280px"/>
    <div>Figure 1.b. Sequence quality histogram of the trimmed reads.</div>
  </td>
</tr>
</table>


## Per sequence quality scores

In the raw reads (Figure 2.a), the majority of reads had mean Phred scores between 38 and 40. In the trimmed reads (Figure 2.b), the distribution of mean quality scores remained in the same range, indicating that trimming removed low-quality reads without altering the overall read quality.

<table>
<tr>
  <td align="center" width="50%">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/01_preprocessing/per_seq_score_1.png?raw=true" width="95%" height="280px"/>
    <div>Figure 2.a. Distribution of mean Phred quality scores per read for the raw dataset.</div>
  </td>
  <td align="center" width="50%">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/01_preprocessing/per_seq_score_2.png?raw=true" width="95%" height="280px"/>
    <div>Figure 2.b. Distribution of mean Phred quality scores per read for the trimmed dataset.</div>
  </td>
</tr>
</table>

## Per base sequence content

In the raw reads, strong nucleotide bias was observed at the 5′ end of the reads. This imbalance corresponds to uneven representation of A, T, G, and C among the first few bases (~12 bp), while the remaining read positions display a stable base composition. Such bias is characteristic of RNA-seq libraries generated with random hexamer priming, where non-random priming efficiency at the beginning of transcripts leads to unequal nucleotide frequencies (Hansen et al., 2010). After trimming, the 5′ end bias remains almost identical, as expected since the trimming parameters act mainly on low-quality regions at the 3′ end. The slight irregularities observed at the end of the raw read are reduced, indicating that low-quality trailing bases and short residual sequences were effectively removed.

## Per sequence GC Content

In both the raw and trimmed datasets, the GC content distribution showed a clear bimodal pattern with peaks around 45% and 55%. The height and spread of these peaks remained consistent, and the curves overlapped across samples at similar percentages. This confirms that trimming did not affect the GC composition of the reads, as expected from parameters targeting low-quality bases and adapter sequences at the 3′ end.

<table>
<tr>
  <td align="center" width="50%">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/01_preprocessing/gc_content_1.png?raw=true" width="95%" height="280px"/>
    <div>Figure 3.a. Per sequence GC content distribution for the raw dataset.</div>
  </td>
  <td align="center" width="50%">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/01_preprocessing/gc_content_2.png?raw=true" width="95%" height="280px"/>
    <div>Figure 3.b. Per sequence GC content distribution for the trimmed dataset.</div>
  </td>
</tr>
</table>

## Per base N content

Both the raw and trimmed datasets showed extremely low N content across all positions, with values remaining close to zero and never approaching the 1% threshold. This indicates that the sequencer produced high-confidence base calls and that trimming did not alter this pattern of low ambiguity.

## Sequence length distribution

In the raw data, all reads had a fixed length of 151 bp, indicating uniform sequencing output from the Illumina platform. After trimming, the sequence length distribution became broader, with most reads remaining close to 150 bp but extending to shorter lengths. This pattern reflects the removal of adapter-contaminated or low-quality regions as defined by the Trimmomatic parameters. On average, 98.49% of reads per sample retained their original 151 bp length, while only a small fraction was shortened due to the removal of adapters or low-quality bases.
Sequence Duplication Levels
Both the raw and trimmed datasets show nearly identical duplication profiles. The majority of reads occur only once, with gradually decreasing proportions for higher duplication levels, and similar peaks are visible beyond 100× and 1k× duplication. The y-axis values confirm that trimming did not affect duplication frequencies as expected since Trimmomatic removes adapter and low-quality regions but does not alter the underlying biological or technical duplication.

## Overrepresented sequences by sample

In the raw data, the proportion of overrepresented sequences per sample ranged mostly between 0.5% and 3%, with a few samples showing higher contributions from the remaining overrepresented sequences. After trimming, these proportions remained nearly identical, with an average change of +0.03% for the top overrepresented sequence and +2.5% for the remaining ones. This indicates that trimming did not substantially alter overrepresentation levels. The small relative increase results from the reduced total read count after trimming, which slightly increases the proportional contribution of these sequences. Overall, the distribution and magnitude of overrepresented sequences remained stable

## Adapter content
In the raw dataset (Figure 4.a), adapter content remained low until approximately 100 bp, after which it rose steeply, exceeding 20% by 150 bp. This indicates that a substantial fraction of reads extended into adapter regions, consistent with the presence of short inserts in some fragments. After trimming (Figure 4.b), the adapter signal was completely removed, with values below 0.1% across all read positions. This shows that the ILLUMINACLIP step in Trimmomatic effectively removed adapter sequences, leaving only biological reads corresponding to genuine RNA fragments.

<table>
<tr>
  <td align="center">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/01_preprocessing/adapter_content_n_1.png?raw=true" width="95%" height="280px"/>
    <div>Figure 4.a. Adapter content profile for the raw reads. Adapter sequences increase sharply beyond 100 bp, indicating short insert fragments.</div>
  </td>
</tr>
<tr>
  <td align="center">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/01_preprocessing/adapter_content_n_2.png?raw=true" width="95%" height="280px"/>
    <div>Figure 4.b. Adapter content profile for the trimmed reads. Adapter sequences are fully removed after trimming, remaining below 0.1% across the read length.</div>
  </td>
</tr>
</table>


***


The trimmed dataset shows excellent overall quality, with all major quality control metrics meeting the expected standards for RNA-seq data. The few module warnings or failures, such as per base sequence content and sequence duplication, are biologically inherent to transcriptomic libraries rather than indicators of technical issues.
