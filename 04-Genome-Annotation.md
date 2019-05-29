**Annotation questions**

To think about:
- What types of features are detected by the software? Which ones are more reliable
a priori?
- How many features of each kind are detected in your contigs? Do you detect the
same number of features than the authors? How do they differ?
- Why is more difficult to do the functional annotation in eukaryotic genomes?
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation
softwares?

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Project_Plan_Annotation.png)


**Prokka**

GENOME ANNOTATION FOR DIFF ASSEMBLIES:

prokka ~/ga_course/final_assemblies/canu_pilon_assembly_110419.fasta --outdir prokka_for_canu_gff

* organism: Genus species strain
* contigs: 9
* bases: 3126531
* tmRNA: 1
* tRNA: 70
* **CDS: 3036**
* rRNA: 18

prokka ~/ga_course/final_assemblies/final_assembly_canu_and_spades_node3_120419.fasta --outdir prokka_for_spades_gff

* organism: Genus species strain
* contigs: 43
* bases: 3151876
* tmRNA: 1
* tRNA: 70
* rRNA: 18
* **CDS: 3060**

prokka ~/ga_course/final_assemblies/spades_assembly_110419.fasta prokka_for_canu_and_spades_node3_gff

* organism: Genus species strain
* contigs: 9
* bases: 3164587
* **tRNA: 70**
* **CDS: 3083**
* rRNA: 18
* tmRNA: 1
