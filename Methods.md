**Steps:**

1. Quality Control & Trimming
Remove adapters and low-quality regions (e.g., with Trimmomatic) to get “clean reads.”

2. Metagenome Assembly
Assemble DNA reads into contigs (e.g., with MEGAHIT or SPAdes).

3. Binning
Group contigs into draft genomes (MAGs) by coverage and composition (e.g., MetaBAT).

4. Bin Quality Assessment
Estimate completeness and contamination of each bin (CheckM).

5. Functional Annotation
Predict genes and annotate them (e.g., Prokka, eggNOG-mapper, or other pipelines).

6. Mapping RNA Reads (Expression Analysis)
* Align metatranscriptomic reads to each bin (e.g., BWA or Bowtie2).
* Count gene-level reads (e.g., HTSeq or featureCounts).
* Correlate expression with coverage and annotation.

7. Biological Interpretation
Combine expression (RNA) and coverage (DNA) to see which microbes and pathways are most active, tying back to the original environmental questions 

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