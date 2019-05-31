**Erik Zhivkoplias / Genome Analysis course / Uppsala University / 2019**

**INTRODUCTION AND  BACKGROUND**

In this project, I will proceed by re-analyzing data published by [Zhang et al, 2017](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-017-4299-9) in a similar way as the authors did on the original study, and re-evaluating their biological conclusions. It this papers they tried to identify the genomic organization of _Enterococcus faecium_, and what makes it possible to survive in the human bloodstream. Normally _Enterococcus faecium_ is a gut commensal, but this particular strain doesn't leave in the gut but in the bloodstream and causes pathogenicity.

What makes this paper special to me is that authors used the very powerful method to identify genes that are essential for the bacteria in the bloodstream, - Transposon sequencing (TN Seq). It's pretty much the same RNA Seq workflow, but the biological experimental design is different. With RNA Seq you put your bacteria in different environments, sequence it, and check the difference in expression by analyzing expression data. With Tn Seq data you put your bacteria in different environments and then attack it with transposons jumping all around the bacterial genome. If the genes that are essential to growing in let's say bloodstream will be damaged by transposons the bacterial cell will die, and the coverage will be low. If the coverage is high then it could be an indication that this gene is not very important to survival.


**Project Plan Outline:**

1. 29/03/19: Download data, Finish project plan draft.
2. 04/04/19: Quality control of raw data: 1) Genomic - Illumina, Oxford Nanopore, Pacbio 2) RNA-Seq (Illumina) 3) Tn-Seq (Illumina).
3. 11/04/19: Genom Assembly: 1) With Pacbio reads (Canu) 2) With Illumina and Oxford Nanopore reads (SPAdes). Polishing Canu Assembly. Assembly evaluation.
4. 24/04/19: Structural and functional annotation. Synteny Analysis. Evaluation of Antibiotic resistance potential.
5. 25/04/19: RNA-Seq Analysis, part 1: Read mapping.
6. 02/05/19: RNA-Seq Analysis, part 2: Transcript quantification.
7. 07/05/19: RNA-Seq Analysis, part 3: DE Analysis. Tn-Seq Analysis, part 1: Read mapping.
8. 13/05/19: Tn-Seq Analysis, part 2: Transcript quantification.
9. 17/05/19: Tn-Seq Analysis, part 3: DE Analysis.
10. 23/05/19: SNPs Calling.
11. 23/05/19: SNPs Calling. Presentation

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Analysis_Overview.png)

Figure 1​ . Diagram representing input/output workflow

**METHODS AND TIMING:**
>What is the time frame for your project? Can you define some time checkpoints for
>when you should have finished certain analyses? When do you need to have finished
>running all the softwares so you can start to analyze the data?
>What type of analyses will you perform in order to answer these questions? And in
>which order? Which softwares will you use? Are there any time bottlenecks? If so,
>can you identify any analyses that will require longer times?

**GENOME ASSEMBLY**: For Genome Assembly part I have to do Quality control of raw reads, actual Assembly, and the Assembly Assesment. For Quality control I'm going to use FastQC and Trimmotatic. FastQC usually runs just a couple of minutes on 2-3 Gb file, so it should take no more than 15 min in total. Trimmomatic may run up to 30 on one file, so no more than 4 hours in total. For Assembly I'd need to run Canu (~6 hours), SPAdes (~4 hours), and Pilon (~2 hours). For the last part I'm going to use Quast. It will run for just a few seconds, but I'd need a few hours to analyse the output.

**GENOME ANNOTATION**: For genome annotation, I'm going to use Prokka, it shouldn't take more than 15 min on one assembly, so less than 1 hour in total. For Synteny analysis I will use Artemis (~30 min for analysis), and for antibiotic resistance potential evaluation I will use ResFinder (~30 min).

**RNA SEQ Analysis**: RNA SEQ analysis consists of three parts: QC, Read mapping, Transcript quantification, and Differential Expression analysis. Again, for Quality control I'm going to use FastQC and Trimmotatic. FastQC usually runs just a couple of minutes on 2-3 Gb file, so it should take no more than 15 min in total. Trimmomatic may run up to 30 on one file, so no more than 4 hours in total. For Read mapping I'll use Bowtie2 (~30 min on one file), up to 4 hours in total. For Transcript quantification I'll try Htseq, (~30 min on one file), up to 4 hours in total. Finally, for DE analysis I'm going to use DESeq2 R package, the actual run time is a few minutes, but actual analysis will take a couple of hours.

**Tn SEQ Analysis**: same as RNA SEQ Analysis.

**SNPs finding**: consists of four parts: QC, Read mapping, SNPs calling, Variant filtering and Variant annotation. As before, for Quality control I'm going to use FastQC and Trimmotatic. FastQC usually runs just a couple of minutes on 2-3 Gb file, so it should take no more than 15 min in total. Trimmomatic may run up to 30 on one file, so no more than 4 hours in total. For Read mapping I'll use Bowtie2 (~30 min on one file), up to 4 hours in total. For SNPs calling I'll use bvftools, just takes a few minutes on each file, up to 20 minutes in total. For Variant filtering and Variant annotation I'll use bvftools (a few seconds for each file), and VEP (can take ~1 hour to annotate the file with variants, if the number of variants in huge).

**MILESTONES**:

1. 11/04/19 - be done with Genome Assembly.
2. 24/04/19 - be done with Genome Annotation and Synteny Analysis.
3. 07/05/19 - be done with RNA Seq Analysis.
4. 17/05/19 - be done with TN Seq Analysis.
5. 23/05/19 - be done with SNPs finding.


**PROJECT AIMS**:
> What is the aim of your project? What question(s) do you want to answer with your
> research?

* Reproduce the results in the chosen paper (Paper 1: “RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant _Enterococcus faecium _during growth in human serum”)

* Learn how to assemble and annotate prokaryotic genomes, analyze RNA-Seq data, and make biological conclusions out of NGS data

* Find any (novel?) candidate genes to target E. faecium in the bloodstream


**DATA ORGANISATION**:
> What types of data will you be handling? How much space do you need in order to
> store those data? (You might not know that in advance, but pay attention to this as
> you work and manage your available space!)
> ● How will you organize your data? (see “Project Organization”)

I'll be handling sequence data, which is basically zipped text files. As raw data is loaded on our study server, I don't need to copy it so I can save up some space on it. For RNA Seq, Tn Seq and SNP finding parts I'd need to store SAM (Sequence Alignment Files) or BAM files (zipped SAMs). They are usually quite big, but sorted BAM files is OK (around 300Mb each). With disk space provided (which is around 30 Gb) I can safely keep up to 50 of those files and be fine. However, I'd need to convert SAM files to BAM (and sort it as well) on the fly, as soon as I'm done with mapping reads from one sample to reference before starting with the next sample.

As data is loaded on our study server, and it's files and directories have self-explanatory names, I don't need to create an additional metadata file for it. However, I still need to work with reference genome data that was published by authors and uploaded to NCBI. File with that reference information is created as TSV-file and located in metadata folder.

All metadata generated from the analysis will be located in metadata subfolders in the folder with the name of the analysis part. All scripts will be located with the scripts folders and will have self-explanatory names. Raw data will be kept separately. 