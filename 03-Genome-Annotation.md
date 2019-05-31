> - What types of features are detected by the software? Which ones are more reliable
> a priori?
> - Why is more difficult to do the functional annotation in eukaryotic genomes?
> - How can you evaluate the quality of the obtained functional annotation?
> - How comparable are the results obtained from two different structural annotation
> softwares?


**Coding** sequences are more reliable _a priori_ because it's very easy to predict ORF: you just need to look for one of the 3 start codons, and make sure that coding sequence ends with stop codon.

It's more difficult to do **functional annotation in Eukaryotes** for many reasons. Firstly, Prokaryotes don't have alternative splicing, so when your predict gene you immediately know how the gene product will look like. With Eukaryotes it's hard to tell which isoform is likely to be expressed, and does it change at different conditions. Secondly, the ribosomal binding site is more variable in sequence, and if a gene has two or more start codons upstream it's hard to tell where the translation will start. Finally, mRNA could be processed from different transcripts that could come even from different chromosomes!

It's hard to evaluate **functional annotation quality**, however, one more to do it is to build synteny comparison with the closely related species or strain. If it doesn't show you many genomic re-arrangements, and most of the genes come in the same order as in relative species, then your prediction is probably correct.

Different **annotation software** could you different algorithms, that's why it's hard to evaluate which one performs better. I guess it depends on the subsequent analysis, could the annotation help to answer your biological question, or something is still missing. However, for me the best benchmark of gene prediction software is expression data, - if the gene is predicted, but not expressed according to your expression data then it means that gene prediction software wasn't very accurate and generated some false positives. And vice versa.

> - How many genes are annotated as ‘hypothetical protein’? Why is that so? How
> would you tackle that problem?
> - How many features of each kind are detected in your contigs? Do you detect the
> same number of features than the authors? How do they differ?

Please find the answers below.

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Project_Plan_Annotation.png)

For Gene annotation part we will use Prokka. We will annotate all three assemblies (Canu, SPAdes, and The Final assembly)

#### Prokka-prediction

`prokka ~/ga_course/final_assemblies/canu_pilon_assembly_110419.fasta --outdir prokka_for_canu_gff`

* organism: Genus species strain
* contigs: 9
* bases: 3126531
* tmRNA: 1
* tRNA: 70
* **CDS: 3036**
* rRNA: 18

`prokka ~/ga_course/final_assemblies/final_assembly_canu_and_spades_node3_120419.fasta --outdir prokka_for_spades_gff`

* organism: Genus species strain
* contigs: 43
* bases: 3151876
* tmRNA: 1
* tRNA: 70
* rRNA: 18
* **CDS: 3060**

`prokka ~/ga_course/final_assemblies/spades_assembly_110419.fasta prokka_for_canu_and_spades_node3_gff`

* organism: Genus species strain
* contigs: 9
* bases: 3164587
* **tRNA: 70**
* **CDS: 3083**
* rRNA: 18
* tmRNA: 1

As we can see, the Final Assembly not just has the longest length and covers the largest area of reference genome but also contains the most of predicted coding sequences. However, in the paper they say that _the chromosome and plasmids have 3095 predicted coding sequences_, so 12 predicted coding sequences are still missing.

Now let's do the Synteny comparison with the reference sequence to see how different is my prediction from the author's prediction.

#### Synteny

`./merge_gbk.py *.gb > combined.gbk

makeblastdb -in paper_reference_whole_sequence_1.fasta -dbtype nucl

blastn -query ~/sweden/courses/2nd_semester/Genome_Analysis/ga_course/synteny/PROKKA_04122019_1.fna -db ~/sweden/courses/2nd_semester/Genome_Analysis/ga_course/synteny/paper_reference_whole_sequence_1.fasta -evalue 1 -task megablast -outfmt 6 > syntheny_comparison_between_assemblies_ours_vs_paper.crunch`

Let's visualize it with Artemis.

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/syntheny020519.png)

As we can see most genes are predicted to be in the same order, therefore this part of the paper's results is again reproducible which is great. The reason why there are inversions displayed is that our sequence assembly starts in a different position in comparison to reference. The same about plasmids, in our sequence they are just in a different order.

Let's move one and evaluate antibiotic resistance potential with [ResFinder](https://cge.cbs.dtu.dk/services/ResFinder/)

#### ResFinder

**Aminoglycoside**
**Resistance gene**    Identity    Query/HSP    Contig    Position in contig    Phenotype    Accession no.
**aac(6')-Ii**    99.64    549/549    tig00000001_pilon    2471910..2472458        L12710

Glycopeptide
**Resistance gene**    Identity    Query/HSP    Contig    Position in contig    Phenotype    Accession no.
**VanH**    91.85    969/969    tig00000025_pilon    37402..38370        1_Y15705
**VanA **   93.51    1032/1032    tig00000025_pilon    38363..39394    **Vancomycin resistance** (Glycopeptid resistance)    1_Y15704
**VanX**    96.79    249/249    tig00000025_pilon    39400..39648        1_Y15708
**VanHAX**    100.00    2607/2607    tig00000025_pilon    4980..7586        M97297

Macrolide, Lincosamide and Streptogramin B
**Resistance gene**    Identity    Query/HSP    Contig    Position in contig    Phenotype    Accession no.
**msr(C)**    98.99    1479/1479    tig00000001_pilon    743512..744990    **Macrolide, Lincosamide and Streptogramin B resistance**    AY004350

Trimethoprim
**Resistance gene**    Identity    Query/HSP    Contig    Position in contig    Phenotype    Accession no.
**dfrG**    100.00    498/498    NODE_3_length_64343_cov_75.9457    2210..2707    **Trimethoprim resistance**    AB205645

It's great that now we know to which antibiotics _Enterococcus faecium_ is resistant. However, it would be also great to know which genes are essential for thitargeteda and could be potentially targeting in drug design experiments.
