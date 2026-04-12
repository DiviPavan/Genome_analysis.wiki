# **Project Plan**

## **Table of Contents**

1. [Introduction](#1-introduction)
2. [Aim](#2-aim)
3. [Dataset Overview](#3-dataset-overview)
3.	Project Organization 
         Keeping the metadata Getting familiar with your data Organising your working directory 4.	Working with computers Working on the local computers Working on UPPMAX Connecting to a working node Submitting batch jobs Using UPPMAX modules Transferring files between UPPMAX and the local computers Where should I run my analyses? Working with GitHub What should you include in your GitHub repository? Getting started with GitHub Creating a repository Local vs remote repository Building up your repository Updating your repository

***

## **Introduction**

Enterococci are commensal bacteria of the gastrointestinal tract that have emerged as significant opportunistic pathogens, particularly in hospital environments. Among them, Enterococcus faecium has become a leading cause of nosocomial infections, including bloodstream infections, largely due to its capacity to acquire resistance to multiple antibiotics such as vancomycin . The increasing prevalence of multidrug-resistant E. faecium strains poses a major clinical challenge, emphasizing the need to better understand the molecular mechanisms underlying its survival, adaptation, and pathogenicity within the host. 

A critical step in the pathogenesis of E. faecium is its ability to survive and proliferate in the bloodstream, an environment characterized by limited nutrient availability and active host immune defenses . Despite its clinical importance, the genetic and metabolic determinants that enable E. faecium to grow in human serum remain incompletely understood. Identifying these determinants is essential for uncovering potential therapeutic targets and advancing strategies to combat bloodstream infections caused by this organism. 

Recent advances in high-throughput sequencing technologies have enabled genome-wide approaches to investigate bacterial fitness and gene function under specific environmental conditions. In particular, RNA sequencing (RNA-seq) provides insights into transcriptional responses, while transposon sequencing (Tn-seq) allows the systematic identification of genes required for survival and growth under defined conditions . The integration of these complementary techniques offers a powerful framework to elucidate conditionally essential genes and adaptive pathways in pathogenic bacteria. 

In this study, we apply RNA-seq and Tn-seq methodologies to investigate the genetic basis of bacterial fitness during growth in human serum. By replicating and extending previously established experimental and analytical frameworks, we aim to identify key genes and pathways involved in metabolic adaptation, nutrient acquisition, and virulence. This work seeks to validate prior findings while providing additional insights into the molecular mechanisms that support bacterial survival in host-associated environments.

***

## **Aim**

The primary research questions guiding this project are:

•Can we reproduce a high-quality genome assembly of E. faecium E745 using the available PacBio, Nanopore, and Illumina sequencing data?

•Which genes are differentially expressed when E. faecium E745 grows in human serum compared to rich medium (BHI), and do our results agree with the published findings?

•Can we identify the plasmid content of the E745 genome and characterise antibiotic resistance determinants?

•What additional biological insights can be gained through extended analyses such as SNP calling, annotation refinement, and Tn-seq data integration?


***
## **Dataset Overview**


All sequencing data are publicly available from the NCBI Sequence Read Archive (SRA) under accession PRJEB19025. The dataset comprises:

![Screenshot](https://github.com/user-attachments/assets/e6b663cb-40d9-47f7-8b67-c81edf77288a)


***


Accurate metadata is the foundation of any reproducible bioinformatics project. Before beginning any analysis, a structured metadata table will be created and stored as a .tsv file in the data/metadata/ directory. The table will contain one row per sequencing run and include the following columns:

•	SRA_identifier — SRA run accession (e.g. ERR...)
•	sample_name — descriptive name linking to condition (e.g. BHI_rep1, serum_rep2)
•	condition — BHI or serum
•	replicate — biological replicate number (1, 2, or 3)
•	data_type — RNA-seq, WGS_Illumina, WGS_PacBio, or WGS_Nanopore
•	instrument — HiSeq2500, PacBio_RSII, or MinION
•	read_length — e.g. 100 bp, variable
•	library_layout — paired or single
•	file_path — path to processed file on UPPMAX
