> - What types of features are detected by the software? Which ones are more reliable
> a priori?
> - Why is more difficult to do the functional annotation in eukaryotic genomes?
> - How can you evaluate the quality of the obtained functional annotation?
> - How comparable are the results obtained from two different structural annotation
> softwares?


**Coding** sequences are more reliable _a priori_ because it's very easy to predict ORF: you just need to look for one of the 3 start codons, and make sure that coding sequence ends with stop codon.
It's more difficult to do **functional annotation in Eukaryotes** for many reasons. Firstly, Prokaryotes don't have alternative splicing, so when your predict gene you immediately know how the gene product will look like. With Eukaryotes it's hard to tell which isoform is likely to be expressed, and does it change at different conditions. Secondly, ribosomal binding site is more variable in sequence, and if gene has two or more start codons upstream it's hard to tell where the translation will start. Finally, mRNA could be processed from different transcripts that could come even from different chromosomes!
It's hard to evaluate functional annotation quality, however, one more to do it is to build synteny comparison with the closely related species or strain. If it doesn't show you many genomic re-arrangements, and most of the genes comes in the same order as in relative species, then your prediction is probably correct.
Different softwares could you different algorithms, that's why it's hard to evaluate which one performs better. I guess it depends on the subsequent analysis, could the annotation help to answer your biological question, or something is still missing. However, for me the best benchmark of gene prediction software is expression data, - if the gene is predicted, but not expressed according to your expression data then it means that gene prediction software wasn't very accurate and generated some false positives. And vica versa.

> - How many genes are annotated as ‘hypothetical protein’? Why is that so? How
> would you tackle that problem?
> - How many features of each kind are detected in your contigs? Do you detect the
> same number of features than the authors? How do they differ?

Please find the answers below.

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Project_Plan_Annotation.png)

For Gene annotation part we will use Prokka. We will annotate all three assemblies (Canu, SPAdes, and The Final assembly)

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
