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

**Genome Assembly Outline**

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Project-Plan-Assembly.png)

**Canu assembly**
2. Spades Assembly.
3. Pairwise-comparissons with Quast.
4. Manual corrections.

Let's start with assembling Pacbio reads with Canu:

`canu -d canu_030419_non_corrected -p 030419_non_corrected genomeSize=3.3M -pacbio-raw PacBio/*.fasta.gz` ` `

 `| tigID | tigLen | coordType | covStat | coverage | tigClass | sugReptsugCirc | numChildren | `
 `| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | --------- | --------- |`
 `| 1 | 2773605 | ungapped | 3036.76 | 38.72 | contig | no | yes | 13045 | `
 `| 25 | 40017 | ungapped | 39.22 | 31.11 | contig | no | yes | 158 | `
 `| 26 | 28297 | ungapped | 66.80 | 13.97 | contig | no | no | 51 | `
 `| 29 | 9976 | ungapped | 16.50 | 2.99 | contig | no | no | 5 | `
 `| 30 | 11396 | ungapped | 11.41 | 5.71 | contig | no | no | 9 | `
 `| 31 | 9536 | ungapped | 2.90 | 3.57 | contig | no | no | 4 | `
 `| 33 | 26278 | ungapped | 63.60 | 6.24 | contig | no | no | 20 | `
 `| 72 | 6731 | ungapped | 0.00 | 1.00 | unassm | no | no | 1 | `
 `| 73 | 6969 | ungapped | 0.00 | 1.00 | unassm | no | no | 1 | `


It's not bad, we got 9 ungapped contigs. However, as we remember quality of Pacbio reads is quite low (usually 90%), so we need to improve it with Illumina reads (usually >99.9%). For that we first need to align these reads to the preliminary Canu assembly.

We start doing it with indexing our assembly. Index is important, as we save a lot of time and resources if we compare read sequence and indices of genomic sequences, not the genome itself. We will do it with BWA.

`bwa index 030419_non_corrected.contigs.fasta 30419_non_corrected_9_contigs`

After that we will align reads to reference, and generate sorted BAM file. Keep in mind that we don't want to store SAM file on drive to save space, so we need to use samtools to make this conversion.

`bwa mem /home/erzh4483/genomics_data/canu_030419_non_corrected/bam_reference/030419_non_corrected.contigs.fasta /home/erzh4483/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean_trimmed.fq.gz /home/erzh4483/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean_trimmed.fq.gz > /home/erzh4483/genomics_data/canu_040419_corrected/bwa_mem_040419.sam`
`samtools view -S -b bwa_mem_040419.sam > bwa_mem_040419.bam`
`samtools sort bwa_mem_040419.bam > bwa_mem_040419_sorted.bam | samtools index`
`samtools index bwa_mem_040419_sorted.bam`

Now we are ready to use pilon. Pilon will automatically improve our draft assembly. It uses read alignment files (BAMS) to identify inconsistencies between the input draft and the evidence in the reads. As we don't have small indels or gaps in our draft, we're just interested in single base differences, when they are found nucleotides in draft sequence will automatically be changed to consensus nucleotides in BAM files.

`pilon --genome /home/erzh4483/genomics_data/canu_030419_non_corrected/bam_reference/030419_non_corrected.contigs.fasta --frags /home/erzh4483/genomics_data/canu_040419_corrected/bwa_mem_040419_sorted.bam --outdir /home/erzh4483/genomics_data/canu_040419_corrected/pilon_040419 –changes`

Now let's put it on the side, and do the assembly with SPAdes.

5. Final assembly.

Assembly assessment: with the reference genome (chromosome + 6 plasmids)

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Final-Assembly-Overview.png)