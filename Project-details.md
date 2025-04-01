1. What are “dead zones” in the Gulf of Mexico, and on what aspects of them did the authors focus?
* A “dead zone” is an area of extremely low dissolved oxygen (hypoxia) that can harm or kill marine life. In the Gulf of Mexico, these zones form seasonally when high nutrient runoff fuels microbial growth, which consumes most of the available oxygen. The authors focused on identifying and characterizing uncultivated bacterial lineages in these oxygen-depleted waters, examining how they metabolize nutrients and contribute to biogeochemical cycles under low-oxygen conditions.

2. What different kinds of sequencing data were used for the genome assembly? Why did they use more than one technique?
* They used metagenomic DNA sequencing (to assemble genomes from mixed microbial communities and likely from a lack of a primary reference sequence) and metatranscriptomic (RNA) sequencing (to see which genes were actively expressed). Multiple data types provide both a structural view of microbial genomes (DNA) and an active functional snapshot (RNA).

3. In our lab we will use a subset of the data from the paper. Do you think it will influence the outcome/your results?
* Using only a subset should still demonstrate the same overall workflows but likely on a smaller scale. I might recover fewer or smaller genomes than the authors did (subject also to the size the dataset relative to the authors available dataset). The core conclusions remain similar even if I might see fewer total species or associated metabolic pathways.

4. What is read trimming and why is it useful?
* Read trimming removes low-quality bases, residual adapter sequences, or contaminants from raw sequence reads. This produces cleaner data, reducing errors during assembly and downstream analyses, thus improving the accuracy of the final genome or transcriptome results.

5. What is the first major step? How is metagenome assembly different from eukaryotic genome assembly?
* The first major step is assembling the metagenomic reads into longer contiguous sequences (contigs).
* Difference: Metagenome assembly must handle mixed species of unknown relative abundance, often with highly variable coverage. Eukaryotic genome assembly typically deals with a single organism (though possibly large and repetitive) with more predictable ploidy and coverage patterns.

6. What is binning? What steps are involved?
* Binning is the grouping of contigs that come from the same organism in a metagenome. 
Key steps include:
   * Calculating coverage of each contig across multiple samples.
   * Analyzing sequence composition.
   * Clustering contigs with similar coverage and composition into bins, each bin ideally representing a draft genome of one microbe.

7. What are the steps involved in assigning genomes to various taxonomic units?
* CheckM or similar tools assess completeness and contamination by analyzing universal marker genes.
* Phylogenetic placement using concatenated ribosomal proteins to see how each bin clusters with known references.
* 16S rRNA gene analysis to refine taxonomic identity.
* Functional annotation by searching for certain marker genes to confirm or refine the classification.

8. What are the metabolic functions discovered in the study? How would you do it in practice?
* They found that many uncultivated lineages perform aerobic respiration, nitrogen and sulfur cycling (e.g., nitrate reduction, DNRA), and complex carbon degradation.
In practice:
   1. Predict genes in each bin (e.g., Prokka).
   1. Assign functional annotations (e.g. through KEGG).
   1. Check coverage/expression of those genes (mapping DNA or RNA reads).

Main task will be now to interpret how these functions tie into nutrient cycling (e.g., oxidation of organic matter or denitrification).

