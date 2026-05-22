# Results and Discussion

## Overview

This page presents the results of all computational analyses performed on *Enterococcus faecium* E745, followed by a discussion of their biological significance, comparison with the original paper (Zhang et al., 2017), and an honest assessment of the limitations encountered throughout the project.

---

## 1. Genome Assembly Results

### 1.1 Canu Assembly (PacBioPrimary)

The primary genome assembly was performed using Canu with PacBio long reads. The assembly produced 9 contigs with a total length of 3,135,564 bp and a GC content of 37.79%.

| Metric | Value |
|---|---|
| Number of contigs | 9 |
| Total length | 3,135,564 bp |
| Largest contig | 2,763,566 bp |
| N50 | 2,763,566 bp |
| N90 | 216,000 bp |
| GC content | 37.79% |
| N's per 100 kbp | 0.00 |
| L50 | 1 |

The largest contig (2,763,566 bp) represents the main chromosome, assembled from 11,718 PacBio reads. The remaining 8 contigs represent plasmid sequences, consistent with the paper's finding of 6 plasmids in *E. faecium* E745. The L50 of 1 confirms that a single contig spans more than 50% of the entire genomea hallmark of high-quality long-read assembly.

### 1.2 SPAdes Assembly (Nanopore + IlluminaExtra Analysis)

An assembly was performed using SPAdes combining Nanopore long reads and Illumina short reads.

| Metric | Value |
|---|---|
| Number of contigs (≥1000 bp) | 17 |
| Total length | 3,136,237 bp |
| Largest contig | 653,079 bp |
| N50 | 390,024 bp |
| N90 | 140,155 bp |
| GC content | 37.70% |
| N's per 100 kbp | 0.00 |
| L50 | 3 |

### 1.3 Assembly Comparison and Discussion

Both assemblies produce highly consistent total genome lengths (~3.136 Mb) and GC content (~37.7%), confirming they represent the same genome assembled to different levels of contiguity. The Canu assembly is substantially more contiguous N50 of 2.76 Mb vs 390 kb for SPAdes because PacBio reads of several kilobases can span most repetitive regions in a single read, while hybrid assembly still depends partly on the shorter Illumina reads which cannot independently resolve long repeats.

The total assembly length of ~3.135 Mb is slightly larger than the published E745 chromosome length of 2,765,010 bp reported in Zhang et al. (2017). This difference reflects the inclusion of plasmid sequences in our assembly contigs, which together account for the additional ~370 kb. This is consistent with the paper's finding of 6 plasmids ranging from 9.3 kbp to 223.7 kbp.

---

## 2. Assembly Evaluation Results

### 2.1 BUSCO Completeness

| Metric | Value |
|---|---|
| Complete BUSCOs | 122/124 (98.4%) |
| Complete single-copy | 120 (96.8%) |
| Complete duplicated | 2 (1.6%) |
| Fragmented | 2 (1.6%) |
| Missing | 0 (0.0%) |
| Lineage dataset | bacteria_odb10 |
| BUSCO version | 5.8.2 |

A BUSCO completeness score of 98.4% with 0 missing genes confirms the assembly captures essentially the entire gene content of *E. faecium* E745. The 2 duplicated BUSCOs likely reflect plasmid-borne copies of chromosomal genes, which is biologically plausible given the multi-plasmid nature of this strain. The 2 fragmented BUSCOs represent a negligible proportion that does not affect downstream analyses.

### 2.2 MUMmerplot Synteny

The MUMmerplot dot-plot comparison against the reference genome GCF_009734005.1_ASM973400v2 revealed strong diagonal synteny across the main chromosomal region, confirming the assembled genome shares the same overall genomic organisation as the reference. Several off-diagonal signals corresponding to plasmid sequences and minor structural rearrangements were also observed, consistent with the known genomic plasticity of hospital-adapted clade A1 *E. faecium* strains (Gorrie et al., 2017).

---

## 3. Genome Annotation Results

### 3.1 Prokka Structural Annotation

| Feature | Count |
|---|---|
| Contigs | 9 |
| Total bases | 3,135,564 bp |
| CDS | 3,118 |
| tRNA | 70 |
| tmRNA | 1 |

The 3,118 coding sequences identified by Prokka is consistent with the paper's reported 3,095 CDSs, with the small difference attributable to updates in the Prokka reference databases between the paper's publication in 2017 and our analysis in 2026.

### 3.2 EggNOG-mapper Functional Annotation

| Metric | Value |
|---|---|
| Total proteins submitted | 3,118 |
| Total proteins annotated | 2,994 (96.0%) |
| EggNOG-mapper version | 2.1.13 |

EggNOG-mapper successfully assigned functional annotations to 96% of predicted proteins, including COG categories, GO terms, and KEGG pathway assignments. The 4% of unannotated proteins represent likely hypothetical proteins with no homology to any characterised protein familya common feature of bacterial genomes, particularly for plasmid-encoded genes.

---

## 4. RNA-seq Quality Control Results

### 4.1 Basic Statistics

| Sample | Condition | Raw Reads | Trimmed Reads | Retention | %GC (raw) | %GC (trimmed) |
|---|---|---|---|---|---|---|
| ERR1797972 | BHI rep 1 | 27,078,884 | 13,896,690 | 51% | 43% | 41% |
| ERR1797973 | BHI rep 2 | 23,953,340 | 13,831,750 | 58% | 42% | 41% |
| ERR1797974 | BHI rep 3 | 23,240,177 | 12,544,127 | 54% | 43% | 41% |
| ERR1797969 | Serum rep 1 | 25,937,368 | 13,206,103 | 51% | 45% | 43% |
| ERR1797970 | Serum rep 2 | 26,634,380 | 14,843,614 | 56% | 44% | 42% |
| ERR1797971 | Serum rep 3 | 27,609,615 | 14,186,338 | 51% | 45% | 43% |

Zero reads were flagged as poor quality across all samples before or after trimming, confirming high sequencing quality throughout.

### 4.2 FastQC FlagsObserved and Explained

| Module | BHI samples | Serum samples | Cause | Impact |
|---|---|---|---|---|
| Sequence duplication levels | ❌ FAIL | ❌ FAIL | High expression of specific genes | Noneexpected in RNA-seq |
| Overrepresented sequences | ⚠️/❌ | ❌ FAIL | Massively expressed transcripts | Nonebiological signal |
| Per base sequence content | ⚠️ WARNING | ⚠️ WARNING | Random hexamer priming bias | None |
| Per sequence GC content | ⚠️ WARNING | ⚠️ WARNING | Non-uniform transcript sampling | None |
| Per tile sequence quality | ⚠️ WARNING | ⚠️ WARNING | Minor flow cell variation | Negligible |
| Sequence length distribution | ⚠️ (trimmed only) | ⚠️ (trimmed only) | Variable length after trimming | None |
| Adapter content | ✅ PASS | ✅ PASS |||

A notable biological observation was the higher level of overrepresented sequences in serum samples (5.3–6.1%) compared to BHI samples (0.6–0.8%). All overrepresented sequences returned "No Hit"they are not adapter contamination but real biological transcripts consistently present across all three serum replicates. This elevated overrepresentation is itself a biological signal, consistent with the extreme upregulation of specific gene clusters in serum identified in the differential expression analysis below.

## FastQC Report Legend

- ✅ **PASS** — The quality metric is within the expected range and does not indicate a significant problem.

- ⚠️ **WARNING** — The metric deviates slightly from the expected range. This may reflect biological characteristics of the dataset or minor technical biases, but it does not necessarily indicate poor-quality data.

- ❌ **FAIL** — The metric strongly deviates from FastQC expectations. In RNA-seq datasets, some FAIL results (such as high duplication levels or overrepresented sequences) can still be biologically normal and do not always indicate technical problems.

---

## 5. Differential Expression Results

### 5.1 DESeq2 Summary

| Metric | Value |
|---|---|
| Total genes analysed | 3,011 |
| Total counts across all samples | 59,344,871 |
| Upregulated in serum (padj < 0.1, \|log2FC\| > 1) | 1,203 (40%) |
| Downregulated in serum (padj < 0.1, \|log2FC\| > 1) | 1,186 (39%) |
| Total differentially expressed | 2,389 (79%) |
| Outliers | 0 |
| Low count genes | 0 |

### 5.2 Top Upregulated Genes in Serum

| Gene | Product | log2FC | padj | Biological Relevance |
|---|---|---|---|---|
| pbuO | Guanine/hypoxanthine permease | +4.31 | <0.001 | Purine salvage from environment |
| glcU_1 | Glucose uptake protein GlcU | +3.14 | <0.001 | Primary glucose import in serum |
| gdhIV | Glucose 1-dehydrogenase 4 | +2.61 | <0.001 | Glucose metabolism in serum |
| pyrK_2 | Dihydroorotate dehydrogenase | +1.76 | <0.001 | Pyrimidine biosynthesis |
| pyrR | Pyrimidine operon regulator | +1.70 | <0.001 | Regulates pyr operon |
| pyrC | Dihydroorotase | +1.66 | <0.001 | Pyrimidine biosynthesis |
| pyrB | Aspartate carbamoyltransferase | +1.53 | <0.001 | Pyrimidine biosynthesis |
| pyrK_1 | Dihydroorotate dehydrogenase | +1.38 | <0.001 | Pyrimidine biosynthesis |
| pyrDB | Pyruvate dehydrogenase | +1.35 | <0.001 | Pyrimidine biosynthesis |

### 5.3 Top Downregulated Genes in Serum

| Gene | Product | log2FC | padj | Biological Relevance |
|---|---|---|---|---|
| fruA_1 | PTS fructose-specific EIIABC | -5.49 | <0.001 | Fructose absent in serum |
| nupC | Nucleoside permease | -3.08 | <0.001 | Low external nucleosides in serum |

---

# 6. Discussion

## 6.1 Biological Interpretation

Growth in human serum triggered a major transcriptional reprogramming in *E. faecium* E745, with 79% of all expressed genes showing significant differential expression between serum and BHI conditions. This large-scale transcriptional shift reflects the profound metabolic challenge posed by the bloodstream environmenta nutrient-poor setting fundamentally different from the nutrient-rich gut or laboratory medium from which the bacterium originates (Gorrie et al., 2017).

**Purine and pyrimidine biosynthesis activation:**
A major upregulated signal in serum was the activation of nucleotide biosynthesis pathways. Zhang et al. (2017) reported that a gene cluster with a role in purine biosynthesis was among the most upregulated in *E. faecium* E745 upon serum growth. Consistently with this, our results show that pbuO (guanine/hypoxanthine permease, log2FC = +4.31)a purine acquisition genewas the most strongly upregulated single gene in our dataset, indicating the bacterium is actively attempting to scavenge purines from the serum environment.

In parallel, our analysis revealed the coordinated upregulation of six pyrimidine biosynthesis (*pyr*) genes: pyrDB (+1.35), pyrK_1 (+1.38), pyrB (+1.53), pyrC (+1.66), pyrR (+1.70), and pyrK_2 (+1.76). This pathway produces pyrimidines (cytosine, thymine, uracil) de novo from simple precursorsessential when free pyrimidines are unavailable in the environment. Human serum contains negligible free nucleotides, meaning *E. faecium* cannot rely on environmental uptake and must synthesise them internally. The upregulation of the *pyr* operon is directly consistent with the Tn-seq findings of Zhang et al. (2017), who identified pyrK_2 and pyrF as essential fitness determinants for growth in serum. Together, these findings indicate that both purine scavenging and pyrimidine de novo synthesis are simultaneously activated as complementary strategies to meet nucleotide demands in the nutrient-poor bloodstream.

**Glucose acquisition:**
The strong upregulation of glcU_1 (glucose uptake protein, log2FC = +3.14) and gdhIV (glucose 1-dehydrogenase, log2FC = +2.61) indicates that glucose is the primary carbon and energy source available in serum and the bacterium prioritises its import and metabolism. This is consistent with the paper's finding that the phosphotransferase system subunit manY_2another glucose uptake componentis essential for serum growth (Zhang et al., 2017).

**Nutrient uptake shutdown:**
The most strongly downregulated gene was fruA_1 (PTS fructose-specific EIIABC, log2FC = -5.49), which encodes the primary fructose import system. Fructose is abundant in the gut and laboratory medium but essentially absent in human serum, making this transporter unnecessary in the bloodstream. Its strong downregulation illustrates a deliberate metabolic remodellingthe bacterium conserves energy by shutting down transport systems for nutrients that are unavailable. Similarly, nupC (nucleoside permease, log2FC = -3.08) was strongly downregulated, which may initially appear counterintuitive given the nucleotide scarcity in serum. However, this likely reflects a shift toward de novo synthesis as the primary strategy, since environmental nucleoside concentrations in serum are too low to sustain growth through import alone.

**Overall:**
Together, these findings support the conclusion that the commensal-to-bloodstream pathogen transition in *E. faecium* requires a fundamental shift in metabolic strategyfrom nutrient acquisition in the nutrient-rich gut to active nucleotide synthesis and selective carbon source exploitation in the nutrient-poor bloodstream. This metabolic plasticity is a defining characteristic of the hospital-adapted clade A1 lineage to which E745 belongs (Gorrie et al., 2017).

---

## 6.2 Comparison With Zhang et al. (2017)

Our results are broadly consistent with the findings reported in the paper. Zhang et al. (2017) reported that 27.8% of genes were differentially expressed between BHI and serum conditions, whereas our analysis identified 79% of expressed genes as significantly differentially expressed. This higher proportion is likely due to the less stringent statistical threshold used in our analysis (padj < 0.1 and |log2FC| > 1) compared with the stricter criteria applied in the paper (q < 0.001 and fold change > 2).

Despite these differences, the main biological conclusions are highly consistent. Both analyses identify nucleotide biosynthesis and glucose uptake as major transcriptional adaptations required for survival in human serum. The paper highlighted pyrimidine biosynthesis genes such as pyrK_2 and pyrF, together with purine biosynthesis genes including purD and purH, as important fitness determinants during serum growth. Similarly, our analysis identified strong upregulation of pyrimidine biosynthesis genes including pyrDB, pyrB, pyrC, pyrR, pyrK_1, and pyrK_2, as well as the purine acquisition gene pbuO, which was the most highly upregulated gene in our dataset.

The strong upregulation of glucose-associated genes such as glcU_1 and gdhIV in our results is also consistent with the findings of Zhang et al. (2017), who identified the glucose phosphotransferase system component manY_2 as essential for growth in serum. Although some genes identified in the paper, such as purD and purH, were not among our highest-ranked genes, these differences are likely explained by variations in analysis pipelines and statistical frameworks rather than biological disagreement. The original study used Rockhopper, whereas our workflow used BWA-MEM, HTSeq, and DESeq2 following the standard workflow used during the course.

---

# 7. Limitations

## 7.1 No Genome Polishing Step

**Limitation:** Our workflow did not include a Pilon polishing step after the Canu assembly.

**Why this occurred:** Although polishing can improve assembly accuracy by correcting long-read sequencing errors using Illumina reads, the Canu assembly already showed very high completeness based on BUSCO evaluation (98.4% complete genes with 0 missing BUSCOs). Therefore, the assembly quality was considered sufficient for downstream analyses within the scope of this project.

**Impact:** Residual long-read sequencing errors may still remain in certain regions of the assembly, particularly in homopolymer-rich regions. However, the high BUSCO completeness score and the annotation statistics, which were consistent with the published genome, suggest that the absence of polishing had minimal impact on the biological interpretation of the results. Since the RNA-seq analysis was performed at the gene level using HTSeq read counting, small base-level assembly errors are unlikely to substantially affect the differential expression analysis.
---

## 7.2 Different RNA-seq Analysis Tool Compared With the Paper

**Limitation:** The original paper used Rockhopper for RNA-seq analysis, whereas our workflow used BWA-MEM, HTSeq, and DESeq2.

**Why this occurred:** The workflow used in this project followed the standard analysis approach recommended during the course and in the student manual. Rockhopper is a specialised bacterial RNA-seq analysis tool, but it was not available as a module on UPPMAX and is less commonly used in modern RNA-seq workflows.

**Impact:** Differences between the analysis pipelines likely contributed to variation in the number of differentially expressed genes identified in our study compared with the paper (79% vs 27.8%). Rockhopper uses a bacterial transcriptome-oriented framework that considers operon structures, while DESeq2 applies a negative binomial statistical model commonly used for RNA-seq analysis. Despite these methodological differences, both analyses identified the same core biological responses, including activation of nucleotide biosynthesis pathways and increased glucose uptake during serum growth.

---

## 7.3 Strand-specificity Not Used

**Limitation:** HTSeq was run using the `-s no` option, meaning reads were counted as non-strand-specific even though the original study used strand-specific RNA-seq libraries.

**Why this occurred:** The precise library orientation information for the provided sequencing reads was not explicitly available. Using incorrect strand settings can substantially reduce read counts and introduce counting errors. Therefore, using `-s no` was considered the safest approach for this analysis.

**Impact:** Using non-strand-specific counting can slightly affect quantification of genes located close together on opposite strands. However, because the same counting approach was applied consistently across all samples, the overall comparison between serum and BHI conditions remains reliable and the major biological conclusions are unlikely to be affected.

---

## 7.4 Statistical Threshold Difference

**Limitation:** Our analysis used a less stringent significance threshold (padj < 0.1 and |log2FC| > 1) compared with the original paper (q < 0.001 and fold change > 2).

**Why this occurred:** A padj < 0.1 threshold was used in our DESeq2 analysis following the workflow commonly used during the course.

**Impact:** The less stringent threshold increased the number of genes identified as significantly differentially expressed, which likely included more borderline cases with smaller fold changes. However, the strongest biological signals and the major metabolic pathways identified were consistent with the findings reported in the original paper.

---

## 7.5 FastQC and Read Trimming

**Limitation:** Trimming was not independently performed as part of the active workflow because pre-trimmed reads were already provided on UPPMAX.

**Why this occurred:** The student manual states that pre-trimmed reads are provided for some projects to reduce computational time and storage requirements. FastQC was still performed on both raw and trimmed reads to evaluate sequencing quality and confirm that trimming had been carried out successfully.

**Impact:** This had no major impact on downstream analyses because the provided reads had already undergone quality filtering and adapter trimming before analysis. The FastQC reports confirmed that the trimmed reads were of suitable quality for mapping and differential expression analysis.

---

# References

## References (MLA Format)

Anders, Simon et al. “HTSeq--a Python framework to work with high-throughput sequencing data.” Bioinformatics (Oxford, England) vol. 31,2 (2015): 166-9. doi:10.1093/bioinformatics/btu638

Moradigaravand, Danesh et al. “Within-host evolution of Enterococcus faecium during longitudinal carriage and transition to bloodstream infection in immunocompromised patients.” Genome medicine vol. 9,1 119. 27 Dec. 2017, doi:10.1186/s13073-017-0507-0

Koren, Sergey et al. “Canu: scalable and accurate long-read assembly via adaptive k-mer weighting and repeat separation.” Genome research vol. 27,5 (2017): 722-736. doi:10.1101/gr.215087.116

Love, Michael I et al. “Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2.” Genome biology vol. 15,12 (2014): 550. doi:10.1186/s13059-014-0550-8

Seemann, Torsten. “Prokka: rapid prokaryotic genome annotation.” Bioinformatics (Oxford, England) vol. 30,14 (2014): 2068-9. doi:10.1093/bioinformatics/btu153

Zhang, Xinglin et al. “RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum.” BMC genomics vol. 18,1 893. 21 Nov. 2017, doi:10.1186/s12864-017-4299-9