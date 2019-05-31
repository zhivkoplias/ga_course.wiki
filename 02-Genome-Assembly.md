**Genome assembly questions**
> - What is the difference between a ‘contig’ and a ‘unitig’?
> - What is the difference between a ‘contig’ and a ‘scaffold’?
> - What are the kmers? What kmer(s) should you use? What are the problems and
> benefits of choosing a small kmer? And a big kmer?
> - What do measures like N50, N90, etc. mean? How can they help you evaluate the
> quality of your assembly? Which measure is the best to summarize the quality of
> the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
> - Some assemblers can include a read-correction step before doing the assembly.
> What is this step doing?
> - How different do different assemblers perform for the same data?
> - Can you see any other letter appart from AGTC in your assembly? If so, what are
> those?

**Untig** is a consensus sequence for set of overlapping reads that together spell a unique common sequence (up to repeat boundaries), and don't overlap fragments with sequences that dispute, or contest, the common sequence. **Contig** is an ordered set of untigs with repeats that are determined based on the depth difference.

**Scaffold** is a maximal set of contigs in a layout that are connected together by mate pair reads. Scaffold contains gaps between contigs, but from mate pairs we know how long these gaps are.

**K-mers** are the all possible short DNA fragments (words) that are present in particular DNA sequence. As for assembly, it's hard to tell which K-mer size is better, as it is determined by read quality, genomic content, and size of the genome. The default k-mer size in for example SPAdes is 34, but advanced bioinformaticians can try changing it to improve the assembly. Decreased k-mer size will lead to the bigger number of contigs, but at the same time more reads will be assembled. Increasing k-mers size would give a smaller number of contigs, but more reads will be disregarded as it's harder to find a consensuns if you overlap bigger words.

**N50** or N90 is a measurment that is used to evaluate the assembly quality. To mearure N50 first you need to order your contigs by size. N50 would be the size of the smallest contig (if you start from the largest one) with which you cover more than 50% of your genome. 

- What information can you get from the plots and reports given by the assembler (if
you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- How does your assembly compare with the reference assembly? What can have
caused the differences?
- Why do you think your assembly is better/worse than the public one?

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Project-Plan-Assembly.png)

Bla-bla

1. Canu assembly
2. Spades Assembly.
3. Pairwise-comparissons with Quast.
4. Manual corrections.
5. Final assembly.

Assembly assessment: with the reference genome (chromosome + 6 plasmids)

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Final-Assembly-Overview.png)