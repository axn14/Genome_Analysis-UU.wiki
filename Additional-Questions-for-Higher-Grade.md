# Additional Questions for a Grade 4 Analysis

---

## Reads Quality Control
1. What is the structure of a FASTQ file? How is the quality of the data stored in
the FASTQ files and how are paired reads identified?
- The Fastq files were acquired with .fq.gz filetype and is defined by a quality score Q for corresponding bases in the sequence returning a base call error probability. The sample is read in paired end reads or with FastQ mates which onventionally distinguish between the two, in this case using a header convention that uses "/1" and "/2" to indiscate forward and reverse direction of reads. Thge "bwa mem" uses these markers to keep the two ends properly sync'ed through alignment and quantification.

2. What is read preprocessing?
- Reads preprocssing refers to a set of steps that are followed to apply the raw sequencing reads (the .fq.gz) files before being fed into downstream analyses for assembly and mapping. This is a quality control step to trim the sequence of unwanted extras such as the addapter which can affect the interpretation of quality of the sequence. Most modern sequencers like Illumina often include adapter and poly-A tailing for identification and seperation which can result in large quantities of artifacts. Preprocessing eliminates these sections of the sequence to improve quality by adapter trimming, quality trimming and filtering by length. Additionally, they also filter out contaminants and do error corrections which gives us clean reads for uniform high per-base quality reads with minimal contaminants. These can be visualised from the .html files acquired.

3. What parameters are of interest when looking into read quality?
- Since is this case FastQC was used, it would be useful to discuss the parameters that are of interest from FASTQC. It is noteworthy to mention a few key metrics, namely per-base sequence quality, per base reads quality scores, sequence length distribution, per-base N content, per sequence GC content, adapter levels, overrepresented sequences and duplicate levels. After FASTQC, scanning the resulting report.html file provides a clear understanding (as displayed in the previous section "FastQC-trimmomatic" to clearly visualise the quality of our reads.

## Genome and Metagenome Assembly

4. What does it mean to assemble genomic reads and what should the output
be?
- A genomic assembly contains millions of short DNA reads from the sequence and ligating (stitching) them back together to form long contiguous sequences (contigs) that in the most ideal sense, reconstruct the original genome. I used megahit for my assembly steps which uses an K-mer centric approach wherein it breaks every read into all its k-length words. It then used the de-Brujin graph that uses each of the k-mers as nodes in the reconstruction. The graph is cleaned for low covcerage k-mers which arise either from errors in sequencing or from other miscallaneous outputs including as one article suggests, from being left out. The overlaps are matches and the unambiguous paths form the contigs.
- The final output file is a large contigs.fa file which is over 286Mb long and each entry was a contiguous stretch of assembled sequences which Megahit was confident about along with a contig length (N) size marker. Additional metrics included the N50/N90 score which indicate the assembly statistics wherein the length is >50% or >90%. A high N50 score means that a relatively large number of contiuguous assemblies were formed. The total bases should be within the 10% threshold of the target genome size. The importance of this step is further highlighted when we ran Quast and CheckM.

5. What information can you get from the plots and reports given by the
assembler (if you get any)?
- The following output was qcquired using Quast:
![image](https://github.com/user-attachments/assets/18c9c446-44f4-47d7-ae4a-af39c9a56d5f)

The quast output was run on the results from Megahit and reverts a total understanding of the number of contigs in each length parameter, the largest contig size, the number of assemble bases from >0bp in length, the GC% of content, number of mismatches, where half the assembled bases lie in contigs (N50=~1.3Kb) and the largest coverage (N90=~30Kb).

6. What intermediate steps generate informative output about the assembly?
- In addition to the data generated from Megahit which gave me details on contigs statistics indicating contiguity and fragmentation, read mapping from BWA assess the alignment rates anc coverage uniformity to identify missassemblies. In addition to BWA which was used for expression mapping as well as abundance checks, MetaBAT, Quast, CheckM and GTDB-Tk were used for binning, quality metric checks, completeness and contamination evaluation, and for taxonomic classifications respectively.

7. How many contigs do you expect? How many do you obtain?
- I expected 100-1000 contigs and received approximately 1269 N50 contigs 

8. What are “contigs”, “unitigs” and “scaffolds”?
- Contigs are contiguous sequences which are uninterrupted stretches of a DNA sequence formed from overlapping reads. These are formed by merging overlapped reads. unitigs are unambiguous contiguous sequences that are derived from unique and unambiguous paths in an assembly. In comparison to contigs, these are shorter yet simpler contiguous sequences. Scaffolds on the other hand are ordered and oritented contiguous sequences which are linked by additional informations such as the paired end reads. These are the longest of the three mentioned and are much more complex.

9. Do you expect the same result between different assemblers, for the same
data?
- No, i dont expect different results from the same assembler however after running the same assembly algorithm multiple times i notice minor changes in the contig sizes and contigs lengths that it detects. No two results returned identical.

10. What does it mean that coverage of a genome is 98% at depth of 40X?
- A Genome coverage of 98% at 40X depth means that 98% of the reference genomes base are represented in the assembly while the remaining 2% are not owing to either GC repeats or other structural complexities. The 40X depth on the other hand means each base on average, in the covered regions was sequenced 40 times providing a high confidence on the base accuracy. whilew the 98% is great for bacterial study the remaining 2% poses a significant proportion of biologically important sequences.

## Assembly Evaluation

11. Would you expect to see other letters than A, T, G, C in the DNA sequence of
an assembly? If so, what would they mean?
- Yes, other letters were encountered in the sequences such as N which indicates unknown bases, R(R,Y,S,W,K,M) which indicate degenerated bases, B(B,D,H,V) indicates a larger ambiguity of bases from high uncertainity and, lower case a,t,g,c indicates soft masked repeats or transposable elements.

12. What are the measures that we can use to summarize the quality of an
assembly? Name and explain at least three
- The following are the three quality assessment tools for assembly: L50/N50, CheckM and Quast.
L50/N50: provides the length of the shortest contig within the top 50% of total assembly sizes while L50 indicates the number of contigs required to reach 50% of the total assembly size.
CheckM assess the presence of evolutionarily conserved genes in the species and reports a percentage of completeness and duplication.
Quast is a more localised tool that identifies missassemblies by aligning the reference to the contigs
---

## Binning

15. Metabat uses information about the contig coverage and tetranucleotide
frequency to classify contigs into bins. What are they?
- Metabat uses contig coverage and k-mer composition (tetranucleotide frequency) classifications to classify the contigs into genome bins which display them as putative microbial genomes from the larger metagenomic data. Contig coverage reflects the abundance patterns across the multiple samples thus helping us to group contrigs which are likely originating from the same organism. From these two features we get our MAG's which are the metagenome assembled genomes.

16. Check how many contigs you have in your metagenome assembly. And look
at how many contigs are in your bins.
a. Do the numbers add up?
- The number of total contigs were 146,770 as taken from the "# contigs" row but not all contigs were binned as many bins had a completeness of less than 10% which might indicate a poor capture of contigs.

b. Is this expected? What does it mean?
- Some of the bins had a very high contamination despite having a 100% completion indicating really severe binning errors from merging multiple genomes while there are some bins that have less than 30% completion indicating a partial genome. I wasnt expecting this but after CheckM which becomes relavent in the next step i realise the original low N50 with 1269bp was behind the low quality binning, leaving many contings unbinned.

---

## Binning Evaluation

17. How does CheckM estimate the completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and
contamination of your genomes?
- CheckM uses lineage specific markers from a database to evaluate completeness. For each genome bin, it identifies how many essential single gene copies are present. The same marker genes are then used to assess repeats to identify duplicates which indicate cross-contamination. This is measured as a ratio of the number of duplicated markers by the total number of markers. 
-While this can indicate levels of conservation and completeness of bins, the accuracy of the binning depends solely on the quality of the markers used for the organisms lineage so novel microbes would lack a reference and thus indicate a larger misbinning. Additionally, fragmented contigs may split the markers causing a drop in reporting of completeness. finally, the biggest drawback is that foreign genes can be flagged as contamination disregarding the possibility of horizontal gene transfer. Broadly, it can be states that strain heterogeneity can be mistaken for contamination as was found in the top 2 performs in my binning methods.

---

## Annotation

18. What is the difference between structural and functional annotation?
-structural annotation refers to the identification of where genes and other features are located (ORF's, rRNA,tRNA repeat regions) in the genome. Functional annotations on the other hand assign biological meaning to the strcturally annoted features,thereby predicting not just its role but also the pathways and associated orthologous groups.

19. What types of features are detected by the software? Would you trust the
prediction of some features over others and why?
- structural features identify the CDS, tRNAs, rRNAs and other repeating regions in the genome while functional features relate to the KEGG orthologs and GO terms.
- Overall, yes i trust the prediction as it is proven to have a high confidence of HMM hits. I am not so certain for when it encounters hypothetical and experimental proteins (DUF labelled)

20. Why is it more difficult to do the functional annotation in eukaryotic genomes?
- Eukaryotic genomes are much more complex since they contain introns and exons making prediction of genes much harder from a structural annotations perspective. Additionally, one gene can produce multple proteins using mRNA isoforms which complicates function prediction. Eukaryotic genomic sequences evolve much more rapidly and are far less conserved across a taxa while prokaryotes have more complete and manually curated pathway databases which makes it easier for database searches.

---

## Phylogenetic Placement

24. How precise are the taxonomic IDs you got?
-atleast 80% of the IDs were acquired from the GTDB-Tk process. There were multiple NA cells and this could be due to poor binning or incomplete MAGs, or even with no close reference to exist in the GTDB database.

a. How could you improve them?
- During my initial check when i got poor Bins with high contamination, i tried using refineM to increase completeness and reduce contamination. This was not needed later as i changed the parameters of my binning which gave me better bins. But a another steps i would take to improve bins would be to manually inspect my marker genes using CheckM.

b. What are the implications of erroneous IDs to the analyses?
- Poor ID's could result in bin misclassification which would lead to incorrect inferences regarding the metabolic roles on the assumed taxonomy and incorrect ecological inferences from the misinterpreted expression profiles. Additionally, erroneous IDs would result in downstream mapping errors.

---

## Mapping

25. What are SAM files and what information can we find in them? How are BAM
files different from SAM files and why do we always want to have BAM
instead of SAM files?
- SAM files (sequence alignment map) is a .txt file that stores alignment information between the reference genome and sequence reads. It includes several details such as the read name, map quality (MAPQ), mapping position and strand, reference contig ID, read orientation and paired end info, etc. BAM files are compressed versions of SAM files which are much smaller and faster to read. These are essential for IGV and htseq-count.

26. What percentage of your reads map back to your contigs? Why do you think
that is?
- An average of 8% reads map back to my contigs for all the selected bins. This is likely due to contamination and fragmented assembly. It could also be due to poor quality bin reads.

27. What do you interpret from your read coverage differences across the
genome?
- I received a read coverage which was low and uneven, i suspect this is the case due to strain heterogeneity playing a role in addition to the contamination. Despite having high completeness at 100% for some bins, i had a contamination in some samples reported at 350-400

---

## Read Counting

29. In the metagenomics project, the data doesn’t offer enough statistical power
for a differential expression analysis. Why not? What can you still tell from the
data only from the read counts?
- I didnt use any known biological replicates in my analysis to estimate within group variability. I was able to, at any given stage use a single sample in oxic and hypoxic conditions to test whether the observed expression differences are reproducible or plain noise. Since this was a metagenomic project, it covers multiple species which dilutes the results to sparse counts per gene which makes variance estimates unreliable. I cannot identify false positives or false negatives in this analysis.
- From the raw read counts, i can estimate a broad trend in expression between the genes within a bin using log2 fold changes. I could gather functional insights using the same log2 fold changes in genes related to dentrification and sulfur reduction which is biologically relavant. I can still recreate a pathway by mapping the highly expressed genes to KEGG pathways

30. What is the distribution of the counts per gene (plot a histogram of read
counts per gene)? Are most genes expressed? How many counts would
indicate that a gene is expressed?

![image](https://github.com/user-attachments/assets/a08555eb-85aa-4885-b082-bb926a7b9d70)

- A vast majority is lowly expressed with only about 30 genes that are highly expressed in hypoxic condition. A threshold count >100 indicates strong expression and a biologically active state but anything >5 is detected even if as weak expression.

![image](https://github.com/user-attachments/assets/dc766695-6620-4e05-b85f-c18491626ecf)


---

# To get a 5:
## Reads quality control
1. How is the quality of your data?
- The raw RNA data had higher level of uncertainity as shown below:

![image](https://github.com/user-attachments/assets/3092a132-d351-4729-9ed7-da31c2c02ab2)

- However, after trimming the quality of the data was far improved as shown below:

![image](https://github.com/user-attachments/assets/40310f7f-a8cb-404f-a6c0-b90906f4ee06)

- So based on the FastQC reports the quality of my data can be considered as high. Per-base quality scores were mostly above Q30, which is indicative of high-confidence base calls. However, it is typical with Illumina reads, that there's a noticeable drop in quality toward the 3' ends of the reads. This was addressed during preprocessing through adapter removal and quality trimming using Trimmomatic. The adapter content flagged by FastQC was significant in the raw reads but was effectively removed after trimming. GC content was distributed well and fell within the expected range for mixed microbial communities suggesting no obvious contamination. Sequence duplication levels were within a moderate range, consistent with a diverse community and decent library complexity. 

![image](https://github.com/user-attachments/assets/3fcae699-694f-4ddf-a85e-a3d62399144a)


Finally, overrepresented sequences and low-complexity k-mers were identified pre-trimming but resolved post-QC.

2. How important is read preprocessing for downstream analyses and why?
- Read preprocessing is important in any sequencing piepline, especially here considering it is a metagenomic project where complexity was high and errors would have a domino effect on the results downstream. Preprocesiing in this regards helped ensure that the reads entering assembly, binning or mapping are of sufficient quality to yield meaningful results. In my data, trimming removed low quality 3' ends and adapter contamination from the libraries, both of which could introduce artifacts and artificial overlaps during assembly.

3. What can generate the “fails” in FastQC that you observe in your data? Can
these cause any problems during subsequent analyses?
- Typically, "Fails" in the FastQC step would be those metrics that fell outside the requisite thresholds. In my dataset, the untrimmed RNA reads showed "fails" in the per-base sequence content, sequence duplications, overrepresented sequences and adapter content. yes, failing to address some of these fails early on could cause misinterpretation of data giving false reads during mapping and phylogenetic placement steps as the bases would be binned incorrectly.

## Reads preprocessing
4. How many reads have been discarded after trimming?
- For just one sample, over 470,378bp of reads were discarded post trimming which accounts for nearly 36% of the sequence length.

5. How can this affect your future analyses and results?
- While trimming is essential to remove low-quality bases and adapters, losing such a substantial portion of data reduces overall sequencing depth, which can in turn lower assembly quality, fragment contigs, and limit the recovery of low-abundance genomes. In expression analysis, fewer reads can reduce sensitivity for lowly expressed genes making it harder to distinguish true biological variation from noise. However, keeping poor quality reads could introduce significant problems such as misassemblies or false annotations, in hindsight, this trade-off was necessary.

6. How is the quality of your data after trimming?
- After trimmomatic, nearly all quality metrics passed except for warning signs given for the metrics associated with sequence duplication levels, overrepresented sequences, per tile sequence composition and sequence length distribution. Since none had failed the sequence quality is acceptable to proceed for binning. The FastQC wiki mentions that minor warnings re common in biological datasets and "may not" hinder analysis depending on the context of the analysis.

7. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?
- I used Leading:3 \ Trailing: 3 \ SlidingWindow:4:15 which was for trimming the bases from the start of each read if below a quality score of Q3, trim bases from the end of each read below Q3 and to scan the reads in a sliding window of 4 bases that terminate when the average Phred score in the window falls below Q15. I used these as it was the suggested frame and because it isnt as aggressive to discard high quality data. Higher degradation would need higher cutoffs.

## Genome and Metagenome Assembly
8. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer?
- K-mers are a substring of length k that are extracted from a sequence. These K-mers are what allow us to build a de Brujin graph which Megahit uses to reconstruct the genomes from the short sequencing reads. Small k-mers are better for assembling low abundance reads and have a higher sensitivity for fragmented genomes which in turn increases the graph's complexity however this increases the risks of missassemblies due to repeat K-mers. A large K-mer is better for known and documented long read sequences saving time and resources for repeat resolutions anc cleaner assemblies.
For my analysis i used k=3: '--k-list 69,79,89'

9. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing?
- The read-correction step in genome assembly is where the assembler tries to identify and fix sequencing errors in the raw reads before building the assembly graph. Megahit (as i have used) does not include a read-correction step under teh assumption that they are high quality reads.

Annotation
10. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?
- Each Prokka bin output provides me with 5-6 parameters in addition to a base organism title which includes number of contigs, number of bases, CDS (in bp), rRNA, tRNA and tmRNA. an example of my prokka output for bin359 is shown below.

![image](https://github.com/user-attachments/assets/12c63e20-270c-43f4-9113-9ba141bfbd12)

My selected features were different from those of the author as Thrash et al. detects over 20 high quality bins owing to a much lower start point for k-mers and larger number of K mers in comparison. The author had lesser contamination reported in the high completeness bins. Additionally, Thrash et al may have used a custom pipeline while i used Prokka and later eggNOG-mapper for annotation. largely the number of tRNAs and CDS fell within a similar range as that of Thrash et al.

11. How many genes are annotated as ‘hypothetical protein’? Why is that so?
How would you tackle that problem?
- A list of the number of "hypothetical proteins" is provided below:

![image](https://github.com/user-attachments/assets/a40634dc-3d9d-4c7b-82dd-3c385a1e92cf)

- This is likely because a) lack of significant matches in databases, b) since many of the bins come from poorly characterized taxa or c)incomplete databases
- To tackle this, i used eggNOG-mapper (which was intended for metabolic pathway reconstruction) which provided me with a little more insight into what their functional role might be or where they were acquired from. Additionally, HTseq data is relavant here as hypothetical proteins that express highly might have a strong biological role even if the function is yet unknown.

## Binning evaluation
12. What is the difference between the estimates of “contamination” and
“heterogeneity”?
- Contamination is reported using marker genes from multiple organisms. These are redundant and when a MAG contains multiple single copy marker genes, CheckM detects these and reports them as a contamination. Strain heterogeneity on the other hand is a measurement of strain variations present within bins. This is indicative of strain difversity to prove that these organisms are not completely identical. 

13. Is it useful to have a rough ID of your assembled genome? Why?
- Yes, having a rough ID of my assembled genomes is beneficial as i can infer potential ecological roles based on the identified lineages which then allows me to compare abundance and activity. Each ID is associated with a taxonomic group which allows me to understand its role, for example: In this paper, to identify the impact of the environment (hypoxic dead-zone), metabolic potential (aerobic vs anaerobic respiration) and habitat preference (oxic vs hypoxic). This allowed me to expand my understanding of the expression of the Nitrospinota (chromatiales) which prefer hypoxic conditions due to denitrification or the Gammaprotobacteria which is diverse but fuels the sulphur cycle and they collectively play a role in the dead-zone further.

## Homology search

14. What is the e-value and the bitscore? How do they relate to your database’s
size? Do we expect low or high values of e-values and bitscores for the best
blast matches?
- I did not use homology search in my research and analysis. but e-values and bitscore are metrics to evaluate how well a query sequence aligns with a reference sequence in the databse (example: BLAST). Bitscore measures quality while e-value estimates the number of alignments expected based on probability of chance occurance.

## Mapping
15. What can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
- Based on metatranscriptomic analyses performed, there are several factors that can influence poor mapping of mRNA reads. A few noteworthy mentions are:
1. incomplete genome assemblies
2. Errors in annotation (start/stop errors)
3. Contamination
- I worked on prokaryotes and know that unlike eukaryotes, prokaryotes do not have introns, the sequences contain a single transcript for each gene and prokaryotes do not contain polyadenylated ends while mapping eukaryotes requires the awareness of introns, they are much more complex and contain multiple repeat regions and polyadenylated ends. Additionally, most tools that i used such as BWA are not suitable for eukaryotes. mapping failures in prokaryotic projects would usually stem from incomplete assemblies, bin misalignments or gaps in annotation.

16. Why can there be reads that don’t align to genes? How does that relate to the
type of sequencing data you are mapping?
- Reads can fail to align in MAG's due to unannoted regions or genes that were not included in the .gff file. It could also be due to either poor read quality or if the reads were from unassembled organisms. Something i covered in the "Results discussion" section of this Wiki also talks about how HGTs could also be the cause of a misalignment of reads.
- For my metagenomic project, the reads may fail for the DNA if the reference biuns are incomplete or in the case of RNA, if the reads originate from contaminated transcripts.

## Expression analyses
17. What effect and implications does the p-value selection have on the
expression results?
- I used HTseq which unlike DESeq2 did not give a seperate p-value but regardless the p-value is indicative of the significance of which genes are differentially expressed. Under the null hypothesis, there would be no difference between the conditions however a p-value>x, where x is the predetermined threshold of significance would imply that a gene's expression did not occur by chance. This is important as it would have helped me draw a more robust biological conclusion.

18. What is the q-value and how does it differ from the p-value? Which one
should you use to determine if the result is statistically significant?
- The q value is meant to inform on the proportions of false positives i could expect to encounter. The Q-value is calculated using false discovery rates (FDR). q value is also referred to as the adjusted p-value.

19. What would you do to increase the statistical power of your expression
analysis?
- Something my project lacks is the availability of biological replicates but if i had those i would be able to run intra-bin variations beyond just D1 and D3 checks (i.e hypoxic vs oxic per bin). I would increase the read depth if possible to cover more low expressed genes and remove the low count genes from my abundance analysis to improve the statistical strength of my results.

**please note that Expression Analysis was not a part of my research but I have tried to answer the theoretical elements of the section as best to my knowledge**

*End*

