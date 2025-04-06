                        +-----------------------+
                        |   Raw FASTQ Reads     |
                        | (DNA & RNA)           |
                        +----------+------------+
                                   |
                                   v
                      +-------------------------+
                      |  Quality Control        |
                      |  & Trimming            |
                      | (e.g., Trimmomatic)    |
                      +-----------+-------------+
                                   |
                                   |  Cleaned Reads (DNA & RNA)
                                   v
                +------------------------------------------+
                |         Metagenome Assembly             |
                |         (e.g., MEGAHIT)                 |
                +----------------+-------------------------+
                                   |
                        Contigs (FASTA)
                                   |
                                   v
                +-----------------+------------------------+
                |              Binning                    |
                |        (e.g., MetaBAT)                  |
                +----------+------------------------------+
                           |
                    Bins / Draft MAGs
                           |
                           v
                +----------+------------------------------+
                |       Bin Quality Assessment            |
                |         (e.g., CheckM)                  |
                +----------+------------------------------+
                           |
                           v
                +----------+------------------------------+
                |         Functional Annotation           |
                |    (e.g., Prokka / eggNOG-mapper)       |
                +----------+------------------------------+
                           |      Annotated Bins
                           |_____________________________
                           |
                           v
      +----------------------------------------+   +---------------------------------+
      | Map RNA Reads to Bins (BWA or similar)|   |      Coverage Estimation        |
      | Count Expression (HTSeq, featureCounts)|   |  (DNA coverage per bin/contig) |
      +----------------------------------------+   +---------------------------------+
                           |                               
             Expression Profiles & Coverage Info 
                           |
                           v
          +--------------------------------------------------+
          | Interpretation of Metabolic Roles, Community     |
          | Composition, & Activity under Hypoxic Conditions |
          +--------------------------------------------------+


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