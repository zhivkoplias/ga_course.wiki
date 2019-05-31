**Genome assembly questions**

- What information can you get from the plots and reports given by the assembler (if
you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the kmers? What kmer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big kmer?
- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
- How different do different assemblers perform for the same data?
- Can you see any other letter appart from AGTC in your assembly? If so, what are
those?

To think about:
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have
caused the differences?
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Project-Plan-Assembly.png)

Bla-bla

1. Canu assembly
2. Spades Assembly.
3. Pairwise-comparissons with Quast.
4. Manual corrections.
5. Final assembly.

Assembly assessment: with the reference genome (chromosome + 6 plasmids)

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Final-Assembly-Overview.png)