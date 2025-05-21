## Sequence of steps

### 1. Quality Control and Read Processing
- **Quality Assessment**: Raw metagenomic reads were evaluated for base quality scores, GC content, and adapter contamination using FastQC.
- **Trimming**: Adapters and low-quality bases were removed using Trimmomatic with strict quality thresholds (Phred ≥20, min length 36bp).

### 2. Genome Assembly
- **De novo Assembly**: Trimmed reads were assembled into contigs using MEGAHIT with iterative k-mer optimization (k-mer range: 21-141). 
- **Output**: Contig sequences and assembly statistics (N50, total length).

### 3. Binning of Metagenome-Assembled Genomes (MAGs)
- **Binning Strategy**: Contigs were clustered into MAGs using MetaBAT2 based on coverage depth and tetranucleotide frequency.
- **Output**: FASTA files representing draft genomes.

### 4. MAG Quality Evaluation
- **Completeness/Contamination**: MAGs were assessed using CheckM by detecting lineage-specific single-copy marker genes.
- **Filtering**: Only MAGs with >70% completeness and <10% contamination were retained.

### 5. Genome Annotation
- **Gene Prediction**: Coding sequences (CDS), rRNAs, and tRNAs were identified using Prokka.
- **Taxonomic Classification**: MAGs were classified phylogenetically using GTDB-Tk with the Genome Taxonomy Database.

### 6. Abundance Profiling
- **Read Mapping**: Trimmed reads were aligned back to contigs using BWA-MEM to estimate coverage depth.
- **Coverage Analysis**: Per-contig coverage was calculated using SAMtools.

### 7. Metabolic Potential
- **Pathway Annotation**: Predicted proteins were functionally annotated against eggNOG to infer KEGG pathways and COG categories.

### 8. Data Visualization
- **Tools**: Coverage, taxonomy, and metabolic data were visualized using ggplot2 (R) and seaborn (Python).
- **Plots**: Generated bar charts, heatmaps, and phylogenetic trees.

### Data Availability
- Raw reads deposited in NCBI SRA (Accession: SAMN05791315 to SAMN05791320 (DNA) and
SAMN05791321 to SAMN05791326 (RNA))
***

Plan of action:
| Step | Analysis                         | Software    | Time      | Cores |
|------|----------------------------------|-------------|-----------|-------|
| 1    | Quality Check                    | FastQC      | 20 mins   | 1-2   |
| 2    | Trimming of Reads                | Trimmomatic | 30 mins   | 4-8   |
| 3    | Genome Assembly                  | Megahit     | 07 hours  | 8-16  |
| 4    | Binning                          | MetaBAT     | 30 mins   | 4     |
| 5    | Evaluation of bins               | CheckM      | 2-3 hours | 2     |
| 6    | Annotation                       | Prokka      | ~1 hour   | 2     |
| 7    | Mapping                          | BWA         | 4-6 hours | 4     |
| 8    | Phylogenetic Placement of bins   | GTDB-Tk     | ~6 hours  | 4     |
| 9    | Gene expression analysis         | HTseq       | ~8 hours  | 4     |
| 10   | Abundance Mapping                | BWA         | <20 mins  | 4     |
| 11   | Metabolic Pathway reconstruction | eggNOG      | <20 mins  | 4     |
| 12   | Visualization                    | R           | <20 mins  | 1     |
***

1. Quality Control and Trimming
Using Trimmomatic

Approach:
* Ran FastQC on raw reads to identify adapters or low-quality regions.
* Used Trimmomatic to remove adapters and leading/trailing bases with low PHRED scores.
* Re-ran FastQC on trimmed reads to ensure high-quality input data.

Key Files:
* fastqc_raw/ (FastQC reports for raw reads)
* fastqc_trimmed/ (FastQC reports for trimmed reads)

2. Metagenomic Assembly
Software: [Megahit](https://github.com/voutcn/megahit)

Command Highlights:
--kmin-1pass to reduce memory usage.
-t 2 (2 cores for the cluster reservation).

Output: Assembled contigs in megahit_out/final_contigs.fa.

3. Binning
Software: (https://)

Approach:
* Mapped metagenomic reads back to final_contigs.fa using bwa mem.
* Sorted and indexed the resulting BAM files with samtools.
* Ran MetaBAT2 to produce genome bins (MAGs) based on coverage profiles and tetranucleotide frequencies.

Output: Bins located in metabat_bins/, named bin.001.fa, bin.002.fa, etc.

4. Bin Evaluation
Software: (https://github.com/???)

Tasks:
Check completeness and contamination of each bin.
Generate basic taxonomy estimates.

Output:

checkm_out/lineage_wf/ with summary tables, e.g. bins_summary.txt showing completeness, contamination, GC content, etc.

5. Functional Annotation
Approach:
Ran Prokka on each bin to identify coding sequences (CDS), rRNAs, tRNAs, and assign functional annotations.

Output: Individual annotation folders per bin

6. Metatranscriptomic Analysis
Steps:
* Quality Control: Same as DNA reads (FastQC + Trimmomatic).
* Mapping: Used bwa mem or an RNA-aware aligner if needed.
* Counting: Summarized gene-level expression with [HTSeq](https://htseq.readthedocs.io/en/release_0.9.1/count.html) or featureCounts.

(Optional) Differential Expression: If comparing multiple sites/conditions, used an R package like DESeq2 to evaluate which genes are up/downregulated across oxygen gradients.