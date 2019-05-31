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

**Scaffold** is a maximal set of contigs in a layout that are connected together by mate-pair reads. Scaffold contains gaps between contigs, but from mate pairs we know how long these gaps are.

**K-mers** are the all possible short DNA fragments (words) that are present in particular DNA sequence. As for assembly, it's hard to tell which K-mer size is better, as it is determined by read quality, genomic content, and size of the genome. The default set of k-mer sizes in for example SPAdes is 55, 33, and 21, but advanced bioinformaticians can try changing it to improve the assembly. Decreased k-mer size will lead to the bigger number of contigs, but at the same time more reads will be assembled. Increasing k-mers size would give a smaller number of contigs, but more reads will be disregarded as it's harder to find a consensuns if you overlap bigger words.

**N50** or N90 is a measurment that is used to evaluate the assembly quality. To mearure N50 first you need to order your contigs by size. N50 would be the size of the smallest contig (if you start from the largest one) with which you cover more than 50% of your genome. N90 is calculated with the same logic. It's impossible to tell which measurement is the best one, you have to take into the account all of them and be able to understand why metrics are like that. However, it depends on the questions you ask in your study. If you aim for genome annotations, it's better to use assembly that gives you the most of ORFs. But if your goal is to assemble some repetitive regions, it's more important to use assembly with the least number of gaps possible.

**Assemblers** perform differently on the same data, as they may use different algorithms, different k-mer size, different thresholds for consensus fragment coverage, how does it handle mismatches and short indels, etc. If you are new to the field it makes sense to try as many of them as possible on your data if possible to see what gives you the best result. 

**N** in fasta file of your assembly usually represents a nucleotide with ambiguous meaning, when assembler cannot determine that nucleotide in the sequence. However, I don't have it in my assemblies, which is good.

> - What information can you get from the plots and reports given by the assembler (if
> you get any)?
> - What intermediate steps generate informative output about the assembly?
> - How many contigs do you expect? How many do you obtain?
> - How does your assembly compare with the reference assembly? What can have
> caused the differences?
> - Why do you think your assembly is better/worse than the public one?

All these questions are answered below.

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Project-Plan-Assembly.png)

Bla-bla

1. Canu assembly
2. Spades Assembly.
3. Pairwise-comparissons with Quast.
4. Manual corrections.
5. Final assembly.

Assembly assessment: with the reference genome (chromosome + 6 plasmids)

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Final-Assembly-Overview.png)