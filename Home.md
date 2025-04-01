Welcome to the Genome_Analysis-UU wiki!

# == Welcome to the Reanalysis of Thrash et al. 2017 ==
 Analysing the Metabolic Roles of Uncultivated Bacterioplankton in the Northern Gulf of Mexico “Dead Zone” 


**Introduction**
Marine “dead zones” occur when dissolved oxygen levels drop so low that marine life is severely restricted. In the Northern Gulf of Mexico, runoffs high in nutrients (e.g., nitrogen, phosphorus) fuel microbial blooms, which consume oxygen and create large hypoxic areas.
This project reanalyzes metagenomic and metatranscriptomic data from the region to:

1. Identify major bacterial lineages (including uncultivated ones).
1. Reconstruct their genomes (MAGs) via binning.
1. Investigate gene expression patterns to infer metabolic activity in low-oxygen conditions.

**Aim**
1. Assemble and bin metagenomic reads to recover genomes from uncultured bacterioplankton.
1. Annotate bins to determine key metabolic pathways related to nitrogen, sulfur, and carbon cycling.
1. Map metatranscriptome reads back to these bins for expression analysis, highlighting active pathways.
1. Link microbial lineage composition and activity to oxygen gradients and other environmental factors.

Data
* Metagenomic Reads: Illumina short-read DNA sequences from water samples collected across oxygen gradients.
* Metatranscriptomic Reads: Illumina short-read RNA sequences from the same sampling sites.
* Metadata: Sampling location, dissolved oxygen levels, nutrient concentrations, etc. (where available).

Repository Structure
* code/: Scripts, commands, or batch submission files (e.g., .sh or .py) used for each analysis step.
* data/: Metadata tables, symbolic links to raw FASTQ files (stored elsewhere to save space).
* analyses/: Subfolders for each major step (quality control, assembly, binning, annotation, mapping).
* Wiki pages: Documentation of methods, results, and discussion.

