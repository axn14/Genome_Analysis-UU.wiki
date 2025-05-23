## **== Welcome to the Reanalysis of Thrash et al. 2017 ==**
 Analysing the Metabolic Roles of Uncultivated Bacterioplankton in the Northern Gulf of Mexico “Dead Zone” 


**Introduction**

Marine “dead zones” occur when dissolved oxygen levels drop so low that marine life is severely restricted. In the Northern Gulf of Mexico, runoffs high in nutrients which fuel microbial blooms, which consume oxygen and create large hypoxic areas.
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


## Note to Self: (exclude from grading)
This section contains a brief summary of important questions from the paper for reference during writing and is also meant to be a reference to fresh readers of my work for later.

In Thrash et al. (2017) (“Metabolic roles of uncultivated bacterioplankton lineages in the northern Gulf of Mexico ‘dead zone’,” mBio 8\:e01017-17), the authors set out to discover who’s doing what when bottom‐water dissolved oxygen collapses below \~2 mg L⁻¹:

---

### 1. What data did they collect?

* **Metagenomes**:  shotgun Illumina paired-end sequencing of 6 water-column samples (3 hypoxic, 3 oxic), collected near the seabed (8–30 m depth) during peak seasonal hypoxia (DO range 2.2–132 µmol kg⁻¹).
* **Metatranscriptomes**: rRNA-depleted RNA-Seq from the same 6 samples.
* **Binning & reconstruction**: pooled co-assembly (\~217 Mbp), tetranucleotide/coverage binning → 76 draft genomes, 20 of which belong to uncultivated “dark‐matter” clades.

---

### 2. Which lineages bloom under **hypoxia**?

These uncultivated groups were most abundant and transcriptionally active in the low‐oxygen samples:

* **MGII Euryarchaeota** (“Marine Group II”): aerobic heterotrophs, \~10% of community, some nirK expression (nitrite reductase) under suboxic conditions.
* **SAR406** (aka “Marinimicrobia”): two subclades (A & B) both express cytochrome c oxidases plus, in the lowest‐DO samples, nitrate (nar), nitrite (nrf), nitrous‐oxide (nosZ) and even thiosulfate (phsA) reduction genes.
* **SAR202** (Chloroflexi subclade I): similarly express both aerobic (cox) and anaerobic (nap, nosZ) respiratory genes.
* **Bin 13 (ACD39)**: a deeply branching bacterium with both high‐ and low‐affinity cox, abundant CAZymes, and motility genes—high RNA\:DNA ratios in hypoxia.
* **Bins 50/48 (PAUC34f‐ or WS3‐related)**: large genomes filled with polysaccharide lyases (alginate/pectin), ABC/MFS transporters, express cox and nrf in the most anoxic samples.

---

### 3. Which taxa remain **normal** (or low-abundance) in hypoxia?

* **Parcubacteria (OD1)** & **Peregrinibacteria**: ultra‐small CPR lineages— obligate fermenters, no detectable respiration genes, only low‐level expression in the deepest hypoxic waters.
* **Thaumarchaeota (not binned here)**: known nitrifiers, but in this study their signature turned out to be less dominant than the above “dark” groups once assembled and binned.

---

### 4. Takeaway

Under Gulf “dead-zone” hypoxia, many of the dominant bacterioplankton are not your classical aerobes or nitrifiers, but instead cosmopolitan “Microbial Dark Matter” clades (MGII, SAR406, SAR202, ACD39, PAUC34f) that co-express both high-affinity oxygen‐respiration systems and alternative respiratory pathways (nitrate, nitrite, sulfur), plus suites of carbohydrate‐degrading enzymes tuned to break down marine polysaccharides. Meanwhile, the obligate fermenters (Parcubacteria, Peregrinibacteria) lurk in micro-anoxic niches at low abundance.


