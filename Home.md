# Genomic Analysis of *Enterococcus faecium* E745 in Human Serum

**Course:** Genome Analysis — Master's Project  
**Paper:** Zhang et al. (2017) — Paper I  
**Environment:** UPPMAX (Pelle cluster, Linux)  
**Project ID:** uppmax2026-1-61

---

## Project Overview

This project investigates how *Enterococcus faecium* E745, a vancomycin-resistant clinical isolate and leading cause of hospital-acquired bloodstream infections, adapts to growth in human serum. The study reproduces and extends the computational analyses from Zhang et al. (2017), starting from raw multi-platform sequencing data and progressing through genome reconstruction, functional annotation, and transcriptomic differential expression analysis.

The project integrates:
- **Genome assembly (PacBio → Canu)** → builds the reference genome
- **Genome assembly (Nanopore/Illumina → SPAdes)** → Extra analyses
- **Assembly evaluation (QUAST, BUSCO, MUMmerplot)** → validates assembly quality and completeness
- **Genome annotation (Prokka + EggNOG-mapper)** → identifies genes and assigns functions
- **RNA-seq analysis (FastQC → Trimming → BWA → HTSeq → DESeq2)** → identifies genes differentially expressed in serum vs BHI

Together, these provide a multi-layered understanding of bacterial transcriptional reprogramming in bloodstream conditions.

---

## Workflow Overview

```
PacBio reads                    Nanopore + Illumina reads
     ↓                                    ↓
Canu Assembly (9 contigs)      SPAdes Assembly (17 contigs)
     ↓                                    ↓
QUAST Evaluation             QUAST + BUSCO + MUMmerplot Evaluation
     ↓                    
Prokka Annotation (3118 CDS, 70 tRNA, 1 tmRNA)
     ↓
EggNOG-mapper (2994 proteins annotated)
     ↓
RNA-Seq_BHI + RNA-Seq_Serum (raw reads)
     ↓
FastQC (raw) → Trimming → FastQC (trimmed)
     ↓
BWA RNA Mapping (6 samples: 3 BHI + 3 Serum)
     ↓
HTSeq Read Counting (3118 genes × 6 samples)
     ↓
DESeq2 Differential Expression
     ↓
Volcano Plot + Biological Interpretation
```

---

## Objectives

The aim of this project was to perform a comprehensive genomic and transcriptomic analysis of the vancomycin-resistant hospital pathogen Enterococcus faecium E745, replicating and extending the work of Zhang et al. (2017). The specific objectives were:

1.Genome Assembly — Assemble the complete genome of E. faecium E745 from PacBio long reads using Canu, and perform an additional assembly using Nanopore and Illumina reads with SPAdes.

2.Assembly Evaluation — Assess the quality and completeness of the assembled genome using QUAST (assembly statistics) and BUSCO (gene content completeness).

3.Genome Annotation — Perform structural annotation of the assembled genome using Prokka to identify coding sequences, tRNAs, and other genomic features, and functional annotation using EggNOG-mapper to assign COG categories, GO terms, and KEGG pathway information to predicted proteins.

4.Synteny Analysis — Compare the assembled genome against a closely related reference genome (GCF_009734005.1) using MUMmerplot to visualise chromosomal synteny and identify structural differences.

5.Transcriptomic Profiling — Analyse RNA-seq data from E. faecium E745 grown under two conditions — human serum and BHI medium — to identify genes differentially expressed during simulated bloodstream infection, using a BWA-MEM → HTSeq → DESeq2 pipeline.

6.Biological Interpretation — Identify the key metabolic pathways and gene functions driving adaptation to the bloodstream environment, and compare findings with the original Zhang et al. (2017) study.

### Basic Analyses
- Genome assembly using PacBio reads (Canu)
- Assembly evaluation (QUAST)
- Structural and functional annotation (Prokka, EggNOG-mapper)
- RNA-seq quality control (FastQC — raw and trimmed reads)
- RNA-seq alignment to assembled genome (BWA-MEM)
- Read counting (HTSeq)
- Differential expression analysis (DESeq2)

### Extra Analyses
- Genome assembly with Illumina and Nanopore reads (SPAdes)
- Assembly evaluation (extra methods — BUSCO, MUMmerplot)

---

### Genomics Data

| Data Type | Technology | Purpose |
|---|---|---|
| PacBio long reads | Pacific Biosciences RS II | Primary genome assembly (Canu) |
| Nanopore long reads | Oxford Nanopore MinION | Assembly with SPAdes (extra analysis) |
| Illumina short reads | Illumina HiSeq (100 bp PE) | Assembly with SPAdes (extra analysis) |

### Transcriptomics Data

| Sample | Condition | Replicates | Accessions |
|---|---|---|---|
| BHI (rich medium) | Control | 3 | ERR1797972, ERR1797973, ERR1797974 |
| Heat-inactivated serum | Experimental | 3 | ERR1797969, ERR1797970, ERR1797971 |

All RNA-Seq reads are 100 bp paired-end Illumina HiSeq 2500. Pre-trimmed reads (`trim_paired_*.fq.gz`) were provided for all samples.

---

## Tools and Technologies

| Tool | Version | Purpose |
|---|---|---|
| Canu | Latest | Genome assembly from PacBio long reads |
| SPAdes | Latest | Assembly (Nanopore + Illumina) |
| BWA-MEM | 0.7.x | Read alignment (RNA mapping) |
| SAMtools | Latest | BAM sorting and indexing |
| QUAST | Latest | Assembly statistics (N50, contigs, length) |
| BUSCO | 5.8.2 | Biological completeness (bacteria_odb10) |
| MUMmer | Latest | Genome synteny dot-plot |
| Prokka | 1.10 | Structural genome annotation |
| EggNOG-mapper | 2.1.13 | Deep functional annotation (COG, GO, KEGG) |
| FastQC | 0.12.1 | Read quality control |
| HTSeq | Latest | Read counting per gene |
| DESeq2 | Latest | Differential expression analysis |
| ggplot2 | Latest | Volcano plot visualisation |

All analyses performed on the **UPPMAX HPC cluster (Pelle)**.

---

## Results Summary

### Genome Assembly

| Metric | Canu (PacBio) | SPAdes (Nanopore + illumina) |
|---|---|---|
| Number of contigs | 9 | 17 |
| Total length | 3,135,564 bp | 3,136,237 bp |
| Largest contig | 2,763,566 bp | 653,079 bp |
| N50 | 2,763,566 bp | 390,024 bp |
| N90 | 216,000 bp | 140,155 bp |
| GC content | 37.79% | 37.70% |
| N's per 100 kbp | 0.00 | 0.00 |

### BUSCO Assessment

| Metric | Value |
|---|---|
| Complete BUSCOs | 122/124 (98.4%) |
| Complete single-copy | 120 (96.8%) |
| Complete duplicated | 2 (1.6%) |
| Fragmented | 2 (1.6%) |
| Missing | 0 (0.0%) |

### Prokka Annotation

| Feature | Count |
|---|---|
| Contigs | 9 |
| Total bases | 3,135,564 |
| CDS | 3,118 |
| tRNA | 70 |
| tmRNA | 1 |

EggNOG-mapper successfully annotated 2,994 out of 3,118 proteins (96%).

### Differential Expression (DESeq2)

| Metric | Value |
|---|---|
| Total genes analysed | 3,011 |
| Total counts across all samples | 59,344,871 |
| Upregulated in serum (padj < 0.1, log2FC > 1) | 1,203 (40%) |
| Downregulated in serum (padj < 0.1, log2FC < -1) | 1,186 (39%) |
| Outliers | 0 |
| Low counts | 0 |

---

## Biological Interpretation

Growth in human serum triggered a major transcriptional reprogramming in *E. faecium* E745, with 79% of all expressed genes showing significant differential expression between serum and BHI conditions.

### Key Upregulated Genes in Serum

**Pyrimidine biosynthesis** — Multiple pyr genes were significantly upregulated: pyrDB (log2FC = +1.35), pyrK_1 (log2FC = +1.38), pyrK_2 (log2FC = +1.76), pyrC (log2FC = +1.66), pyrB (log2FC = +1.53), pyrR (log2FC = +1.70). This indicates *E. faecium* activates de novo pyrimidine biosynthesis in serum, where free pyrimidines are scarce.

**Glucose and sugar uptake** — glcU_1 (glucose uptake protein GlcU, log2FC = +3.14) and gdhIV (glucose 1-dehydrogenase 4, log2FC = +2.61) were strongly upregulated, consistent with the paper's finding that glucose is the primary available carbohydrate in serum and the bacterium upregulates dedicated glucose import systems.

**Purine salvage and transport** — pbuO (guanine/hypoxanthine permease, log2FC = +4.31) was strongly upregulated, suggesting *E. faecium* attempts to scavenge any available purines from serum before committing to full de novo synthesis.

### Key Downregulated Genes in Serum

**PTS fructose transport** — fruA_1 (PTS system fructose-specific EIIABC, log2FC = -5.49) was among the most strongly downregulated genes. Fructose is not freely available in human serum, so the bacterium shuts down this uptake system.

**Nucleoside permease** — nupC (nucleoside permease, log2FC = -3.08) was significantly downregulated, reflecting a regulatory shift when environmental nucleoside levels are very low.

**Ribosomal genes** — Multiple ribosomal protein genes were downregulated, consistent with slower growth rate in serum compared to nutrient-rich BHI medium.

### Comparison with Zhang et al. (2017)

The RNA-seq results are generally in agreement with the findings reported in the paper. In particular, the study highlighted pyrimidine biosynthesis genes such as *pyrK* and *pyrDB*, along with glucose uptake systems, as important for survival in serum conditions. In our analysis, these same gene groups were also found to be significantly differentially expressed, which supports the reliability of our pipeline. The larger proportion of differentially expressed genes observed in our results (79% compared to 28% reported in the paper) is likely due to the different statistical cutoffs used, since we applied a less stringent threshold (padj < 0.1) whereas the paper used q < 0.001 together with a fold change greater than 2.


---

## Timeline

### Genome Assembly and Annotation

| # | Process & Software | Checkpoint |
|---|---|---|
| 1 | Assembly with Canu | 15/04/2026 |
| 2 | Assembly evaluation with QUAST | 20/04/2026 |
| 3 | Annotation with Prokka | 24/04/2026 |
| 4 | Functional annotation with EggNOG-mapper | 28/04/2026 |

**Input:** PacBio raw sequencing reads  
**Output:** Assembled and annotated genome (`efaecium_pilon.fasta`)

### RNA-seq Analysis

| # | Process & Software | Checkpoint |
|---|---|---|
| 1 | Quality control with FastQC | 07/05/2026 |
| 2 | Trimming with Trimmomatic (pre-trimmed reads provided) | 07/05/2026 |
| 3 | Alignment with BWA | 11/05/2026 |
| 4 | Differential expression with HTSeq + DESeq2 | 14/05/2026 |

**Input:** Raw RNA sequencing reads (6 samples)  
**Output:** 2,389 significantly differentially expressed genes

### Extra Analyses

| # | Process & Software | Checkpoint |
|---|---|---|
| 1 | DNA assembly from Illumina and Nanopore reads with SPAdes | 17/05/2026 |
| 2 | Assembly evaluation with BUSCO and MUMmerplot | 18/05/2026 |

---

## Navigation

- [Project Plan](Project-Plan)

---


