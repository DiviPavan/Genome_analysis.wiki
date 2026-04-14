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

FastQC generates modular quality reports for short-read FASTQ files. Each report will be inspected for per-base sequence quality scores (Phred scale), GC content distribution relative to theoretical expectations, per-sequence quality score distributions, sequence length distributions, sequence duplication levels, adapter contamination profiles, and overrepresented sequences. Particular attention will be paid to WARN and FAIL flags in the context of the library type.

```
module load bioinfo-tools FastQC
fastqc -t 2 -o analyses/01_quality_control/fastqc_raw/ \
  data/raw_data/*.fastq.gz

# Aggregate all FastQC reports with MultiQC
module load MultiQC
multiqc analyses/01_quality_control/fastqc_raw/ \
  -o analyses/01_quality_control/fastqc_raw/multiqc/
```

### 5.2 Reads preprocessing

Adapter sequences and low-quality bases must be removed before assembly and mapping to prevent these artefacts from affecting downstream analyses. Trimmomatic will be applied to all Illumina paired-end reads. For Nanopore reads, Porechop will perform adapter trimming, followed by NanoFilt for quality and length filtering. After trimming, FastQC will be re-run on all processed reads to confirm that quality improvements have been achieved.

Tool: Trimmomatic (Illumina paired-end reads)

```
module load trimmomatic
trimmomatic PE -threads 2 \
  sample_R1.fastq.gz sample_R2.fastq.gz \
  sample_R1.trimmed.fastq.gz sample_R1.unpaired.fastq.gz \
  sample_R2.trimmed.fastq.gz sample_R2.unpaired.fastq.gz \
  ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 \
  LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:36

```

Tool: Porechop + NanoFilt (Nanopore reads)

```
module load Porechop NanoFilt
porechop -i nanopore_reads.fastq.gz -o nanopore_porechop.fastq.gz
gunzip -c nanopore_porechop.fastq.gz | NanoFilt -q 8 -l 500 | \
  gzip > nanopore_filtered.fastq.gz

```

### 5.3 Genome Assembly

De novo genome assembly is the central computational step of the genomic analyses. The E. faecium E745 genome is known to comprise a single chromosome of approximately 2.77 Mbp and six plasmids, totalling approximately 3.2 Mbp of sequence. The primary assembly will use PacBio long reads with the Canu assembler, as performed in the original study. A secondary assembly using Nanopore reads will also be produced, enabling a direct comparison of assembly quality and completeness between the two long-read technologies.

****Primary Assembly: Canu with PacBio reads****

Canu is a whole-genome shotgun assembler specifically designed for long, noisy reads. It operates in three sequential stages: error correction of input reads, trimming of error-corrected reads, and assembly of trimmed reads into contigs. Canu is well suited to the PacBio SMRT data used in Zhang et al. (2017).

```
module load canu
canu -p E745_pacbio \
  -d analyses/03_genome_assembly/canu_pacbio \
  genomeSize=2.8m \
  maxThreads=2 corThreads=2 oeaThreads=2 cnsThreads=2 \
  gridOptions="-A uppmax2026-1-61 -M pelle -t 12:00:00" \
  -pacbio data/raw_data/pacbio_reads.fastq.gz

```

****Extended Assembly: Canu with Nanopore reads****

```
canu -p E745_nanopore \
  -d analyses/03_genome_assembly/canu_nanopore \
  genomeSize=2.8m \
  maxThreads=2 corThreads=2 oeaThreads=2 cnsThreads=2 \
  gridOptions="-A uppmax2026-1-61 -M pelle -t 12:00:00" \
  -nanopore data/raw_data/nanopore_filtered.fastq.gz

```

### 5.4 Assembly Evaluation

Multiple complementary tools will be used to assess the quality, completeness, and accuracy of the assembled genome. It is not sufficient to rely on a single metric; a combination of approaches provides a more complete picture of assembly quality. The assembled contigs will be evaluated against the published reference genome and assessed for gene space completeness using conserved single-copy orthologs.

****Tool: QUAST****

QUAST computes standard assembly quality metrics including total assembly length, number of contigs, N50 (the contig length at which 50% of the assembly is contained in contigs of that length or longer), L50, the number of misassemblies, and the fraction of the reference genome covered. All assemblies (PacBio and Nanopore) will be evaluated together for direct comparison.

```
module load quast
quast.py \
  analyses/03_genome_assembly/canu_pacbio/E745_pacbio.contigs.fasta \
  analyses/03_genome_assembly/canu_nanopore/E745_nanopore.contigs.fasta \
  -r reference_E745.fasta \
  -o analyses/04_assembly_evaluation/quast/ -t 2

```

****Tool: BUSCO****

BUSCO (Benchmarking Universal Single-Copy Orthologs) evaluates the completeness of a genome assembly by searching for a set of evolutionarily conserved single-copy genes that are expected to be present in all genomes of the target lineage. For E. faecium, the lactobacillales_odb10 lineage dataset is most appropriate given the organism's phylogenetic position within the Lactobacillales order.

```
module load BUSCO
busco -i E745_pacbio.contigs.fasta \
  -l lactobacillales_odb10 \
  -o analyses/04_assembly_evaluation/busco/ \
  -m genome -c 2
```

****Tool: MUMmerplot / nucmer (Synteny Analysis)****

MUMmer's nucmer algorithm performs whole-genome pairwise alignment between the assembled contigs and the published reference genome. The resulting delta file is then used to generate a dotplot synteny diagram using mummerplot, which enables visual inspection of large-scale chromosomal rearrangements, inversions, duplications, and translocations between the assembly and the reference.

```
module load MUMmer
nucmer --prefix E745_vs_ref reference.fasta E745_assembly.fasta
mummerplot -R reference.fasta -Q E745_assembly.fasta \
  --filter --fat --png -p E745_synteny E745_vs_ref.delta
```

### 5.5 Structural and Functional Annotation

Genome annotation involves the systematic identification and characterisation of all functional elements encoded in the assembled genome sequence. Structural annotation identifies the location and boundaries of genes, repeat elements, tRNAs, and rRNAs. Functional annotation assigns biological functions to the predicted gene products through database searches, orthology assignments, and pathway mapping.

****Tool: Prokka (Structural and Initial Functional Annotation)****

Prokka performs rapid prokaryotic genome annotation using a pipeline that identifies protein-coding sequences (CDSs), transfer RNAs (tRNAs), ribosomal RNAs (rRNAs), and other non-coding RNA features. Predicted CDSs are initially annotated using curated databases of protein families. Prokka is the standard tool for bacterial genome annotation in the course and on UPPMAX.

```
module load prokka
prokka --outdir analyses/05_annotation/prokka/ \
  --prefix E745 \
  --genus Enterococcus --species faecium \
  --kingdom Bacteria --cpus 2 --compliant \
  analyses/03_genome_assembly/canu_pacbio/E745_pacbio.contigs.fasta

```

****Tool: EggNOGmapper (Deep Functional Annotation)****

EggNOGmapper provides deeper functional annotation by comparing predicted protein sequences against the EggNOG orthologous group database. This enables assignment of Clusters of Orthologous Groups (COG) categories, KEGG Orthology (KO) identifiers, Gene Ontology (GO) terms, and KEGG pathway membership to each annotated protein. EggNOGmapper will be run via the web server at https://eggnog-mapper.embl.de/ using the Prokka-predicted protein sequences as input.

### 5.6 Plasmid Identification

E. faecium E745 is known to harbour six plasmids, ranging in size from 9.3 to 223.7 kbp, including the clinically critical vanA-carrying plasmid pE745-2 (32.4 kbp). Identifying which assembly contigs correspond to plasmid sequences is an important step in characterising the full mobile genetic element complement of the strain. BLAST will be used to perform nucleotide similarity searches of all assembly contigs against the NCBI Genbank nucleotide database, focusing on known E. faecium plasmid sequences.

```
module load blast+
blastn -query E745_assembly.fasta \
  -db nt \
  -out analyses/09_plasmid_identification/blast_results.txt \
  -outfmt '6 qseqid sseqid pident length qlen slen evalue bitscore' \
  -max_target_seqs 10 -num_threads 2

```

In addition to BLAST, the Canu assembly log will be inspected for circularity evidence. Canu annotates contigs with the suggestCircular=yes flag in the contig header when it detects that the read overlaps support a circular topology, which is expected for all plasmid contigs and the chromosome.

### 5.7 Read Mapping

Two distinct mapping workflows are required for this project. RNA-seq reads will be aligned to the assembled genome using STAR to enable quantification of transcript abundance for differential expression analysis. WGS Illumina reads will be aligned using BWA-MEM, primarily to support SNP calling and to assess coverage uniformity across the assembled genome.

****RNA-seq Mapping: STAR****

```
module load star
# Build genome index (one-time step)
STAR --runMode genomeGenerate \
  --genomeDir analyses/06_mapping/star_index/ \
  --genomeFastaFiles E745_assembly.fasta \
  --sjdbGTFfile analyses/05_annotation/prokka/E745.gff \
  --genomeSAindexNbases 10 --runThreadN 2

# Align RNA-seq reads (run for each of the 6 samples)
STAR --runThreadN 2 \
  --genomeDir analyses/06_mapping/star_index/ \
  --readFilesIn BHI_rep1_R1.trimmed.fastq.gz BHI_rep1_R2.trimmed.fastq.gz \
  --readFilesCommand zcat \
  --outSAMtype BAM SortedByCoordinate \
  --outFileNamePrefix analyses/06_mapping/star_rnaseq/BHI_rep1_

```

**WGS Mapping: BWA-MEM**

```
module load bwa samtools
bwa index E745_assembly.fasta
bwa mem -t 2 E745_assembly.fasta \
  WGS_R1.trimmed.fastq.gz WGS_R2.trimmed.fastq.gz \
  | samtools sort -o analyses/06_mapping/bwa_wgs/E745_wgs.sorted.bam
samtools index analyses/06_mapping/bwa_wgs/E745_wgs.sorted.bam
samtools flagstat analyses/06_mapping/bwa_wgs/E745_wgs.sorted.bam

```

### 5.8 Read Counting and Differential Expression Analysis

HTSeq-count will quantify the number of RNA-seq reads overlapping each annotated genomic feature. The resulting count matrix will serve as input for DESeq2, which will perform normalisation and statistical testing to identify genes differentially expressed between the BHI and serum growth conditions. This analysis directly reproduces and extends the RNA-seq component of Zhang et al. (2017), in which 860 genes (27.8% of the E745 genome) were found to be differentially expressed between conditions.

**Tool: HTSeq-count**

```
module load htseq
# Clean GFF (remove nucleotide sequence if present)
grep -v '^>' E745.gff | sed '/^##FASTA/q' | head -n -1 > E745_clean.gff
htseq-count -f bam -r pos -s yes \
  analyses/06_mapping/star_rnaseq/BHI_rep1_Aligned.sortedByCoord.out.bam \
  analyses/05_annotation/prokka/E745_clean.gff \
  > analyses/07_read_counting/BHI_rep1_counts.txt
```
**Tool: DESeq2 (Differential Expression Analysis in R)**

```
library(DESeq2)
library(ggplot2)

# Load count matrix and sample metadata
counts <- read.table('count_matrix.txt', header=TRUE, row.names=1)
coldata <- data.frame(
  condition = factor(c('BHI','BHI','BHI','serum','serum','serum'))
)

# Build DESeq2 dataset and run analysis
dds <- DESeqDataSetFromMatrix(countData=counts, colData=coldata,
  design=~condition)
dds <- DESeq(dds)
res <- results(dds, contrast=c('condition','serum','BHI'))
res_ordered <- res[order(res$padj),]

# PCA plot
rld <- rlog(dds)
plotPCA(rld, intgroup='condition')

# MA plot
plotMA(res, ylim=c(-5,5))

```

### 5.9 SNP Calling

BCFtools will be used to identify single-nucleotide polymorphisms (SNPs) and small insertions/deletions (indels) in the E. faecium E745 genome by comparing the Illumina WGS reads aligned to the assembled genome. This analysis will reveal the variant landscape of the strain, including any positions where the assembly differs from the reference sequence. All variants will be subjected to quality and depth filtering to reduce the false discovery rate.

```
module load samtools bcftools

# Generate pileup and call variants
samtools mpileup -uf E745_assembly.fasta \
  analyses/06_mapping/bwa_wgs/E745_wgs.sorted.bam \
  | bcftools call -mv -Oz \
  -o analyses/10_snp_calling/E745_variants.vcf.gz

bcftools index analyses/10_snp_calling/E745_variants.vcf.gz
# Filter variants: minimum quality 20, minimum depth 10
bcftools filter -i 'QUAL>=20 && DP>=10' \
  analyses/10_snp_calling/E745_variants.vcf.gz \
  -o analyses/10_snp_calling/E745_filtered.vcf.gz

```

### 5.10 Antibiotic Resistance Analysis

Given the clinical importance of E. faecium E745 as a multidrug-resistant pathogen, a comprehensive evaluation of its antibiotic resistance potential will be performed using ResFinder. ResFinder uses a mapping-based approach to identify both acquired antimicrobial resistance genes (such as vanA) and chromosomal point mutations (such as those in gyrA and parC that confer fluoroquinolone resistance). The assembled genome sequence will be submitted to the ResFinder web server at https://cge.food.dtu.dk/services/ResFinder/ with Enterococcus faecium specified as the species.

The E745 strain is expected to carry resistance to vancomycin (vanA on plasmid pE745-2), ampicillin (pbp5 mutations), macrolides (msrC), and trimethoprim (dfrG on plasmid pE745-6), as described in Zhang et al. (2017). ResFinder will be used to systematically confirm all of these resistance determinants and to identify any additional resistance genes not discussed in the original publication.

## 6 Software and Tools

All software listed below is available on UPPMAX/Pelle through the module system unless otherwise specified. Use 'module load [software]' to activate each tool and 'module spider [software]' to check available versions. For tools run locally (IGV, R/DESeq2) or via web servers (EggNOGmapper, ResFinder), installation or access should be confirmed before the relevant lab session.

![screenshot](https://github.com/user-attachments/assets/bea8d75c-ed9f-4dc3-ac64-3f985ee01a23)

## 7 Computing Environment

### 7.1 UPPMAX/Pelle Cluster

All computationally intensive analyses will be executed on the UPPMAX Pelle cluster. The cluster architecture consists of a login node (accessed via SSH through the Gorilla gateway) connected to multiple worker nodes through the SLURM workload manager. The login node is for file management, script preparation, and brief interactive testing only. Computationally intensive analyses must be submitted as batch jobs or run on compute nodes allocated interactively with salloc.

```
# Connect to UPPMAX (with X11 forwarding)
ssh -AX username@pelle.uppmax.uu.se

# Allocate a compute node interactively (during lab sessions)
salloc -A uppmax2026-1-61 -c 2 -t 04:00:00 \
  --reservation=<reservation_code>

# Submit a batch job
sbatch my_analysis_script.sh

# Monitor job status
squeue -u username -M pelle
sacct -j JOBID --format=JobID,JobName,AllocCPUS,State,MaxRSS,Elapsed

# Check storage quota
uquota

```

**SLURM Batch Script Template**

```
#!/bin/bash -l
#SBATCH -A uppmax2026-1-61
#SBATCH -M pelle
#SBATCH -c 2
#SBATCH -t 12:00:00
#SBATCH -J canu_assembly
#SBATCH --mail-type=ALL
#SBATCH --mail-user=your.email@student.uu.se
#SBATCH --output=logs/canu_%j.out
#SBATCH --error=logs/canu_%j.err

module load canu
canu -p E745_pacbio \
  -d analyses/03_genome_assembly/canu_pacbio \
  ...

```

### 7.2 Storage Management

Storage on UPPMAX is divided between the home directory and the project directory. The home directory is accessible only to the individual user and is limited to 32 GB. The project directory at /proj/uppmax2026-1-61/ is shared with all course participants. All analysis files will be stored in /proj/uppmax2026-1-61/nobackup/work/[username]/.

![screenshot](https://github.com/user-attachments/assets/f90a2666-429c-4208-8af3-7f3f12d16f25)

### 7.3 GitHub Workflow

All analysis scripts and results will be tracked with Git and hosted on GitHub. The following practices will be followed throughout the project to maintain a clean and informative commit history:

•All shell scripts (.sh) and R scripts (.R) will be committed immediately after being written or modified, before running the analysis

•Commit messages will be descriptive and action-oriented (e.g. 'Add STAR alignment batch script for RNA-seq samples' rather than 'update'

•The GitHub wiki will be updated after each lab session with the exact commands run, key parameter choices, and preliminary interpretation of results

•Small result files (QUAST HTML reports, DESeq2 tables, PCA plots) will be committed to the repository

•Large files (FASTQ, BAM, assembly FASTA >50 MB) will not be committed; they will remain on UPPMAX

```
# Configure Git on UPPMAX (first time only)
git config --global user.name "Your Name"
git config --global user.email "your.email@student.uu.se"

# Clone the repository to UPPMAX
git clone https://github.com/yourusername/efaecium_E745_genome_analysis.git

# Standard workflow after each analysis step
git add code/03_assembly.sh
git commit -m 'Add Canu PacBio assembly batch script'
git push origin main

```