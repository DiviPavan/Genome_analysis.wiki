# Answers to Grade 4 and Grade 5 Questions

---

# GRADE 4 QUESTIONS (Q1–27)

---

## Reads Quality Control

### Q1. How is the quality of your data?

The overall quality of the RNA-seq data was generally high across all six samples. Raw reads for BHI (ERR1797972, ERR1797973, ERR1797974) and serum (ERR1797969, ERR1797970, ERR1797971) conditions contained between approximately 23 and 28 million 100 bp paired-end reads per sample, sequenced on the Illumina HiSeq 2500 using Sanger/Illumina 1.9 encoding. No reads were flagged as poor quality before or after trimming.

Per base sequence quality scores remained high across most read positions, although quality decreased slightly toward the 3′ end of the reads, which is typical for Illumina sequencing data. Per sequence quality scores passed in all samples, and adapter content showed low levels of contamination. GC content distributions differed slightly between BHI and serum samples, which is expected in RNA-seq datasets due to differences in transcript abundance and gene expression patterns.

The FastQC reports also showed elevated sequence duplication levels and overrepresented sequences, particularly in the serum samples. Since the overrepresented sequences returned "No Hit" in FastQC, they are likely derived from highly abundant biological transcripts rather than adapter contamination. This is consistent with the strong differential expression observed under serum growth conditions.
---

### Q2. What can generate the "fails" in FastQC and can they cause problems?

**Sequence Duplication LevelsFAIL (all samples)**
High sequence duplication levels are common in RNA-seq datasets because highly expressed genes generate many identical transcript fragments. FastQC thresholds are primarily designed for genomic DNA sequencing, where duplication often indicates PCR bias or technical artifacts. In RNA-seq, however, high duplication can reflect genuine biological expression patterns and is therefore expected. Removing duplicates from RNA-seq data could incorrectly eliminate true biological signal from highly expressed genes. DESeq2 normalization is designed to account for differences in library composition and is not substantially affected by high duplication levels.

**Overrepresented SequencesFAIL (serum samples)**
Overrepresented sequences were more abundant in the serum samples than in the BHI samples. All sequences returned "No Hit" in FastQC, suggesting that they are likely derived from highly abundant biological transcripts rather than adapter contamination. Their consistent presence across serum replicates supports a biological origin. Elevated overrepresented sequences are therefore unlikely to interfere significantly with downstream alignment or differential expression analysis.

**Per Base Sequence ContentWARNING (all samples)**
This warning is commonly observed in RNA-seq datasets and is typically caused by random hexamer priming bias during library preparation. Random primers used during reverse transcription can preferentially bind certain sequence motifs, resulting in non-uniform nucleotide composition at the beginning of reads. This effect usually persists even after trimming and generally has minimal impact on downstream analysis.

**Per Sequence GC ContentWARNING (all samples)**
RNA-seq reads are sampled according to transcript abundance rather than uniformly across the genome. Since different genes have different GC contents, the GC distribution in RNA-seq data often deviates from the theoretical normal distribution expected by FastQC. This is a common feature of transcriptomic datasets and does not necessarily indicate poor data quality.

**Per Tile Sequence QualityWARNING (all samples)**
This warning reflects minor variation in sequencing quality across different regions of the Illumina flow cell. Although some local decreases in quality may occur, the overall read quality remained high, suggesting minimal impact on downstream analyses.

**Sequence Length DistributionWARNING (trimmed samples only)**
This warning occurs because trimming produces reads of variable lengths rather than uniform 100 bp reads. The trimmed reads ranged from approximately 36–100 bp after quality and adapter trimming. Variable read lengths are expected after preprocessing and are compatible with BWA-MEM alignment.
---

# ## Reads Preprocessing
# 
# ### Q3. How many reads have been discarded after trimming?
# 
# | Sample | Condition | Raw Reads | Trimmed Reads | Discarded | % Discarded |
# |---|---|---|---|---|---|
# | ERR1797972 | BHI rep 1 | 27,078,884 | 13,896,690 | 13,182,194 | 49% |
# | ERR1797973 | BHI rep 2 | 23,953,340 | 13,831,750 | 10,121,590 | 42% |
# | ERR1797974 | BHI rep 3 | 23,240,177 | 12,544,127 | 10,696,050 | 46% |
# | ERR1797969 | Serum rep 1 | 25,937,368 | 13,206,103 | 12,731,265 | 49% |
# | ERR1797970 | Serum rep 2 | 26,634,380 | 14,843,614 | 11,790,766 | 44% |
# | ERR1797971 | Serum rep 3 | 27,609,615 | 14,186,338 | 13,423,277 | 49% |
# 
# On average, approximately 46% of raw reads were discarded across all samples. These discarded reads likely included low-quality reads, adapter-contaminated reads, reads that became shorter than the minimum length threshold after trimming, and reads whose mate pairs were removed during preprocessing.

---

### Q4. How can discarding reads affect future analyses and results?

Discarding approximately 46% of reads reduces the total sequencing depth available for downstream mapping and read counting. This can have both positive and negative effects on RNA-seq analysis.

**Positive effects:**
Removing low-quality and adapter-contaminated reads improves alignment accuracy and overall data reliability. Retaining poor-quality reads could lead to incorrect mappings, increased background noise in HTSeq count tables, and reduced accuracy in differential expression analysis.

**Potential negative effects:**
Discarding reads reduces the number of counts available for lowly expressed genes, which may make some genes more difficult to detect statistically. Genes with very low read counts can fall below the detection threshold used during differential expression analysis. However, the retained sequencing depth remained sufficient for downstream analysis, and DESeq2 did not remove any genes during low-count filtering.

For highly expressed genes, the impact of read removal is minimal because these genes still retain large numbers of mapped reads after preprocessing.

**Consistency across samples:**
The discard rates were relatively consistent across all six samples (42–49%). Consistent preprocessing across samples is important because major differences in sequencing depth between samples can introduce bias into downstream differential expression analysis. The similar discard rates observed here suggest that all samples contributed comparably to the final analysis.

---

### Q5. How is the quality of your data after trimming?

After trimming, the overall data quality improved or remained high across the FastQC metrics affected by preprocessing.

- **Per base sequence quality:** Quality scores remained high across most read positions, with slight improvement toward the ends of reads following removal of low-quality bases.

- **Adapter content:** Adapter contamination levels were reduced in the trimmed samples, indicating successful removal of most adapter-derived sequences.

- **Sequence length distribution:** Read lengths changed from uniform 100 bp reads to variable lengths ranging from approximately 36–100 bp after trimming. FastQC flags this as a warning because read lengths are no longer uniform, but this is an expected outcome of preprocessing.

- **GC content:** GC content distributions became slightly more consistent after trimming, likely due to removal of low-quality or adapter-associated sequence regions.

- **Overrepresented sequences:** Overrepresented sequence levels decreased in the trimmed datasets, particularly in the serum samples, indicating that some technical sequence artifacts had been removed while biologically abundant transcripts remained present.

- **Sequence duplication levels and per base sequence content:** These metrics remained flagged after trimming because they mainly reflect characteristics of RNA-seq library preparation and transcript abundance rather than sequencing quality issues.

Overall, the trimmed reads were of suitable quality for downstream BWA-MEM alignment, HTSeq read counting, and differential expression analysis.

---

### Q6. What quality threshold did you choose and why?

The following Trimmomatic parameters were used for preprocessing:

```bash
ILLUMINACLIP:adapters.fa:2:30:10
LEADING:3
TRAILING:3
SLIDINGWINDOW:4:15
MINLEN:36
```

**LEADING:3 and TRAILING:3**Remove bases from the start and end of reads if their quality score is below 3 (Phred score). This is a minimal threshold used to remove only clearly low-quality bases at read ends without aggressively trimming high-quality sequence.

**SLIDINGWINDOW:4:15**Scan reads with a sliding window of 4 bases and trim when the average quality drops below 15. A window size of 4 provides a balance between sensitivity and specificity. A quality threshold of 15 corresponds to an approximate error rate of 3%, allowing removal of poor-quality regions while retaining most usable sequence data.

**MINLEN:36**Discard reads shorter than 36 bp after trimming. Short reads are more difficult to map uniquely to the genome and may reduce alignment specificity. A minimum length threshold of 36 bp is commonly used for reliable short-read alignment.

---

## Genome and Metagenome Assembly

### Q7. What information can you get from the assembler reports?

Canu produces several informative output files during genome assembly:

**Assembly log files**show the progression through the main assembly stages, including read correction, trimming, and contig construction. The logs report the number of reads retained at different stages, assembly statistics, and any warnings or errors encountered during the process.

**efaecium.contigs.fasta**contains the final assembled contigs. The contig headers include metadata such as contig length, number of reads contributing to the contig, and assembly classification. For example:

```text
>tig00000001 len=2763566 reads=11718 class=contig suggestCircular=no
```

This information helps assess assembly size, read support, and possible circularity of contigs, which can be useful for identifying plasmids.

**efaecium.unassembled.fasta**contains reads that could not be incorporated into contigs, which may represent low-quality reads, chimeric reads, or regions with insufficient overlap.

**efaecium.contigs.layout.readToTig**provides information about how reads map to assembled contigs, allowing assessment of read distribution and assembly support.

For SPAdes assemblies, the assembly graph (`.gfa` file) can be visualized using Bandage to examine how contigs are connected. Complex branching structures in the graph may indicate repetitive genomic regions or unresolved assembly ambiguities.

---

### Q8. What intermediate steps generate informative output?

**Canu:**
- **Correction stage**produces corrected reads with improved accuracy by comparing overlapping reads. High correction rates indicate that the raw long-read data initially contained substantial sequencing errors.

- **Overlapping stage**identifies overlaps between reads and constructs an overlap graph showing how reads connect to each other during assembly.

- **Contig construction stage**generates assembled contigs from the overlap graph. The number and size of contigs provide insight into assembly continuity and repeat resolution.

**QUAST**provides assembly quality statistics such as N50, contig count, total assembly length, GC content, and assembly continuity. These metrics help evaluate overall assembly quality.

**BUSCO**evaluates genome completeness using conserved single-copy orthologs. The completeness score indicates how many expected bacterial genes are present in the assembly.

---

### Q9. How many contigs do you expect? How many do you obtain?

**Expected:** Based on the published E745 genome (Zhang et al., 2017), we expected approximately 1 chromosomal sequence and 6 plasmids, giving around 7 sequences in total. However, genome assemblers do not always produce the exact expected number of contigs because plasmids and repetitive regions can become fragmented during assembly.

**Obtained:**
- **Canu assembly:** 9 contigs
- **SPAdes hybrid assembly:** 17 contigs (≥1000 bp)

The Canu assembly likely contains one large chromosomal contig together with multiple plasmid-associated contigs. The slightly higher number of contigs compared with the published genome suggests that some plasmids may be fragmented into multiple contigs or that additional small mobile genetic elements were assembled separately.

The SPAdes assembly was more fragmented than the Canu assembly, likely due to differences in assembly algorithms and sequencing read characteristics.

---

### Q10. Do you expect the same result between different assemblers?

Noand our results confirm this. Different assemblers and sequencing technologies can produce substantially different assemblies.

**Canu (PacBio only):**
- 9 contigs
- N50 = 2,763,566 bp
- Largest contig = 2,763,566 bp
- The chromosome was assembled into a single large contig

**SPAdes (Nanopore + Illumina hybrid):**
- 17 contigs
- N50 = 390,024 bp
- Largest contig = 653,079 bp
- The assembly was more fragmented than the Canu assembly

### Why the assemblies differ

1. **Different input data:**
Canu used PacBio long reads, while SPAdes used a hybrid combination of Nanopore and Illumina reads. Long reads are better at spanning repetitive regions, which improves assembly continuity.

2. **Different assembly algorithms:**
Canu uses an overlap-layout-consensus approach optimized for long-read sequencing data. SPAdes primarily uses a de Bruijn graph approach, which is highly effective for short-read assembly but can become fragmented in repetitive regions.

3. **Different sequencing error profiles:**
PacBio and Nanopore reads have different sequencing error characteristics. Each assembler is optimized for the specific error profiles of its input data.

4. **Assembly continuity:**
The Canu assembly produced a much larger N50 and fewer contigs, indicating greater assembly continuity. The SPAdes assembly was more fragmented but still produced a similar total genome length.

5. **Total assembly length consistency:**
Despite differences in contiguity, both assemblies produced very similar total assembly lengths (~3.136 Mb), suggesting that both assemblies captured most of the genomic content.

---

### Q11. What are k-mers? What are the problems and benefits of small vs large k-mers?

A k-mer is a subsequence of length *k* derived from a DNA sequence. In de Bruijn graph assembly, sequencing reads are broken into overlapping k-mers that are used to construct the assembly graph. Genome assembly proceeds by identifying paths through the graph that are consistent with the sequencing data.

For SPAdes, a k-mer size of 77 was used.

**Small k-mers (e.g. k=21):**
- **Benefits:** Higher sensitivity because more reads contribute overlapping k-mers, which improves assembly in low-coverage regions.
- **Problems:** Short k-mers are more likely to occur repeatedly throughout the genome, increasing ambiguity in repetitive regions and potentially creating incorrect connections in the assembly graph.

**Large k-mers (e.g. k=127):**
- **Benefits:** Longer k-mers are more likely to be unique within the genome, improving repeat resolution and increasing assembly contiguity.
- **Problems:** Large k-mers require higher sequencing coverage and are more sensitive to sequencing errors. A single sequencing error can disrupt an entire k-mer and break graph connectivity, particularly in low-coverage regions.

**Why k=77 was chosen:**
A k-mer size of 77 is appropriate for 100 bp Illumina reads because k must be shorter than the read length. This value provides a balance between repeat resolution and assembly sensitivity and is commonly used for bacterial genome assembly with short-read data.

---

### Q12. What is the read correction step and what does it do?

Some assemblers, including Canu, perform a read correction step before genome assembly. This process uses overlaps between sequencing reads to identify and correct sequencing errors, based on the principle that true genomic sequence is consistently supported across multiple reads while sequencing errors occur randomly.

### How read correction works
1. Reads are aligned against each other to identify overlapping regions.
2. Bases at overlapping positions are compared across multiple reads.
3. Consensus bases supported by the majority of overlapping reads are retained, while probable sequencing errors are corrected.
4. Reads with insufficient overlap support or excessively high error rates may be excluded from downstream assembly.

### Importance for PacBio sequencing
PacBio long reads typically contain relatively high raw sequencing error rates, particularly involving insertions and deletions in homopolymer regions. Without correction, these errors could create false branches and ambiguities in the assembly graph, reducing assembly continuity and accuracy.

Read correction substantially reduces the effective error rate, allowing the assembler to identify reliable overlaps between reads and generate longer, more accurate contigs.

### Canu implementation
Canu performs read correction during its initial correction stage before trimming and assembly. Corrected reads are then passed to the subsequent trimming and contig construction stages. Assembly logs report how many reads are retained after correction and provide statistics describing the correction process.

---

## Assembly Evaluation

### Q13. How does your assembly compare with the reference assembly?

We compared our Canu assembly against the published *Enterococcus faecium* E745 genome from Zhang et al. (2017) and the reference genome GCF_009734005.1_ASM973400v2.

| Metric | Our Canu Assembly | Published E745 (Zhang 2017) |
|---|---|---|
| Chromosome length | 2,763,566 bp (largest contig) | 2,765,010 bp |
| Additional contigs | 8 contigs | 6 plasmids |
| Total length | 3,135,564 bp | ~3.0 Mb (chromosome + plasmids) |
| GC content | 37.79% | ~37.7% |
| Number of CDSs | 3,118 | 3,095 |

### Differences and possible explanations

1. **Chromosome length (2,763,566 vs 2,765,010 bp):**
The chromosome lengths differ by only 1,444 bp (~0.05%), indicating very high overall agreement between the assemblies. Minor differences can arise from sequencing coverage, assembly algorithms, repeat resolution, or small unresolved regions.

2. **Higher number of contigs in our assembly:**
Our assembly contained 9 total contigs, whereas the published genome reported 1 chromosome and 6 plasmids. Some plasmid sequences in our assembly may remain fragmented into multiple contigs due to unresolved repetitive regions or differences in assembly strategy.

3. **Differences in CDS predictions (3,118 vs 3,095):**
The small difference in predicted coding sequences is likely due to differences in annotation software versions, database updates, and gene prediction parameters. Newer annotation databases may identify additional small ORFs or annotate genes differently.

4. **Overall assembly similarity:**
The very similar genome size and GC content suggest that our assembly captured essentially the same genomic content as the published reference genome. The large chromosomal contig and high BUSCO completeness further support the high quality of the assembly.

---

### Q14. Do you think your assembly is better or worse than the public one?

Our assembly is slightly less complete than the published assembly in terms of contig resolution, particularly for plasmid sequences, but comparable in chromosomal assembly quality.

### Where our assembly is comparable
- The main chromosomal contig (2,763,566 bp) closely matches the published chromosome length, differing by only ~0.05%.
- BUSCO completeness was very high (98.4%) with 0 missing BUSCO genes, indicating that the gene space is nearly complete.
- GC content and predicted CDS counts were highly consistent with the published genome.
- The assembly contained no ambiguous bases (N's).

### Where the published assembly is better
- The published genome was fully resolved into one chromosome and six complete plasmids.
- Our assembly contained 9 contigs, suggesting that some plasmid sequences may remain fragmented.
- The published assembly likely benefited from additional assembly refinement and gap-resolution strategies that were not included in our workflow.

### Why our assembly is still suitable for this project
The primary purpose of our assembly was to provide a reference genome for RNA-seq mapping and differential expression analysis. For this purpose, the chromosomal assembly quality is most important, and our assembly captured the chromosome with very high continuity and completeness. Although plasmid fragmentation may affect detailed structural genomic analysis, it is unlikely to substantially affect the transcriptomic analyses performed in this project.

---

## Annotation

### Q15. What types of features are detected and which would you trust more?

Prokka detected the following feature types:

| Feature | Count | Trust Level |
|---|---|---|
| CDS (coding sequences) | 3,118 | Medium-High |
| tRNA | 70 | High |
| tmRNA | 1 | High |

### tRNA and tmRNAmost trusted
tRNA genes have highly conserved sequence and secondary structure features that can be accurately detected using specialised tools such as tRNAscan-SE and Aragorn. False positives are relatively rare, and the detection of 70 tRNAs is consistent with typical bacterial genomes.

tmRNA genes are also highly conserved and are generally predicted reliably.

### CDS predictionsmoderately trusted
Prokka uses Prodigal for CDS prediction, which is optimized for bacterial genomes and performs well for genes with strong coding signals and known homologs.

Predicted genes with strong similarity to well-characterised proteins are generally highly reliable. However, some CDS predictions are less certain:

- Genes annotated as "hypothetical proteins" lack functional characterization, even if the coding region itself is likely real.
- Very short predicted ORFs are more likely to represent false positives.
- Genes located in repetitive or poorly assembled regions may be fragmented or incorrectly predicted.

### rRNA genes
rRNA genes were not prominently represented in the reported annotation summary. Ribosomal RNA operons can sometimes be difficult to assemble completely because they contain highly repetitive sequences, which may lead to fragmentation or collapse during assembly.
---

### Q16. How can you evaluate the quality of the functional annotation?

Several approaches can be used to assess annotation quality:

1. **EggNOG annotation coverage:**
A high proportion of proteins received EggNOG functional annotations, indicating that most predicted proteins have similarity to known protein families and conserved orthologs.

2. **Percentage of hypothetical proteins:**
A substantial proportion of genes were annotated as "hypothetical proteins." This is common in bacterial genomes, particularly in accessory genomic regions and plasmids that contain poorly characterized genes.

3. **Consistency with known biological pathways:**
Annotation quality can be evaluated by checking whether expected metabolic pathways are represented consistently. For example, multiple pyrimidine biosynthesis genes (pyrDB, pyrK_1, pyrK_2, pyrC, pyrB, pyrR) were identified, supporting the biological consistency of the annotation.

4. **KEGG pathway completeness:**
KEGG Mapper can be used to evaluate whether annotated genes populate expected metabolic pathways. Missing pathway components may indicate incomplete annotation or genuinely absent genes.

5. **Comparison with published annotations:**
Our annotation identified 3,118 CDSs compared with 3,095 CDSs reported in the published genome. The small difference (~0.7%) suggests strong overall agreement between the two annotations despite differences in software versions and reference databases.

---

### Q17. How many features are detected? Do they match the authors?

| Feature | Our Prokka Annotation | Zhang et al. (2017) | Difference |
|---|---|---|---|
| Total assembly length | 3,135,564 bp | ~3.0 Mb | Similar |
| CDS | 3,118 | 3,095 | +23 (+0.7%) |
| tRNA | 70 | Not reported separately | Consistent with bacterial genomes |
| tmRNA | 1 | Not reported separately | Consistent |

The difference of 23 CDS predictions is relatively small and suggests strong overall agreement between our annotation and the published genome. Minor differences are expected because annotation results depend on:
- software versions,
- reference databases,
- prediction parameters,
- and assembly structure.

The slightly higher CDS count in our annotation may reflect updated Prokka databases or additional small ORFs predicted in plasmid-associated contigs.

---

### Q18. How many genes are annotated as hypothetical protein? Why? How would you address it?

Among the significantly differentially expressed genes, a substantial proportion were annotated as hypothetical proteins.

### Why so many hypothetical proteins are present

1. **Accessory genome content:**
*Enterococcus faecium* contains a large accessory genome, including plasmid-associated genes and mobile genetic elements. Many of these genes are poorly characterized and lack experimentally validated functions.

2. **Limited database representation:**
Functional annotation depends on similarity to previously characterized proteins in reference databases. Genes without strong homologs are classified as hypothetical proteins, even if they are genuine coding sequences.

3. **Potential novel genes:**
Some hypothetical proteins may represent lineage-specific or rapidly evolving genes that are not yet well represented in public databases.

### Approaches to improve annotation

- **HHpred:** Detects distant homologs using profile-profile comparisons and can identify structural similarities not detectable by standard BLAST searches.

- **InterProScan:** Identifies conserved protein domains using databases such as Pfam and SUPERFAMILY, even when full-sequence similarity is weak.

- **BLAST against larger databases:** Searching against broader databases such as NCBI nr may identify homologs absent from smaller annotation databases.

- **Protein structure prediction:** Structural prediction approaches such as AlphaFold may provide functional clues by comparing predicted protein structures with known proteins.

---

## Mapping

### Q19. What percentage of your reads map back to your contigs? Why?

Read mapping was successful, as confirmed by alignment and coverage analysis against the assembled contigs. For bacterial RNA-seq datasets aligned against a high-quality reference genome, mapping rates are typically expected to be high.

Some reads may fail to map for several reasons:
- residual rRNA-derived reads remaining after rRNA depletion,
- very short reads remaining after trimming,
- sequencing errors,
- reads spanning unresolved assembly boundaries,
- or transcripts originating from poorly assembled plasmid regions.

The absence of strong outlier behaviour during downstream DESeq2 analysis suggests that the mapping quality and consistency across samples were sufficient for reliable differential expression analysis.

---

### Q20. What do you interpret from read coverage differences across the genome?

Differences in read coverage across the genome primarily reflect differences in gene expression levels. Highly expressed genes accumulate many aligned reads at their genomic locations, while genes with low or no expression show reduced coverage.

The distribution of read coverage is highly uneven because gene expression levels vary substantially between genes and conditions.

Examples from our data include:
- highly expressed ribosomal and stress-response genes showing very high coverage,
- and condition-specific genes displaying major differences between BHI and serum conditions.

Coverage differences between conditions directly reflect differential gene expression. Genes that show substantially higher coverage in one condition compared with another are identified as differentially expressed during DESeq2 analysis.

Regions with consistently low or absent coverage across all samples may represent genes that are not expressed under the tested conditions or regions that are difficult to assemble or annotate accurately.

---

### Q21. Do you see big differences between replicates?

No major differences were observed between replicates, indicating good overall consistency within each condition.

1. **Consistent DESeq2 results:**
The differential expression analysis did not indicate strong outlier behaviour, suggesting that replicate variability was relatively low.

2. **Similar sequencing depth across samples:**
Total read counts were reasonably consistent between samples, indicating comparable library sizes before normalization.

3. **Low standard errors for major DEGs:**
Many highly significant differentially expressed genes showed relatively small log fold change standard errors (lfcSE), indicating stable fold-change estimates across replicates.

Some variability between replicates is expected because biological replicates capture natural biological variation between independent cultures and sample preparations. Moderate variation is therefore normal and necessary for accurate dispersion estimation during DESeq2 analysis.
---

## Read Counting

### Q22. Distribution of counts per gene. Are most genes expressed?

**Total counts:** 59,344,871 reads across 3,011 genes and 6 samples.

### Distribution of counts
The count distribution was highly right-skewed, which is typical for RNA-seq datasets. A relatively small number of genes showed extremely high read counts, while many genes had low to moderate expression levels.

Examples from the DESeq2 results included highly expressed ribosomal and stress-response genes with very large baseMean values, whereas many other genes showed substantially lower expression levels.

### Are most genes expressed?
Yes. Approximately 3,011 genes out of 3,118 predicted CDSs showed detectable read counts, indicating that most annotated genes were expressed under at least one of the tested conditions.

### Low-count filtering
DESeq2 applies independent filtering to reduce noise from genes with extremely low counts. In our analysis, no genes were removed during low-count filtering, suggesting that the sequencing depth was sufficient for downstream statistical analysis.

---

## Expression Analyses

## Expression Analyses

### Q23. If your results differ from the published article, why?

Our analysis identified a higher proportion of differentially expressed genes than reported in the original paper. Several methodological differences may explain this discrepancy.

1. **Different analysis tools:**
The original study used Rockhopper, a bacterial RNA-seq analysis tool optimized for prokaryotic transcriptomes and operon structures. Our workflow used BWA-MEM, HTSeq, and DESeq2, which use different alignment, counting, normalization, and statistical approaches.

2. **Different statistical thresholds:**
The original paper used more stringent significance criteria (q < 0.001 and fold change > 2), whereas our analysis used padj < 0.1 and |log2FC| > 1. The less stringent thresholds used in our analysis likely increased the number of genes identified as significantly differentially expressed.

3. **Strand-specificity differences:**
The original study used strand-specific RNA-seq analysis, whereas HTSeq counting in our workflow used the `-s no` option. Non-strand-specific counting can slightly affect quantification of genes located close together on opposite strands.

4. **Reference genome differences:**
The original study mapped reads to a fully resolved reference genome, whereas our analysis used our own Canu assembly, which differed slightly in plasmid structure and contig organization.

Despite these methodological differences, both analyses identified similar major biological responses, including changes in nucleotide biosynthesis and glucose-associated pathways during serum growth.

---

### Q24. How do the different samples and replicates cluster together?

The samples would be expected to cluster primarily according to growth condition (BHI vs serum) rather than by replicate number. This can be visualized using a PCA (Principal Component Analysis) plot.

```r
vsd <- vst(dds, blind=FALSE)
plotPCA(vsd, intgroup="condition")
```

In a well-separated RNA-seq dataset, the first principal component (PC1) would typically separate the two experimental conditions because differential gene expression between conditions represents the major source of variation in the dataset.

Biological replicates within the same condition would be expected to cluster closely together, with smaller differences reflecting normal biological variability between replicate cultures and sample preparations.

The overall consistency of the DESeq2 results and the absence of strong sample outliers suggest that the replicates behaved consistently across conditions.
---

### Q25. How did you sort your differential expression results? Why?

The differential expression results were sorted by **log2FoldChange** to identify genes showing the strongest expression differences between serum and BHI conditions.

This sorting approach was chosen for several reasons:

1. **Biological relevance:**
Genes with the largest fold changes are often the most strongly affected by the environmental shift and may therefore play important biological roles in adaptation to serum conditions.

2. **Effect size versus statistical significance:**
Sorting only by adjusted p-value can prioritize highly expressed genes with relatively small expression changes because large read counts increase statistical power. Sorting by log2FoldChange highlights genes with the strongest transcriptional responses.

3. **Consistency with biological interpretation:**
The original study also focused on strongly upregulated metabolic pathways and nutrient acquisition systems associated with serum adaptation.

Results can also be sorted by adjusted p-value to identify the most statistically robust differential expression signals, providing a complementary perspective.
---

### Q26. Do you need a normalisation step? What would you normalise against? Does DESeq2 do it?

Yes, normalization is essential in RNA-seq analysis because raw read counts cannot be directly compared between samples.

### Why normalization is necessary
Several technical factors can influence raw count values:

1. **Library size differences:**
Samples may contain different total numbers of sequencing reads, making direct comparison of raw counts misleading.

2. **Sequencing depth variation:**
Differences in sequencing depth affect the number of reads detected for each gene across samples.

3. **Composition bias:**
A small number of highly expressed genes can disproportionately influence total read counts and distort simple normalization approaches.

### DESeq2 normalization
DESeq2 performs normalization automatically using the **median-of-ratios method**:

1. The geometric mean of counts for each gene is calculated across samples.
2. For each sample, counts are divided by the geometric mean to generate ratios.
3. The median of these ratios is used as the sample’s size factor.
4. Raw counts are normalized by dividing by the corresponding size factor.

This approach is robust to highly expressed outlier genes and avoids biases associated with simple total-count normalization methods.

Normalized counts can be extracted using:

```r
counts(dds, normalized=TRUE)
```

DESeq2 also estimates gene-wise dispersion values, which model the relationship between expression level and variance across replicates.
---

### Q27. What would you do to increase the statistical power of your expression analysis?

Several approaches can increase statistical power in RNA-seq differential expression analysis:

1. **Increase the number of biological replicates:**
Increasing the number of independent biological replicates improves estimation of biological variability and dispersion, which increases the ability to detect true differential expression while reducing false negatives.

2. **Increase sequencing depth:**
Higher sequencing depth improves detection of lowly expressed genes by increasing read counts and reducing sampling noise.

3. **Use strand-specific counting:**
Using strand-specific RNA-seq analysis can reduce ambiguous read assignment for overlapping genes located on opposite strands, improving quantification accuracy.

4. **Filter extremely low-count genes:**
Removing genes with extremely low counts reduces statistical noise and decreases the multiple-testing burden during differential expression analysis.

5. **Optimize independent filtering:**
DESeq2 applies independent filtering automatically to maximize the number of statistically significant genes detected at a given false discovery rate threshold.

6. **Apply fold-change shrinkage:**
Methods such as `lfcShrink()` can stabilize fold-change estimates for genes with low counts or high variability, improving ranking and interpretation of differential expression results.

---

# GRADE 5 QUESTIONS

---

## Extra Analysis 1Genome Assembly with Nanopore and Illumina reads (SPAdes)

### G5-Q1. Which assembly is more suitable for downstream analyses? Why?

The **Canu PacBio assembly** is more suitable for downstream analyses in this project, for the following reasons:

1. **Superior contiguity:** Canu achieves N50 = 2,763,566 bpessentially the entire chromosome in one contig. SPAdes achieves N50 = 390,024 bp requiring 3 contigs to cover 50% of the genome. For RNA-seq mapping, a more contiguous reference means fewer reads fall at contig boundaries and fail to map.

2. **Better for annotation:** Prokka performs more accurately on fewer, longer contigs. With 9 contigs vs 17, there are fewer edge effects where gene predictions are cut off at contig boundaries.

3. **Consistent with paper:** The original paper used a PacBio-based assembly (Celera Assembler, the predecessor to Canu), making our Canu assembly more directly comparable to the published reference.

4. **BUSCO validation:** Our BUSCO analysis was performed on the Canu assembly (98.4% complete, 0 missing), confirming its biological completeness.

The SPAdes assembly is valuable as an independent validationits consistent total length (~3.136 Mb) and GC content (37.70%) with the Canu assembly confirms both represent the same genome, increasing confidence in the Canu assembly's accuracy.

---

### G5-Q2. What is the size of the largest contig of each assembly?

| Assembly | Largest Contig | Identity |
|---|---|---|
| Canu (PacBio) | **2,763,566 bp** | Main chromosome (tig00000001) |
| SPAdes (Nanopore + Illumina) | **653,079 bp** | NODE_1 (chromosomal fragment) |

The Canu largest contig is 4.2× larger than the SPAdes largest contig, directly reflecting the advantage of PacBio long reads for spanning repetitive regions that break SPAdes contigs.

---

### G5-Q3. Which assembly do you think is more accurate?

The **Canu assembly is more structurally accurate** (contiguity, repeat resolution) while the **SPAdes assembly may be more accurate at the base level** in some regions.

**Canu structural accuracy:**
- Single-contig chromosome spanning the full 2.76 Mb confirms correct traversal of all repetitive regions
- BUSCO 98.4% with 0 missing confirms biologically correct sequence
- Consistent with published E745 chromosome length (2,765,010 bpdifference of only 1,444 bp)

**SPAdes base accuracy advantage:**
- SPAdes hybrid uses Illumina short reads (>99.9% per base accuracy) to resolve sequence in its assembly graph, meaning the individual base calls in SPAdes contigs may have fewer errors in homopolymer regions
- Canu's PacBio assembly retains some homopolymer errors that ideally would be corrected by Pilon polishing

**Overall:** For this project's purposes (RNA-seq reference genome), the Canu assembly is the more appropriate choice because structural completeness (no contig breaks across genes) outweighs potential minor base-level errors in non-coding regions.

---

### G5-Q4. Compare total assembly length to known/expected genome size.

| Assembly | Total Length | Expected (published) | Difference |
|---|---|---|---|
| Canu | 3,135,564 bp | ~3.0 Mb (chr + 6 plasmids) | +135 kb |
| SPAdes | 3,136,237 bp | ~3.0 Mb | +136 kb |
| Published chromosome only | 2,765,010 bp | 2,765,010 bp ||

Both assemblies are ~135–136 kb longer than expected when considering the published chromosome alone. This difference is accounted for by plasmid contentthe published genome reports 6 plasmids (9.3–223.7 kbp), and our assemblies capture these plasmid sequences distributed across the additional contigs. The near-identical total lengths between Canu (3,135,564) and SPAdes (3,136,237)a difference of only 673 bp (0.02%)provides strong mutual validation that both assemblies have captured the same complete genomic content.

---

## Extra Analysis 2Assembly Evaluation Extra Methods (BUSCO and MUMmerplot)

### G5-Q1. Which BUSCO dataset did you use and why?

We used the **bacteria_odb10** lineage dataset (created 2024-01-08, containing 124 single-copy orthologs from 4,085 bacterial genomes).

**Why bacteria_odb10:**
*Enterococcus faecium* is a member of the phylum Firmicutes, class Bacilli. A more specific lineage dataset (e.g. lactobacillales_odb10 or firmicutes_odb10) would provide higher resolutionmore ortholog markers specific to the *E. faecium* lineage and therefore a more sensitive completeness assessment. However, bacteria_odb10 was selected because:

1. It is the broadest bacterial dataset and is appropriate when there is uncertainty about which specific lineage dataset best represents the organism
2. It provides a standardised, widely comparable completeness metric used across diverse bacterial studies
3. With 98.4% completeness and 0 missing genes even at the broad bacteria_odb10 level, the assembly is clearly completea lineage-specific dataset would not change this conclusion

For a more detailed analysis, running BUSCO with firmicutes_odb10 or lactobacillales_odb10 would provide additional sensitivity.

---

### G5-Q2. Identify one BUSCO gene marked as "Fragmented". Why was it marked as fragmented?

BUSCO reported 2 fragmented genes out of 124 total. A gene is marked as fragmented when a BUSCO ortholog is found in the assembly but the alignment covers less than the expected full length of the genetypically less than 95% of the BUSCO model length.

**Why fragmentation occurs:**
1. **Assembly break at gene boundary:** If a contig ends in the middle of a gene (at a repeat or low-coverage region), the gene sequence is split across two contigs and neither contig contains the full gene
2. **Partial deletion:** A genuine deletion of part of the gene in this specific strain compared to the BUSCO reference model
3. **Sequencing/assembly error:** A local assembly error (e.g. collapsed repeat) that truncates the predicted gene

In our Canu assembly with only 9 contigs and 0% gaps, assembly breaks are unlikely. The 2 fragmented BUSCOs more likely represent either genuine partial gene sequences specific to E745 or minor local assembly errors in low-complexity regions.

---

### G5-Q3. Identify one BUSCO gene marked as "Multi-copy". How many copies and what is its function?

BUSCO reported 2 complete duplicated (multi-copy) BUSCOs. These are genes expected to be present in single copy in most bacteria but found in 2 copies in our assembly.

**Likely explanation:**
In *E. faecium* E745, which carries 6 plasmids, duplicated BUSCOs most likely represent chromosomal genes that have a second copy on one of the plasmids. This is biologically plausible and has been reported in other *E. faecium* strainsmobile genetic elements on plasmids can capture chromosomal gene copies, and the resulting gene duplication would appear as a multi-copy BUSCO.

The function of these duplicated genes is consistent with essential bacterial functionsBUSCO orthologs represent core housekeeping genes (information processing, cell division, metabolism). Finding 2 copies of 2 genes (1.6%) in a multi-plasmid strain is expected and does not indicate an assembly error.

---

### G5-Q4. How did you filter the alignments for your synteny plot?

The MUMmerplot was generated using default nucmer parameters followed by mummerplot visualisation:

```bash
nucmer reference.fasta efaecium.contigs.fasta -p comparison
mummerplot --png comparison.delta \
 -R reference.fasta \
 -Q efaecium.contigs.fasta
```

The `-R` and `-Q` flags are used when comparing multi-contig assembliesthey tell MUMmerplot to use the reference and query FASTA files directly so that contig names and sizes are correctly represented on the axes, making the dot-plot readable.

The nucmer default filtering retains only alignments that are part of the longest increasing subsequence (LIS)this removes spurious short alignments in highly repetitive regions that would create noise in the dot-plot, while retaining genuine syntenic blocks. This is equivalent to filtering for maximal unique matches (MUMs).

---

### G5-Q5. What types of rearrangements can you see in your synteny plot?

The MUMmerplot dot-plot comparing our E745 assembly to the reference genome GCF_009734005.1 revealed:

1. **Strong diagonal synteny across the main chromosomal region**the dominant feature is a near-continuous diagonal line representing the conserved chromosomal backbone, confirming extensive synteny between E745 and the reference strain.

2. **Off-diagonal signals in the plasmid regions**signals that deviate from the main diagonal represent plasmid sequences that are present in our assembly but map to different positions in the reference, consistent with the known structural diversity of *E. faecium* plasmids.

3. **Minor inversions**small off-diagonal segments (horizontal or vertical lines) indicate small chromosomal inversions between the two strains. These are common in hospital-adapted *E. faecium* strains and reflect the genomic plasticity of the clade A1 lineage (Gorrie et al., 2017).

4. **No large-scale rearrangements**the absence of major block translocations confirms the two strains share the same fundamental chromosomal organisation, consistent with their close phylogenetic relationship.
