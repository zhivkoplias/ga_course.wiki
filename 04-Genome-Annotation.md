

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
