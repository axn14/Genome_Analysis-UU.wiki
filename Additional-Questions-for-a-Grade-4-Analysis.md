# Additional Questions for a Grade 4 Analysis

Here are the extra questions you can address in your Wiki.  
Simply fill in your answers below each question!

---

## Reads Quality Control

**Q1.** What is the structure of a FASTQ file? How is the quality of the data stored in  
the FASTQ files and how are paired reads identified?  
**Answer:** 

**Q2.** What is read preprocessing?  
**Answer:** Preprocessing removes or trims problematic portions of reads such as adapters or low-quality bases to improve assembly accuracy. Example: Trimmomatic.

**Q3.** What parameters are of interest when looking into read quality?  
**Answer:** Per-base quality scores (PHRED scores), Adapter contamination, GC content, Sequence length distribution and Presence of ambiguous bases (N)

---

## Genome and Metagenome Assembly

**Q4.** What does it mean to assemble genomic reads and what should the output be?  
**Answer:** Genome/metagenome assembly involves taking short sequencing reads and stitching overlapping regions together to form longer contiguous sequences (contigs). Usually received as a FASTA output file. (final.contings.fa)

**Q5.** What information can you get from the plots and reports given by the  
assembler (if you get any)?  
**Answer:** Summaries of contig lengths, Coverage data, contig coverage distributions, Log files regarding K-mer usage, iteration logs and memory usage.

**Q6.** What intermediate steps generate informative output about the assembly?  
**Answer:** _[Write your answer here]_

**Q7.** How many contigs do you expect? How many do you obtain?  
**Answer:** _[Write your answer here]_

**Q8.** What are “contigs”, “unitigs” and “scaffolds”?  
**Answer:** _[Write your answer here]_

**Q9.** Do you expect the same result between different assemblers, for the same  
data?  
**Answer:** _[Write your answer here]_

**Q10.** What does it mean that coverage of a genome is 98% at depth of 40X?  
**Answer:** _[Write your answer here]_

**Q11.** Would you expect to see other letters than A, T, G, C in the DNA sequence of  
an assembly? If so, what would they mean?  
**Answer:** _[Write your answer here]_

---

## Assembly Evaluation

**Q12.** What are the measures that we can use to summarize the quality of an  
assembly? Name and explain at least three.  
**Answer:** _[Write your answer here]_

**Q13.** How does your assembly compare with the reference assembly? What could  
have caused the differences?  
**Answer:** _[Write your answer here]_

**Q14.** Do you think your assembly is better/worse than the public one?  
**Answer:** _[Write your answer here]_

---

## Binning

**Q15.** Metabat uses information about the contig coverage and tetranucleotide  
frequency to classify contigs into bins. What are they?  
**Answer:** _[Write your answer here]_

**Q16.** Check how many contigs you have in your metagenome assembly. And look  
at how many contigs are in your bins.  
  1. Do the numbers add up?  
  2. Is this expected? What does it mean?  
**Answer:** _[Write your answer here]_

---

## Binning Evaluation

**Q17.** How does CheckM estimate the completeness of your genomes? And the  
contamination values? Do you think this reflects the actual completeness and  
contamination of your genomes?  
**Answer:** _[Write your answer here]_

---

## Annotation

**Q18.** What is the difference between structural and functional annotation?  
**Answer:** _[Write your answer here]_

**Q19.** What types of features are detected by the software? Would you trust the  
prediction of some features over others and why?  
**Answer:** _[Write your answer here]_

**Q20.** Why is it more difficult to do the functional annotation in eukaryotic genomes?  
**Answer:** _[Write your answer here]_

**Q21.** How can you evaluate the quality of the obtained functional annotation?  
**Answer:** _[Write your answer here]_

---

## Homology Search

**Q22.** What available variants of Blast+ are out there and what type of  
query/database do they use?  
**Answer:** _[Write your answer here]_

**Q23.** How relevant is the output format that you choose?  
**Answer:** _[Write your answer here]_

---

## Phylogenetic Placement

**Q24.** How precise are the taxonomic IDs you got?  
  1. How could you improve them?  
  2. What are the implications of erroneous IDs to the analyses?  
**Answer:** _[Write your answer here]_

---

## Mapping

**Q25.** What are SAM files and what information can we find in them? How are BAM  
files different from SAM files and why do we always want to have BAM instead of SAM  
files?  
**Answer:** _[Write your answer here]_

**Q26.** What percentage of your reads map back to your contigs? Why do you think  
that is?  
**Answer:** _[Write your answer here]_

**Q27.** What do you interpret from your read coverage differences across the  
genome?  
**Answer:** _[Write your answer here]_

**Q28.** Do you see big differences between replicates?  
**Answer:** _[Write your answer here]_

---

## Read Counting

**Q29.** In the metagenomics project, the data doesn’t offer enough statistical power  
for a differential expression analysis. Why not? What can you still tell from the data  
only from the read counts?  
**Answer:** _[Write your answer here]_

**Q30.** What is the distribution of the counts per gene (plot a histogram of read  
counts per gene)? Are most genes expressed? How many counts would indicate that  
a gene is expressed?  
**Answer:** _[Write your answer here]_

---

## Expression Analyses

**Q31.** If your expression results differ from those in the published article, why could  
it be?  
**Answer:** _[Write your answer here]_

**Q32.** How do the different samples and replicates cluster together?  
**Answer:** _[Write your answer here]_

**Q33.** How did you sort your differential expression results? Why?  
**Answer:** _[Write your answer here]_

**Q34.** Do you need a normalization step? What would you normalize against? Does  
DESeq do it?  
**Answer:** _[Write your answer here]_

---

*(End of Document)*

