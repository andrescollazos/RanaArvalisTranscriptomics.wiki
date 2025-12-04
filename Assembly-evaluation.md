### Read representation

The assembled transcriptome showed consistent read representation across all 16 samples (Table 1). Overall alignment rates ranged from 97.8% to 99.1%, indicating that most sequenced fragments were captured by the assembly. Between 9% and 17% of reads mapped uniquely as properly paired (Concordant = 1), while 68% to 78% mapped concordantly to multiple locations (Concordant > 1). The high proportion of multi-mapped reads is expected for de novo transcriptome assemblies, as isoforms, paralogous genes, and repetitive untranslated regions often share sequence similarity.

Reads assigned to other mapping categories accounted for 10–15%, including discordant pairs, single-end mappings, and multi-mapped singletons. Unmapped reads were below 2.2% across all samples, indicating that the transcriptome assembly effectively captured the majority of expressed RNA sequences without signs of redundancy or fragmentation.

**Table 1**. Summary of read alignment statistics showing overall alignment rates, concordant and discordant mappings, and unmapped reads across the 16 samples.

<table>
  <thead>
    <tr>
      <th>Sample</th>
      <th>Total reads</th>
      <th>Overall alignment (%)</th>
      <th>Concordant = 1 (%)</th>
      <th>Concordant &gt; 1 (%)</th>
      <th>Other Categories (%)</th>
      <th>Unmapped (%)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>P32262_201</td><td>44,827,176</td><td>98.48</td><td>12.22</td><td>75.52</td><td>10.74</td><td>1.52</td></tr>
    <tr><td>P32262_204</td><td>44,344,586</td><td>98.67</td><td>9.44</td><td>77.8</td><td>11.43</td><td>1.33</td></tr>
    <tr><td>P32262_209</td><td>47,035,524</td><td>98.42</td><td>12.93</td><td>73.18</td><td>12.31</td><td>1.58</td></tr>
    <tr><td>P32262_210</td><td>44,684,193</td><td>98.45</td><td>13.86</td><td>71.52</td><td>13.07</td><td>1.55</td></tr>
    <tr><td>P32262_217</td><td>47,739,140</td><td>98.74</td><td>16.38</td><td>70.3</td><td>12.06</td><td>1.26</td></tr>
    <tr><td>P32262_242</td><td>46,327,640</td><td>98.26</td><td>12.65</td><td>72.95</td><td>12.66</td><td>1.74</td></tr>
    <tr><td>P32262_252</td><td>37,131,119</td><td>98.66</td><td>15.63</td><td>71.29</td><td>11.74</td><td>1.34</td></tr>
    <tr><td>P32262_257</td><td>44,386,032</td><td>98.89</td><td>16.08</td><td>72.21</td><td>10.6</td><td>1.11</td></tr>
    <tr><td>P32262_258</td><td>50,309,283</td><td>98.62</td><td>11.51</td><td>75.34</td><td>11.77</td><td>1.38</td></tr>
    <tr><td>P32262_265</td><td>44,658,072</td><td>98.71</td><td>12.94</td><td>73.67</td><td>12.1</td><td>1.29</td></tr>
    <tr><td>P32262_266</td><td>45,172,689</td><td>98.71</td><td>16.23</td><td>71.42</td><td>11.06</td><td>1.29</td></tr>
    <tr><td>P32262_271</td><td>44,838,019</td><td>98.48</td><td>15.67</td><td>69.83</td><td>12.98</td><td>1.52</td></tr>
    <tr><td>P32262_272</td><td>49,498,642</td><td>98.5</td><td>9.01</td><td>77.35</td><td>12.14</td><td>1.5</td></tr>
    <tr><td>P32262_276</td><td>42,096,391</td><td>97.82</td><td>14.93</td><td>68.34</td><td>14.55</td><td>2.18</td></tr>
    <tr><td>P32262_278</td><td>51,767,398</td><td>99.06</td><td>14.12</td><td>75.5</td><td>9.44</td><td>0.94</td></tr>
    <tr><td>P32262_306</td><td>48,004,541</td><td>99.09</td><td>9.13</td><td>81</td><td>8.96</td><td>0.91</td></tr>
  </tbody>
</table>

### Conventional contig length statistics

The assembly contained 310,286 Trinity “genes” and 498,411 transcripts, with a GC content of 44.6%. The ratio of transcripts to genes (≈1.6) indicates a moderate number of isoforms per gene, typical for de novo transcriptomes.

For all contigs, the N50 was 1,154 bp and the N10 reached 4,903 bp, while the median contig length was 366 bp (Table 2). When only the longest isoform per gene was considered, the N50 decreased to 711 bp and the N10 to 4,023 bp, reflecting the expected reduction after removing redundant isoforms.

As the Nx statistic can be influenced by isoform redundancy, it provides only a general overview of assembly contiguity. A more informative measure for transcriptome assemblies, the Ex90N50, is presented later.

**Table 2**. Summary of conventional Nx and related contig length statistics for all contigs and for the longest isoform per gene.

<table>
  <thead>
    <tr>
      <th>Statistic</th>
      <th>Based on ALL transcript contigs</th>
      <th>Based on ONLY LONGEST ISOFORM per 'gene'</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Contig N10</td><td>4,903</td><td>4,023</td></tr>
    <tr><td>Contig N20</td><td>3,335</td><td>2,489</td></tr>
    <tr><td>Contig N30</td><td>2,369</td><td>1,601</td></tr>
    <tr><td>Contig N40</td><td>1,681</td><td>1,041</td></tr>
    <tr><td>Contig N50</td><td>1,154</td><td>711</td></tr>
    <tr><td>Median contig length (bp)</td><td>366</td><td>328</td></tr>
    <tr><td>Average contig (bp)</td><td>704</td><td>561</td></tr>
    <tr><td>Total assembled bases</td><td>350,997,760</td><td>174,009,208</td></tr>
  </tbody>
</table>

### Recovery of full-length protein-coding transcripts

The comparison of assembled transcripts against the SwissProt protein database showed high recovery of full-length and nearly full-length coding sequences (Table 3). A total of 9,605 proteins were completely reconstructed, with transcripts covering 100% of their length. When including nearly complete matches (≥90% coverage), the number increased to 11,242 proteins. The ≥80% coverage category contained 12,318 proteins, indicating that the majority of coding regions were well represented in the assembly.

Lower coverage bins (20–70%) accounted for fewer transcripts, which likely correspond to low-expression genes, untranslated regions, or fragmented sequences. The distribution across bins suggests that the assembly achieved broad representation of expressed genes with limited fragmentation.

**Table 3**. Distribution of reconstructed SwissProt proteins by percent length coverage, showing the number of proteins covered by at least each threshold.

<table>
  <thead>
    <tr>
      <th># hit_pct_cov_bin</th>
      <th>count_in_bin</th>
      <th>&gt;bin_below</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>100</td><td>9,605</td><td>9,605</td></tr>
    <tr><td>90</td><td>1,637</td><td>11,242</td></tr>
    <tr><td>80</td><td>1,076</td><td>12,318</td></tr>
    <tr><td>70</td><td>858</td><td>13,176</td></tr>
    <tr><td>60</td><td>866</td><td>14,042</td></tr>
    <tr><td>50</td><td>917</td><td>14,959</td></tr>
    <tr><td>40</td><td>931</td><td>15,890</td></tr>
    <tr><td>30</td><td>1,007</td><td>16,897</td></tr>
    <tr><td>20</td><td>1,089</td><td>17,986</td></tr>
    <tr><td>10</td><td>486</td><td>18,472</td></tr>
  </tbody>
</table>

### BUSCO

BUSCO analysis using the tetrapoda_odb10 database identified 87.1% of genes as complete, including 33.1% single-copy and 54.0% duplicated BUSCOs (Table 4). An additional 2.4% were fragmented, and 10.5% were missing from the assembly. The high level of duplicated BUSCOs is expected for transcriptome assemblies, as multiple isoforms from the same gene are often reconstructed. Overall, these results indicate good completeness and gene representation in the assembled transcriptome.

**Table 4**. BUSCO completeness results for the assembled transcriptome based on the _tetrapoda_odb10 database_.

<table>
  <thead>
    <tr>
      <th>Metric</th>
      <th>Value</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>Total BUSCO groups searched</td><td>5,310</td><td>Total genes from the tetrapoda_odb10 database used for assessment.</td></tr>
    <tr><td>Complete BUSCOs (C)</td><td>4626 (87.1%)</td><td>Fully recovered genes</td></tr>
    <tr><td>Single-copy (S)</td><td>1756 (33.1%)</td><td>Complete BUSCOs present only once.</td></tr>
    <tr><td>Duplicated (D)</td><td>2870 (54.0%)</td><td>Complete BUSCOs found more than once.</td></tr>
    <tr><td>Fragmented BUSCOs (F)</td><td>127 (2.4%)</td><td>BUSCOs partially recovered.</td></tr>
    <tr><td>Missing BUSCOs (M)</td><td>557 (10.5%)</td><td>Not detected</td></tr>
  </tbody>
</table>

### Number of expressed genes and transcripts

The number of expressed features was evaluated at both the gene and transcript levels using TPM-based expression matrices (Figure 5). The plots show that the number of expressed features decreases as the minimum TPM threshold increases and rises sharply as the threshold approaches zero. This indicates that most transcripts are expressed at low levels, while only a small fraction are highly expressed, as typically observed in RNA-seq data.

<table>
<tr>
  <td align="center" width="50%">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/04_quantification/number_expressed_genes.png?raw=true" width="95%" height="280px"/>
    <div><b>Figure 5.a.</b> Cumulative number of expressed genes at increasing TPM thresholds.</div>
  </td>
  <td align="center" width="50%">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/04_quantification/number_expressed_transcripts.png?raw=true" width="95%" height="280px"/>
    <div><b>Figure 5.b.</b> Cumulative number of expressed transcripts at increasing TPM thresholds.</div>
  </td>
</tr>
</table>

### ExN50

The ExN50 statistic, computed from the transcript-level expression matrix, describes the relationship between transcript contiguity and expression level (Figure 6). The ExN50 curve remains relatively low (~1400–1600 bp) between Ex30–45%, followed by a steady increase and a peak near Ex90–95%, where ExN50 reaches approximately 2000 bp. This pattern indicates that the most highly and moderately expressed transcripts are generally longer and well assembled, while the inclusion of lowly expressed or fragmented transcripts beyond 95% causes the expected decline in N50 at Ex100%.

<div align="center">
<table>
<tr>
  <td align="center">
    <img src="https://github.com/andrescollazos/RanaArvalisTranscriptomics/blob/main/docs/figures/04_quantification/Ex90N50.png?raw=true" width="95%" height="280px"/>
    <div><b>Figure 6.</b> ExN50 curve showing transcript contiguity across expression levels.</div>
  </td>
</tr>
</table>
</div>


