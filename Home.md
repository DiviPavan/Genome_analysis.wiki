# **Project Plan**

## **Table of Contents**

1. [Introduction](#1-introduction)
2. [Aim](#2-aim)
3. [Dataset Overview](#3-dataset-overview)
4. [Data Management and Project Organisation](#4-data-management-and-project-organisation)
   - [Metadata](#metadata)
   - [Working Directory Structure](#working-directory-structure)
   - [Github Repository](#github-repository)
5. [Methodology](#5-methodology)
*** 

## 1 **Introduction**

Enterococci are commensal bacteria of the gastrointestinal tract that have emerged as significant opportunistic pathogens, particularly in hospital environments. Among them, Enterococcus faecium has become a leading cause of nosocomial infections, including bloodstream infections, largely due to its capacity to acquire resistance to multiple antibiotics such as vancomycin . The increasing prevalence of multidrug-resistant E. faecium strains poses a major clinical challenge, emphasizing the need to better understand the molecular mechanisms underlying its survival, adaptation, and pathogenicity within the host. 

A critical step in the pathogenesis of E. faecium is its ability to survive and proliferate in the bloodstream, an environment characterized by limited nutrient availability and active host immune defenses . Despite its clinical importance, the genetic and metabolic determinants that enable E. faecium to grow in human serum remain incompletely understood. Identifying these determinants is essential for uncovering potential therapeutic targets and advancing strategies to combat bloodstream infections caused by this organism. 

Recent advances in high-throughput sequencing technologies have enabled genome-wide approaches to investigate bacterial fitness and gene function under specific environmental conditions. In particular, RNA sequencing (RNA-seq) provides insights into transcriptional responses, while transposon sequencing (Tn-seq) allows the systematic identification of genes required for survival and growth under defined conditions . The integration of these complementary techniques offers a powerful framework to elucidate conditionally essential genes and adaptive pathways in pathogenic bacteria. 

In this study, we apply RNA-seq and Tn-seq methodologies to investigate the genetic basis of bacterial fitness during growth in human serum. By replicating and extending previously established experimental and analytical frameworks, we aim to identify key genes and pathways involved in metabolic adaptation, nutrient acquisition, and virulence. This work seeks to validate prior findings while providing additional insights into the molecular mechanisms that support bacterial survival in host-associated environments.

***

## 2 **Aim**

The primary research questions guiding this project are:

•Can we reproduce a high-quality genome assembly of E. faecium E745 using the available PacBio, Nanopore, and Illumina sequencing data?

•Which genes are differentially expressed when E. faecium E745 grows in human serum compared to rich medium (BHI), and do our results agree with the published findings?

•Can we identify the plasmid content of the E745 genome and characterise antibiotic resistance determinants?

•What additional biological insights can be gained through extended analyses such as SNP calling, annotation refinement, and Tn-seq data integration?


***
## 3 **Dataset Overview**


All sequencing data are publicly available from the NCBI Sequence Read Archive (SRA) under accession PRJEB19025. The dataset comprises:

![Screenshot](https://github.com/user-attachments/assets/e6b663cb-40d9-47f7-8b67-c81edf77288a)


***
## **4. Data Management and Project Organisation**

### 4.1 Metadata
Accurate metadata is the foundation of any reproducible bioinformatics project. Before beginning any analysis, a structured metadata table will be created and stored as a .tsv file in the data/metadata/ directory. The table will contain one row per sequencing run and include the following columns:

•SRA_identifier — SRA run accession 

•sample_name — descriptive name linking to condition (e.g. BHI_rep1, serum_rep2)

•condition — BHI or serum

•replicate — biological replicate number (1, 2, or 3)

•data_type — RNA-seq, WGS_Illumina, WGS_PacBio, or WGS_Nanopore

•instrument — HiSeq2500, PacBio_RSII, or MinION

•read_length — e.g. 100 bp, variable

•library_layout — paired or single

•file_path — path to processed file on UPPMAX


### 4.2 Working Directory Structure

The following directory structure will be maintained throughout the project. Data and code are kept strictly separated, and all large data files will be compressed (.gz). Symbolic links will be used to give raw files informative names without duplicating data.

```
efaecium_E745/
├── analyses/
│   ├── 01_quality_control/
│   │   ├── fastqc_raw/
│   │   └── fastqc_trimmed/
│   ├── 02_preprocessing/
│   │   └── trimmomatic/
│   ├── 03_genome_assembly/
│   │   ├── canu_pacbio/
│   │   ├── canu_nanopore/
│   │   └── spades_illumina/
│   ├── 04_assembly_evaluation/
│   │   ├── quast/
│   │   ├── busco/
│   │   └── mummerplot/
│   ├── 05_annotation/
│   │   ├── prokka/
│   │   └── eggnog/
│   ├── 06_mapping/
│   │   ├── bwa_wgs/
│   │   └── star_rnaseq/
│   ├── 07_read_counting/
│   ├── 08_expression/
│   │   └── deseq2/
│   ├── 09_plasmid_identification/
│   ├── 10_snp_calling/
│   ├── 11_antibiotic_resistance/
│   └── 12_tnseq_analysis/
├── code/
│   ├── 01_qc.sh
│   ├── 02_preprocessing.sh
│   ├── 03_assembly.sh
│   ├── ... (one script per analysis step)
│   └── deseq2_analysis.R
└── data/
    ├── metadata/
    │   └── sample_metadata.tsv
    ├── raw_data/  (symlinks to SRA files)
    └── trimmed_data/

```
### 4.3 GitHub Repository

A GitHub repository will document all analyses, scripts, and results. The repository will contain:

•Wiki pages for the project plan, methods descriptions, and biological interpretations of each result

•All shell scripts and R scripts used in the analysis, organised by step number

•Small output files and summary tables (but NOT large .bam, .fastq.gz, or assembly files)

•A README.md describing the project, data sources, and how to reproduce the analysis

***

## **5 Methodology**

The analysis plan below is divided into basic analyses and extended analyses. Each section describes the biological motivation, the tools to be used, expected inputs and outputs, key parameters to consider, and the grade-level assessment questions to be addressed.

### 5.1 Reads Quality Control

Before any downstream analyses, the quality of all raw sequencing reads must be assessed. Poor-quality reads can introduce errors and artefacts into assemblies, alignments, and expression estimates. This step applies to all Illumina datasets (WGS and RNA-seq).

Tool: FastQC
FastQC generates modular quality reports for short-read FASTQ files. Reports will be inspected for per-base sequence quality, GC content distribution, sequence duplication levels, adapter contamination, and overrepresented sequences.

module load bioinfo-tools FastQC
fastqc -t 2 -o analyses/01_quality_control/fastqc_raw/ data/raw_data/*.fastq.gz

MultiQC will be run after FastQC to aggregate all reports into a single interactive summary:

module load MultiQC

multiqc analyses/01_quality_control/fastqc_raw/ -o analyses/01_quality_control/fastqc_raw/multiqc/


