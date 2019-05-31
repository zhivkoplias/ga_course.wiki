**SNPs finding**
> - What is the structure of a SAM file, and how does it relate to a BAM file?
> - What is the structure of vcf and bcf files?
> - What is the difference between the variant quality, the mapping quality and the
> fastq quality?


Structure of **SAM file** (text-based) is below. Structure of BAM file is basially the same but it stores data in compressed binary representation.

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/SAM-file.png)

**Vcf file** (text-based) and bcf (again, its binary representation) contains metadata information.

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/vcf-file.png)

Where rows are variants found in the BAM file in respect to the reference, and the columns are: chromosome, position, unique variant ID, reference sequence, sequence of variant, quality, filtered status, etc.

**Variant quality** is the Phred based score that the variant shown in the ALT col is wrong. Mapping quality (MAPQ; The fifth column of a SAM file) is the probability (again Phred based score) of correctly mapping the read, and the FASTQ quality is the probability for each nucleotide to be correctly sequenced (Yes, everything is Phred based).

> - How many SNPs and INDELs do you get?
> - How is the quality of the of those variants?
> - How are these variantes distributed along the genome?

Please see answers below.

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Project-Plan-SNP.png)

For SNPs finding we need to do four steps: 1) QC of our data reads 2) Read mapping to reference genome 3) Actual SNP calling 4) SNP filtering and variant annotation.

Let's start with downloading [McGann et al data](https://www.sciencedirect.com/science/article/pii/S0732889316300992?via%3Dihub) (Accession numbers SRR3306347, SRR3306348, SRR3306349), and doing FastQC analysis on it. Only one pair of reads is shown, but the quality of the other pairs is the same.

#### QC

Forward reads quality:

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/McGann/raw/SRR3306347_1_fastqc/Images/per_base_quality.png)

And reverse reads quality:

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/McGann/raw/SRR3306347_2_fastqc/per_base_quality.png)

Now for SNP calling it's extremely important to filter reads with bad quality to reduce the number of false positives from the very start. Let's Filter it with Trimmomatic.

`java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -phred33 /home/erzh4483/mcgann/SRR3306347_1.fastq.gz /home/erzh4483/mcgann/SRR3306347_2.fastq.gz /home/erzh4483/mcgann/SRR3306347_1_trimmed.fastq.gz /home/erzh4483/mcgann/SRR3306347_1_unpaired.fastq.gz /home/erzh4483/mcgann/SRR3306347_2_trimmed.fastq.gz /home/erzh4483/mcgann/SRR3306347_2_unpaired.fastq.gz ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/rackham/adapters/TruSeq3-PE-2.fa:2:30:10 LEADING:30 TRAILING:30 SLIDINGWINDOW:4:30 MINLEN:36`

`java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -phred33 /home/erzh4483/mcgann/SRR3306348_1.fastq.gz /home/erzh4483/mcgann/SRR3306348_2.fastq.gz /home/erzh4483/mcgann/SRR3306348_1_trimmed.fastq.gz /home/erzh4483/mcgann/SRR3306348_1_unpaired.fastq.gz /home/erzh4483/mcgann/SRR3306348_2_trimmed.fastq.gz /home/erzh4483/mcgann/SRR3306348_2_unpaired.fastq.gz ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/rackham/adapters/TruSeq3-PE-2.fa:2:30:10 LEADING:30 TRAILING:30 SLIDINGWINDOW:4:30 MINLEN:36`

`java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE -phred33 /home/erzh4483/mcgann/SRR3306349_1.fastq.gz /home/erzh4483/mcgann/SRR3306349_2.fastq.gz /home/erzh4483/mcgann/SRR3306349_1_trimmed.fastq.gz /home/erzh4483/mcgann/SRR3306349_1_unpaired.fastq.gz /home/erzh4483/mcgann/SRR3306349_2_trimmed.fastq.gz /home/erzh4483/mcgann/SRR3306349_2_unpaired.fastq.gz ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/rackham/adapters/TruSeq3-PE-2.fa:2:30:10 LEADING:30 TRAILING:30 SLIDINGWINDOW:4:30 MINLEN:36`

Now let's plot it again. Forward reads:

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/McGann/trimmed/SRR3306347_1_trimmed_fastqc/Images/per_base_quality.png)

And Reverse reads:

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/McGann/trimmed/SRR3306347_2_trimmed_fastqc/Images/per_base_quality.png)

#### Read mapping

Now it's much better. Let's proceed with alignment. For annotation of variants, I'm going to use [VEP](http://grch37.ensembl.org/info/docs/tools/vep/index.html), that's why I also need to download reference from Ensemble site and build index for it.

`wget ftp://ftp.ensemblgenomes.org/pub/bacteria/release-43/fasta/bacteria_86_collection/enterococcus_faecium/dna/Enterococcus_faecium.ASM76498v1.dna.toplevel.fa.gz`
`gunzip Enterococcus_faecium.ASM76498v1.dna.toplevel.fa.gz`
`bowtie2-build Enterococcus_faecium.ASM76498v1.dna.toplevel.fa Enterococcus_faecium.ASM76498v1.dna.toplevel`

`#!/bin/bash -l`

`#SBATCH -A g2019003`
`#SBATCH -p core`
`#SBATCH -n 2`
`#SBATCH -t 05:00:00`
`#SBATCH -J tnseq_trimmo`
`#SBATCH --mail-type=ALL`
`#SBATCH --mail-user homo.korvin@gmail.com`

`# Load modules`
`module load bioinfo-tools`
`module load bowtie2`
`module load samtools`

`for i in ~/mcgann/maping/*_1_trimmed.fastq.gz`
    `do`
    `echo "Mapping: "$i`
    `R1=$(echo ${i#*_S})`
    `R2=${R1/_1_/_2_}`
    `echo "Mapping: "$R2`
    `bowtie2 -x Enterococcus_faecium.ASM76498v1.dna.toplevel -1 $i -2 $R2 -S $i.sam`
    `echo "Converting to bam: "$i`
    `samtools view -S -b $i.sam > $i.bam`
    `rm $i.sam`
    `echo "Sorting bam: "$i`
    `samtools sort $i.bam -o $i.sorted.bam`
`done`

`Mapping: /home/erzh4483/mcgann/maping/SRR3306347_1_trimmed.fastq.gz`
`Mapping: /home/erzh4483/mcgann/maping/SRR3306347_2_trimmed.fastq.gz`
`2966945 reads; of these:`
  `2966945 (100.00%) were paired; of these:`
    `1772322 (59.74%) aligned concordantly 0 times`
    `1193566 (40.23%) aligned concordantly exactly 1 time`
    `1057 (0.04%) aligned concordantly >1 times`
    `----`
    `1772322 pairs aligned concordantly 0 times; of these:`
      `680556 (38.40%) aligned discordantly 1 time`
    `----`
    `1091766 pairs aligned 0 times concordantly or discordantly; of these:`
      `2183532 mates make up the pairs; of these:`
        `1891177 (86.61%) aligned 0 times`
        `280123 (12.83%) aligned exactly 1 time`
        `12232 (0.56%) aligned >1 times`
`68.13% overall alignment rate`

`Converting to bam: /home/erzh4483/mcgann/maping/SRR3306347_1_trimmed.fastq.gz`
`Sorting bam: /home/erzh4483/mcgann/maping/SRR3306347_1_trimmed.fastq.gz`
`[bam_sort_core] merging from 1 files and 1 in-memory blocks...`

`Mapping: /home/erzh4483/mcgann/maping/SRR3306348_1_trimmed.fastq.gz`
`Mapping: /home/erzh4483/mcgann/maping/SRR3306348_2_trimmed.fastq.gz`
`4052840 reads; of these:`
  `4052840 (100.00%) were paired; of these:`
    `2098362 (51.78%) aligned concordantly 0 times`
    `1952386 (48.17%) aligned concordantly exactly 1 time`
    `2092 (0.05%) aligned concordantly >1 times`
    `----`
    `2098362 pairs aligned concordantly 0 times; of these:`
      `632541 (30.14%) aligned discordantly 1 time`
    `----`
    `1465821 pairs aligned 0 times concordantly or discordantly; of these:`
      `2931642 mates make up the pairs; of these:`
        `2571117 (87.70%) aligned 0 times`
        `345324 (11.78%) aligned exactly 1 time`
        `15201 (0.52%) aligned >1 times`
`68.28% overall alignment rate`

`Converting to bam: /home/erzh4483/mcgann/maping/SRR3306348_1_trimmed.fastq.gz`
`Sorting bam: /home/erzh4483/mcgann/maping/SRR3306348_1_trimmed.fastq.gz`
`[bam_sort_core] merging from 2 files and 1 in-memory blocks...`

`Mapping: /home/erzh4483/mcgann/maping/SRR3306349_1_trimmed.fastq.gz`
`Mapping: /home/erzh4483/mcgann/maping/SRR3306349_2_trimmed.fastq.gz`
`3555858 reads; of these:`
  `3555858 (100.00%) were paired; of these:`
    `2053859 (57.76%) aligned concordantly 0 times`
    `1500713 (42.20%) aligned concordantly exactly 1 time`
    `1286 (0.04%) aligned concordantly >1 times`
    `----`
    `2053859 pairs aligned concordantly 0 times; of these:`
      `728195 (35.45%) aligned discordantly 1 time`
    `----`
    `1325664 pairs aligned 0 times concordantly or discordantly; of these:`
      `2651328 mates make up the pairs; of these:`
        `2296632 (86.62%) aligned 0 times`
        `339565 (12.81%) aligned exactly 1 time`
        `15131 (0.57%) aligned >1 times`
`67.71% overall alignment rate`

`Converting to bam: /home/erzh4483/mcgann/maping/SRR3306349_1_trimmed.fastq.gz`
`Sorting bam: /home/erzh4483/mcgann/maping/SRR3306349_1_trimmed.fastq.gz`

#### SNP calling

`#!/bin/bash -l`

`#SBATCH -A g2019003`
`#SBATCH -p core`
`#SBATCH -n 2`
`#SBATCH -t 01:00:00`
`#SBATCH -J tnseq_trimmo`
`#SBATCH --mail-type=ALL`
`#SBATCH --mail-user homo.korvin@gmail.com`

`# Load modules`
`module load bioinfo-tools`
`module load bcftools`
`module load python/2.7.15`


`for i in ~/mcgann/maping/*.sorted.bam`
    `bcftools mpileup $i -Ou -B -f ~/ga_course/final_assemblies/final_assembly_canu_and_spades_node3_120419.fasta --min-MQ 30 -o $i.vcf`
    `bcftools call $i.vcf -Ou -v -m -o $i.vcf_1`
    `bcftools norm $i.vcf_1 -Ou -f ~/ga_course/final_assemblies/final_assembly_canu_and_spades_node3_120419.fasta -d all -o $i.vcf_2`
    `bcftools filter $i.vcf_2 -Ov -e 'QUAL<40 || DP<20' -o $i.vcf_3`
`done`

#### Variant filtering and annotation

Before the last round of filtering there was:

Lines   total/split/realigned/skipped:	19096/0/418/0
Lines   total/split/realigned/skipped:	19535/0/430/0
Lines   total/split/realigned/skipped:	19218/0/415/0

Which indicates the number of SNPs for different vcf_2 files for SRR3306347, SRR3306348, SRR3306349 reads published by McGann. However, after the last step where I filter for variant quality (QUAL in vcf file; statistical degree of assurance) and read support (DP in vcf file; every variant must be present no less than in 20 aligned reads) number of variants drops significantly.

grep -c "PASS" SRR3306347_1_trimmed.fastq.gz.sorted.bam.vcf_3
4726

grep -c "PASS" SRR3306348_1_trimmed.fastq.gz.sorted.bam.vcf_3
5131

grep -c "PASS" SRR3306349_1_trimmed.fastq.gz.sorted.bam.vcf_3
4926

**I didn’t proceed further for the next reason: **

Number of variants is high and more importantly, most of them are supported in all three samples (see the screenshots from IGV)

SNPs found in NODE1 contig:

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/snps-analysis-node1.png)

SNPs found in NODE12 contig:

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/snps-analysis-node12.png)

**but yet variants are found only in two biggest contigs**. It doesn’t make sense to continue the analysis at this point, as we might miss important biological variants in smaller contigs that have a more important effect on bacteria fitness than those that we see in NODE12 and NODE1 contigs.

There is an enormously large number of contigs in the VEP reference genome (my hypothesis is that many reads couldn’t align properly to the reference genome, thus variants in these poorly covered contigs were filtered out):

`grep -c "^>" Enterococcus_faecium.ASM76498v1.dna.toplevel.fa `
`703`

Therefore, one would need to create a correct annotated reference genome if he/she would like to annotate vcf with VEP with a smaller number of contigs (probably with the help of this paper!)






