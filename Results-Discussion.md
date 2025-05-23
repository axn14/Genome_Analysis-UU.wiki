## Introduction
The paper "Metabolic roles of uncultivated bacterioplankton lineages in the Northern Gulf of Mexico "dead zone"" aims to evaluate marine regions with low dissolved oxygen concetrations. There is incomplete information regarding the metabolic roles of the individual bacterial groups inhabiting this ecosystem and thus the paper employs a mix of metatranscriptomic data to assess metabolic activity. The main analysis included in this paper included:
* Metagenomic assembly
* Binning of Assembly
* Phylogenetic Placement of bins
* RNA expression analysis of assembled genomes

## Analysis and interpretation:
In order to further understand the research outcomes and the data presented in the paper, we run the same analysis with a few extra steps to retrace the research and come to an independant conclusion with the data. The data is acuqired from the research article with soft links to NCBI:SRA for both DNA and RNA fasta run files.

## Preprocessing and FastQC
The acquired data is inspected on the UPPMAX server and the details of the fasta file are compared against the metadata on NCBI. The DNA and RNA .fa files are seperated and renamed to reflect forward and reverse strands. Once the labelling is complete, we begin by trimming the RNA data to remove noise. Since the DNA is already trimmed, it is not included in trimmomatic. FastQC is executed on the trimmed files to compare the coverage and depth of the trimmed vs untrimmed RNA files We used FastQC for the qualty check of the fasta files. [About FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/)

## Trimming (Trimmomatic)

Trimmomatic is used as a successor tool to QC checks which functions by removing adaptors and is a flexible and efficient tool for trimming paired end reads

* 137 forward untrimmed:
![image](https://github.com/user-attachments/assets/41cb6db8-1cc5-45f4-a5c3-adac81417d67)

* 137 forward trimmed:
![image](https://github.com/user-attachments/assets/d85b2d8b-d834-4c64-9554-24c787d371e1)

* 139 forward untrimmed:
![image](https://github.com/user-attachments/assets/b4b45195-30c3-49af-a60b-80c3e171148e)

* 139 forward trimmed:
![image](https://github.com/user-attachments/assets/5b12057a-acdb-4d1a-bc91-42d07ad24b52)

(The images shown above are to give a brief understanding of the differences between the trimmed and untrimmed RNA sequence quality)

### Interpretation:
The trimming process, used—LEADING:3, TRAILING:3 and SLIDINGWINDOW:4:15 were designed to trim low-quality bases from the ends, perform quality-based trimming across windows and remove the very short reads.
FastQC reports for both forward and reverse trimmed reads (SRR4342137_1_paired and SRR4342137_2_paired) for these samples passed key quality checks, including per-base sequence quality and GC content, indicating that the cleaned reads were high quality and appropriate for downstream applications like assembly and RNA mapping.

In contrast, the unpaired reads (SRR4342137_1_unpaired & SRR4342137_2_unpaired) displayed lower quality overall. Warnings or failures in modules such as “Per Tile Sequence Quality” suggest that these reads might have been affected by sequencing errors, which is expected for reads that only barely meet trimming thresholds.

Nonetheless, since this analysis focuses on the high-quality paired reads, the overall dataset remains robust. By filtering out poor-quality and suboptimal reads, Trimmomatic improved the reliability of downstream analyses by reducing noise and the risk of errors in assembly or mapping.

## Genome Assembly (Megahit)
Genome assembly is a foundational step in metagenomic analysis which converts short DNA sequencing reads into longer contig sequences that represent the genetic content of individual organisms in a sample. For this project, I employed MEGAHIT which is an fast and memory efficient assembler optimized for assembling complex metagenomic datasets from short reads.

The input to the genome assembly process consisted of paired-end DNA reads (SRR4342133 and SRR4342129). These reads are stored in files referenced as $R1 and $R2, representing the forward and reverse strands of DNA, respectively. Trimming was crucial for removing adapter sequences and low-quality bases, ensuring that the reads used for assembly are accurate as well as clean.

MEGAHIT uses a **succinct de Bruijn graph **(SdBG) representation, which is meant to reduce the memory footprint of the assembly process compared to traditional de Bruijn graph approaches. It is well-suited for metagenomic projects when the dataset contains DNA from many organisms with variable abundance and differing grades of genome complexity.

For further fine touches to the assembly of my dataset, I specified a set of parameters that allowed MEGAHIT to optimize contig generation based on our read quality and expected genome characteristics. Specifically, the following parameters were used:

`megahit \
  -1 $R1 \
  -2 $R2 \
  -o /home/anirudh/GA_Lab/megahit_result --force \
  --kmin-1pass \
  --k-list 69,79,89`

This gave us the following outfil:
![image](https://github.com/user-attachments/assets/575707cc-d3c5-457c-8e87-a2bc81bfb4f2)

The **-1** and **-2** options designate the paths to the trimmed forward and reverse read files, $R1 and $R2, respectively. The --kmin-1pass flag tells MEGAHIT to perform a single-pass assembly starting at the minimum k-mer size, rather than iterating from small to larger k-mers. This approach sped up the assembly and was particularly useful when working with relatively clean and high-coverage reads, as is expected after quality trimming.

The --k-list parameter specifies the exact k-mer sizes MEGAHIT should use in the assembly process. Here, we chose k-mer lengths of 69, 79, and 89, which are appropriate for the read length and expected genomic complexity of our sample. Using multiple k-mers allows MEGAHIT to construct contigs with improved sensitivity and specificity. Smaller k-mers help assemble highly abundant or conserved regions, while the larger k-mers aid in resolving repetitive sequences and producing more accurate contigs.

The final output of the assembly is stored in a directory specified by -o, here labeled megahit_result. This directory contains the assembled contigs in a FASTA file (final.contigs.fa), along with assembly statistics and logs. These contigs were then used in downstream analyses.
![image](https://github.com/user-attachments/assets/67a9e99b-50fe-4404-b985-2de55cef5012)

Ref: https://www.metagenomics.wiki/tools/assembly/megahit/

## Genome Assembly evaluation (QUAST)

After assembling metagenomic DNA sequences using MEGAHIT, it was essential to assess the quality of the resulting contigs. QUAST (Quality Assessment Tool for Genome Assemblies) was used to provide detailed statistics for genome or metagenome assemblies. It helps determine the completeness, contiguity, and overall usability of the assembly.



![image](https://github.com/user-attachments/assets/2a3e3141-d14b-4f22-bf25-1b8ccf30067d)

The image indicates the contig statistics, assembly length, contiguity metrics, GC-content (48.23%) and assembly quality which is representative of 0 ambiguous bases; a good sign of base level quality.

Since these bacterioplankton cannot be cultured in laboratory conditions, traditional methods fall short in fully understanding their biology. However, through metagenomic approaches, it is possible to reconstruct their genomes directly from DNA sequences extracted from marine environments. This genome reconstruction provides valuable insights into their structure and function.

In this analysis, I was able to cluster assembled contigs into more than 800 distinct bins. MetaBAT2, relies primarily on two features: coverage and tetranucleotide frequency. Coverage reflects how frequently a DNA region appears in the sequencing data, giving an indication of its abundance within the sample. Meanwhile, tetranucleotide frequency examines the pattern of four-nucleotide combinations within the DNA. These patterns are often species-specific, making them useful for distinguishing between microbial genomes.

The total number of contigs assigned to these bins was 44,165, which is significantly fewer than the total of 326,165 contigs generated during the assembly. This disparity indicates that a large portion of the assembled contigs were not included in any bin. This may be due to factors such as short contig length or low sequence quality, which can limit the confidence of assignment.

Finally, the relatively small number of bins suggests that MetaBAT2 prioritizes bin quality over quantity and does not force the creation of bins unless sufficient evidence exists. To improve binning outcomes, especially in terms of quantity and completeness, it is beneficial to optimize the assembly process to generate longer, higher-quality contigs thus making more of the sequence data usable for binning.

## Binning (Metabat)

This is another important step through which assembled DNA sequences (contigs) are grouped into clusters that ideally represent individual microbial genomes. These clusters are called bins, and when of sufficient quality, they are referred to as metagenome-assembled genomes (MAGs).

MetaBAT2 (Metagenome Binning with Abundance and Tetranucleotide frequencies) is one of the most widely used binning tools. It’s fast, accurate, and designed specifically for shotgun metagenomic data. It helps researchers recover draft genomes from environmental samples without needing to culture the organisms in a lab.

`metabat2 -t 4 -i /home/anirudh/GA_Lab/megahit_result/final.contigs.fa -o /home/anirudh/GA_Lab/Binning/New_Binning_output -m 2500 --maxEdges 200 --maxP 92 --minS 60 -s 200`

Metabat uses coverage information derived from mapping the reads back to the assembled contigs and the contigs with similar coverage profiles across samples are likely to come from the same organism which is essentially helpful in differentiating between organisms with similar sequence composition (using abundance metrics). Similarly, the tetranucleotide frequence for sequence composition assessment provides the frequency of all possible combimnations of 4 nucleotides in each contig. These patterns are recognised as the fingerprints since different species exhibit distinct nucleotideusage biases. This binning helps identify individual organisms in complex microbial communities and forms the basis for reconstructing metabolic pathways, ecological roles and evolutionary relationships of microbes.

## Binning Evaluation (CheckM)

Once the bins are generated from the metagenomic assemblies, evaluation of their quality is essential before proceeding with downstream analyses like annotation and abundance mapping

![image](https://github.com/user-attachments/assets/6b02e8c5-bbb8-49fc-bf52-2fe4c01cdc47)

The code parameters are as folow:
`checkm lineage_wf \
    -x fa \
    -t 6 -f $CHECKM_OUT/checkm_summary.txt \
    --reduced_tree \
    "$BINS_DIR" \
    "$CHECKM_OUT"`

CheckM is intended to evaluate the completeness, levels of contamination and strain heterogeneity using a set of marger genes are are expectred to occuronly once per genome within specific microbial lineages.
lineage_wf runs the standard CheckM pipeline to assess completeness, contamination and taxonomy of bins. "-x fa" sets the file extension for the bin files as .fa. "-t 6" uses 6 threads for faster processing and "--reduced_tree" uses a simplified reference tree to reduce RAM and runtime

From the results of CheckM, I infer bin359 as having the perfect score with 0 contamination and a 96.5% completeness in bin quality followed by bin853 and then by bin366 with a slight contamination reported at 0.8% for the Euryarchaeota. bin32 and bin322 have extremely high contamination and are therefore unusable. a total of 60 bins are evaluated with 5 high quality bins and 10 medium quality bins. The numbers between the megahit and binning do not add up and its expected as the new bins contain a mix of high, medium and low quality bins with verying levels of coverage where some contigs originate from rare organisms or are simply just contaminants making them harder to bin.

## Annotations (Prokka)

Prokka is ideal for processing large batches of MAGs efficiently and reproducibly, making it a key tool in microbiome and environmental genomics studies which is why prokka is used here. Prokka provides us with an ability to predict ORFs using Prodigal and annotates the protein coding genes, tRNAs, rRNAs and rRNAs. This gives us results in .gff, .gbk, .faa, .ffn, .tbl and .txt formats

for reference the bin annotations are provided below for the high quality bins 359, 853 and 366.

![image](https://github.com/user-attachments/assets/e0d3250e-297f-42d6-9e70-484324e93ec1)
![image](https://github.com/user-attachments/assets/fce13c5a-d955-4541-92e8-9eae509879df)
![image](https://github.com/user-attachments/assets/a69f3772-b870-4a95-8f01-aef9bb754b2f)

The results acquired from prokka will be useful for later analysis and annotating results after abundance mapping.

## Phylogenetic Placement (GTDB-Tk)

Once I reconstructed the draft genomes (MAGs) through assembly and binning, the natural next step is to determine where each genome fits on the Tree of Life :). The goal is to classify each MAG taxonomical and place it within a reference phylogenetic framework. This allows me to understand the microbial diversity and its evolutionary relationship in the sample.
GTDB-Tk (Genome Taxonomy Database Toolkit) is a robust tool for assigning standardized taxonomy and phylogenetic placement of bacterial and archaeal genomes. It uses the Genome Taxonomy Database (GTDB)

![image](https://github.com/user-attachments/assets/608401b8-67ad-4bba-a4a5-e38c745a212e)

## HTseq and Expression Mapping (BWA)

BWA (Burrows-Wheeler Aligner) is typically used to map DNA or RNA reads back to a reference genome or bin. In the context of expression mapping, I used metatranscriptomic data and mapped them back to assembled metagenome bins to measure gene expression levels across the different organisms. This provides me with identification of genes that are actively transcribed, calculates the read coverage per bin as a proxy for the transcriptional activity to then feed into HT-Seq and featureCounts for gene level quantification.

![image](https://github.com/user-attachments/assets/9e95ceb5-31d1-48aa-b43f-7cd3662d84ce)

Here D1 and D3 are representative of the D-labelling from the oxygen regimen acquired from the same sampling campaign described in Gilles et al. 2015 where every station had an in situ dissolved oxygen measurement. The hypoxia threshold was met at ~62.5 umol/kg. D1 was measured at 132 umol/kg and D3 was below 62.5 umol/kg.

![D1 vs D3 expression mapping](https://github.com/user-attachments/assets/1da6173a-48f7-436f-a627-53af56b70cf3)

From the image here, it is evident that D1 conditions were less favorable either due to the oxic conditions or lack of substrates leading to an overall low expression of metabolic activity. D3 on the other hand appears to provide a more optimal redox condition allowing for the metabolic pathway to function effectively. Collectively these genomes were far more transcriptionally active in D3 environment than in D1. Ahead when we discuss the results of the metabolic pathway reconstruction, this becomes more relavant as at this stage we were only evaluation expression levels of each bin in different conditions.

In the code snippet attached below: "bwa mem" performs the alignment using "-t 4" for 4 threads and "samtools view -bS" converts the SAM files to BAM files which is followed by sorting and indexing.

![image](https://github.com/user-attachments/assets/247ac65e-a7e0-4882-82ac-d6e2442bb2c7)

HTSeq is a Python base software used to count RNAseq reads that overlap with genomic features described in a GFF annotation file. Its used in metatranscriptomic workflows to generate gene level expression counts from aligned RNA reads which are stored in BAM format files. Its purpose can be enumerated as to quantify RNAseq reads to each gene, generate raw count tables for the differential expression analysis and support bacterial RNAseq data

The code provided for htseq in the order from -f to {GFF_FILE} is to report the input in BAM format, sort the BAM by position, report RNAseq as stranded or unstranded, count the CDS sequences and use the ID attributes from GFF to group reads per gene.
The results are acquired in order of the ID and not by abundance.
A preliminary analysis of my top performing bin359 showed:
<img width="627" alt="bin359 expression D1vD3 prelim data" src="https://github.com/user-attachments/assets/b612211b-4ba3-44a9-9e2a-621cbc9825b9" />

Once i cleaned the ambiguous and unpaired the image was more refined, displaying the difference of expression between the samples collected in hypoxic and oxic conditions:

<img width="627" alt="bin359 Expression D1vD3" src="https://github.com/user-attachments/assets/ac592916-bade-43c0-ad4e-639e01a4fb1b" />

The same was observed for the other bins:

<img width="627" alt="bin853 expression D1vD3" src="https://github.com/user-attachments/assets/72be1a2f-1ace-41bc-afed-544558ee35f0" />
<img width="627" alt="bin491 expression D1vD3" src="https://github.com/user-attachments/assets/054ce576-10ca-46d8-963b-f2378fa756b9" />
<img width="627" alt="bin395 expression D1vD3" src="https://github.com/user-attachments/assets/054365bf-a511-40e1-b6c2-861bca90b2a2" />
<img width="627" alt="bin180 expression D1vD3" src="https://github.com/user-attachments/assets/b1692633-d28e-4ae1-9a6f-8e9d4e4b9596" />

## Abundance Mapping (BWA)

Similar to expression mapping (atleast in a large section of the code), we used BWA to estimate the abundance of reconstructed genomes by mapping the reads to the .fa files. By quantifying how many reads align to each bin we infer the relative abundance/activity of different organisms ina  microbial community. Below the average bin abundances for the chosen high quality bins were evaluated and presented:
![image](https://github.com/user-attachments/assets/dd9b36ad-4a4a-4a42-8c43-d95d8105e784)
The overall abundance was tabularised as follows to indicate prevalance of certain binned organisms over others.

The number of reads mapped to a bin reflects the genomic abundance of the DNA of that organism in the sample. The relative coverage (high/low) is representative of its activity in the genome. Bin286 and bin322 show the highest average abundance, with values of 13.82 and 10.84, respectively (This data shouldve been provided with D1 and D3 seperately however due to lack of time i have proceeded with presenting this result). These bins are likely among the most dominant or transcriptionally active organisms in the community, making them strong candidates for further functional and metabolic analysis; However, due to their known high levels of contamination they are not considered as key candidates. The other bins such as bin164, bin359 and bin853 show moderate abundance (~4–5), displaying a consistent but less dominant presence. 

This abundance distribution reflects a diverse microbial population where few taxa dominate the microbial hierarchy albeit with a contamination in bin322 and bin286, while others maintain a more moderate or niche-specific role. The fact that only a couple of bins show highly elevated abundance suggests these may represent core taxa involved in key ecological functions such as carbon degradation, sulphur cycling or nitrogen cycling which is especially relevant in hypoxic conditions (D3). The remaining bins, though less abundant, may still be functionally important.

This inference can help us draw further conclusions into the role of the sample in the microbial community and environment. The next analysis correlating abundance with expression (e.g. HTSeq or eggNOG-mapper results) will help determine which bins are both abundant and active, and which might be rare but metabolically significant.


## Metabolic Pathway reconstruction:


eggNOG-mapper is the functional annotation tool of choice here, it uses precomputed ortholog information from the eggNOG database which was used to acertain the assigned gene functions from nucleotide sequences. Since it is well-suited for annotating metagenome-assembled genomes (MAGs) and transcriptomes and since it is widely used in microbiome, metagenomics, and genome annotation workflows i used the eggNOG-mapper herein.

`emapper.py -i "$FAA" \
    -o "${OUT_DIR}/${BASENAME}_annot" \
    --cpu 4 \
    --itype proteins \
    --output_dir "$OUT_DIR"`

Using hidden Markov model (HMM) profiles and DIAMOND-based fast sequence alignment, eggNOG-mapper matches query sequences to orthologous groups, then transfers annotations based on the functional profiles of those groups. This includes KEGG Orthologs (KOs), COG categories, Gene Ontology (GO) terms, EC enzyme numbers, and more. It provides both high-level pathway information and specific gene function predictions, enabling downstream metabolic pathway reconstruction and gene enrichment analysis. [EggNOG-mapper](https://github.com/eggnogdb/eggnog-mapper/wiki)

The output of eggNOG-mapper included a comprehensive tab-delimited .annotations file, where each row corresponds to a predicted gene. Columns contain query names, best-matching orthologs, taxonomic level of assignment, and functional annotations such as KO terms, COGs, GO categories, and EC numbers. These outputs can be directly used to associate genes with known biological processes or pathways. These annotations were merged with gene expression data (e.g., from HTSeq) to link functional potential with transcriptional activity, revealing which pathways are most active under different environmental conditions.

![image](https://github.com/user-attachments/assets/a6a9b83f-acd0-4950-bd4c-bf06059a6fde)

From this list of upregulated orthologs it was now evident that a majority of the upregulated orthologs were associated with different stages of the metabolic pathway. Noteworthy mention, that a majority of the genes were associated with Cytochrome c synthesis and protonation steps of the metabolic cycle. ortholog K11784 was associated with cyclic dehypoxanthinyl futalosine synthase and K07250 was associated with the Propanoate metabolism as 4-aminobutyrate aminotransferase. Additionally, many orthologs were associated with DNA excision and damage repair, namely: K03703 and K03553. The other orthologs identified are largely associated with amino acid metabolism, translation and ribosomal transport.
K03703 stood out from the large cluster of orthologs as it was found in bin359 and in bin853. Upon further investigation, it was evident that K03703 which was an excinuclease ABC subunit C, which is a critical component in the DNA repair systems in Bacteria is found in hypoxic cells, wherein the activity of the UvrC subunit, a component of the excinuclease ABC enzyme, is likely influenced by the altered cellular environment. i.e. hypoxic conditions. UvrC doesn't directly bind to the damaged DNA, it instead plays a crucial role in recognizing the UvrB-DNA complex and making incisions on either side of the lesion.


## Conclusion

By combining high quality bins, read-based expression (HTSeq) quantification, and functional annotation using eggNOG-mapper—I was able to identify clear patterns of transcriptional upregulation in D3 (hypoxic) samples compared to D1 (oxic). Genes associated with KEGG orthologs involved in anaerobic respiration, organic matter degradation, and stress response pathways showed a marked increase in activity under hypoxic conditions. In correlation to the study by Thrash et al. 2017, Bins affiliated with Gammaproteobacteria (Chromatiales, Arenicellales), Marinisomatota, and Planctomycetota were identified and an increased expression level of CAZymes and terminal reductases, indicate active involvement in toxic subtrate turnover and redox-driven energy metabolism. My expression analysis confirmed low activity of Actinobacterial lineages in D3, supporting the conclusion that oxygen-rich specialists become less transcriptionally active in mid and sub oxic zones, while anaerobic lineages dominate the community’s metabolic output. This aligns well with the reference paper's observation that "metabolic plasticity" is a key trait among dominant taxa in the dead zone.

Genome annotations allowed us to understand the presence of multiple unclassified lineages with previously unknown role, each with a distinct metabolic role relavent to the oxygen depleted marine zone. The metabolic roles pertaining to the sylfur cycling and hydrocarbon degradation were not discussed in this section of my analysis but would form a crucial base for further study by correlating the phylogenetical placed MAG's against the HTseq data which could give further insight into the nutrient cycling in the environment and between the bacteria. atleast 8 different bacterial groups and 3 archea were observed. Hypoxia drives the selection for microbes in this environment and the microbes capability and adaptability to alter respiration determines its survivability. Unfortunately, a large proportion of contigs were left incompletely linked. Future work would entail the incorporation of long read data with multiple binning tools for improved MAG classification.

In sum, my study highlights how metagenome and expression based analysis reveals functional transitions between oxic and hypoxic states. And, this also confirms that the microbial community is not merely surviving in low-oxygen conditions, but is actively transforming nitrogen, sulfur, and carbon in its environment, contributing directly to the maintenance and progression of seasonal hypoxia in the Gulf of Mexico.
