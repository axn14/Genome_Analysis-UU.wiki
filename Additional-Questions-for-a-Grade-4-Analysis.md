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
2. How important is read preprocessing for downstream analyses and why?
3. What can generate the “fails” in FastQC that you observe in your data? Can
these cause any problems during subsequent analyses?
## Reads preprocessing
4. How many reads have been discarded after trimming?
5. How can this affect your future analyses and results?
6. How is the quality of your data after trimming?
7. What quality threshold did you choose for the leading/trailing/slidingwindow
parameters, and why?
## Genome and Metagenome Assembly
8. What are the k-mers? What are the problems and benefits of choosing a
small or a large k-mer?
9. Some assemblers can include a read-correction step before doing the
assembly. What is this step doing?
Annotation
10. How many features of each kind are detected in your contigs? Do you detect
the same number of features as the authors? How do they differ?
11. How many genes are annotated as ‘hypothetical protein’? Why is that so?
How would you tackle that problem?
## Binning evaluation
12. What is the difference between the estimates of “contamination” and
“heterogeneity”?
13. Is it useful to have a rough ID of your assembled genome? Why?
## Homology search
14. What is the e-value and the bitscore? How do they relate to your database’s
size? Do we expect low or high values of e-values and bitscores for the best
blast matches?
## Mapping
15. What can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
16. Why can there be reads that don’t align to genes? How does that relate to the
type of sequencing data you are mapping?
## Expression analyses
17. What effect and implications does the p-value selection have on the
expression results?
18. What is the q-value and how does it differ from the p-value? Which one
should you use to determine if the result is statistically significant?
19. What would you do to increase the statistical power of your expression
analysis?

*(End of Document)*

