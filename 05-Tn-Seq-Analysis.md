![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Project-plan-Tn-seq.png)

#### Read-mapping

We start with read mapping, as I did for RNA Seq data. This time its single-end Illumina data, which accelerates process a little bit.

#!/bin/bash -l

#SBATCH -A g2019003
#SBATCH -p core
#SBATCH -n 2
#SBATCH -t 05:00:00
#SBATCH -J tnseq_trimmo
#SBATCH --mail-type=ALL
#SBATCH --mail-user homo.korvin@gmail.com

# Load modules
module load bioinfo-tools
module load bowtie2
module load samtools

`for i in ~/tnseq_data/12bp/Tn*.12bp.gz`
    `do`
    `# echo "Mapping: "$i`
    `# bowtie2 -x ~/ga_course/final_assemblies/final_assembly_canu_and_spades_node3_120419 -U $i -S $i.sam`
    `# echo "Converting to bam: "$i`
    `# samtools view -S -b $i.sam > $i.bam`
    `# rm $i.sam`
    `echo "Sorting bam: "$i`
    `samtools sort $i.bam -o $i.sorted.bam`
`done`

`Mapping: /home/erzh4483/tnseq_data/12bp/Tn-Seq_BHI_trim_ERR1801012_pass.fastq.gz.12bp.gz`
`6463683 reads; of these:`
  `6463683 (100.00%) were unpaired; of these:`
    `1705668 (26.39%) aligned 0 times`
    `3450189 (53.38%) aligned exactly 1 time`
    `1307826 (20.23%) aligned >1 times`
`73.61% overall alignment rate`
`Converting to bam: /home/erzh4483/tnseq_data/12bp/Tn-Seq_BHI_trim_ERR1801012_pass.fastq.gz.12bp.gz`

`Mapping: /home/erzh4483/tnseq_data/12bp/Tn-Seq_BHI_trim_ERR1801013_pass.fastq.gz.12bp.gz`
`6197616 reads; of these:`
  `6197616 (100.00%) were unpaired; of these:`
    `1591349 (25.68%) aligned 0 times`
    `3281484 (52.95%) aligned exactly 1 time`
    `1324783 (21.38%) aligned >1 times`
`74.32% overall alignment rate`
`Converting to bam: /home/erzh4483/tnseq_data/12bp/Tn-Seq_BHI_trim_ERR1801013_pass.fastq.gz.12bp.gz`

`Mapping: /home/erzh4483/tnseq_data/12bp/Tn-Seq_BHI_trim_ERR1801014_pass.fastq.gz.12bp.gz`
`6114516 reads; of these:`
  `6114516 (100.00%) were unpaired; of these:`
    `1627597 (26.62%) aligned 0 times`
    `3226903 (52.77%) aligned exactly 1 time`
    `1260016 (20.61%) aligned >1 times`
`73.38% overall alignment rate`
`Converting to bam: /home/erzh4483/tnseq_data/12bp/Tn-Seq_BHI_trim_ERR1801014_pass.fastq.gz.12bp.gz`

`Mapping: /home/erzh4483/tnseq_data/12bp/Tn-Seq_HSerum_trim_ERR1801009_pass.fastq.gz.12bp.gz`
`7298195 reads; of these:`
  `7298195 (100.00%) were unpaired; of these:`
    `1162027 (15.92%) aligned 0 times`
    `4513913 (61.85%) aligned exactly 1 time`
    `1622255 (22.23%) aligned >1 times`
`84.08% overall alignment rate`
`Converting to bam: /home/erzh4483/tnseq_data/12bp/Tn-Seq_HSerum_trim_ERR1801009_pass.fastq.gz.12bp.gz`

`Mapping: /home/erzh4483/tnseq_data/12bp/Tn-Seq_HSerum_trim_ERR1801010_pass.fastq.gz.12bp.gz`
`6576867 reads; of these:`
  `6576867 (100.00%) were unpaired; of these:`
    `1193341 (18.14%) aligned 0 times`
    `3938074 (59.88%) aligned exactly 1 time`
    `1445452 (21.98%) aligned >1 times`
`81.86% overall alignment rate`
`Converting to bam: /home/erzh4483/tnseq_data/12bp/Tn-Seq_HSerum_trim_ERR1801010_pass.fastq.gz.12bp.gz`
`Sorting bam: /home/erzh4483/tnseq_data/12bp/Tn-Seq_HSerum_trim_ERR1801010_pass.fastq.gz.12bp.gz`
`[main] unrecognized command '/home/erzh4483/tnseq_data/12bp/Tn-Seq_HSerum_trim_ERR1801010_pass.fastq.gz.12bp.gz.bam'`
`Mapping: /home/erzh4483/tnseq_data/12bp/Tn-Seq_HSerum_trim_ERR1801011_pass.fastq.gz.12bp.gz`
`6586067 reads; of these:`
  `6586067 (100.00%) were unpaired; of these:`
    `998789 (15.17%) aligned 0 times`
    `4014374 (60.95%) aligned exactly 1 time`
    `1572904 (23.88%) aligned >1 times`
`84.83% overall alignment rate`
`Converting to bam: /home/erzh4483/tnseq_data/12bp/Tn-Seq_HSerum_trim_ERR1801011_pass.fastq.gz.12bp.gz`

`Mapping: /home/erzh4483/tnseq_data/12bp/Tn-Seq_Serum_trim_ERR1801006_pass.fastq.gz.12bp.gz`
`7064557 reads; of these:`
  `7064557 (100.00%) were unpaired; of these:`
    `1505014 (21.30%) aligned 0 times`
    `4071651 (57.63%) aligned exactly 1 time`
    `1487892 (21.06%) aligned >1 times`
`78.70% overall alignment rate`
`Converting to bam: /home/erzh4483/tnseq_data/12bp/Tn-Seq_Serum_trim_ERR1801006_pass.fastq.gz.12bp.gz`

`Mapping: /home/erzh4483/tnseq_data/12bp/Tn-Seq_Serum_trim_ERR1801007_pass.fastq.gz.12bp.gz`
`7505403 reads; of these:`
  `7505403 (100.00%) were unpaired; of these:`
    `1657577 (22.09%) aligned 0 times`
    `4207641 (56.06%) aligned exactly 1 time`
    `1640185 (21.85%) aligned >1 times`
`77.91% overall alignment rate`
`Converting to bam: /home/erzh4483/tnseq_data/12bp/Tn-Seq_Serum_trim_ERR1801007_pass.fastq.gz.12bp.gz`

`Mapping: /home/erzh4483/tnseq_data/12bp/Tn-Seq_Serum_trim_ERR1801008_pass.fastq.gz.12bp.gz`
`4583370 reads; of these:`
  `4583370 (100.00%) were unpaired; of these:`
    `1292008 (28.19%) aligned 0 times`
    `2389108 (52.13%) aligned exactly 1 time`
    `902254 (19.69%) aligned >1 times`
`71.81% overall alignment rate`
`Converting to bam: /home/erzh4483/tnseq_data/12bp/Tn-Seq_Serum_trim_ERR1801008_pass.fastq.gz.12bp.gz`

#### Transcript-quantification

For transcript quantification, I will again use Htseq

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
`module load htseq`

`for i in ~/tnseq_data/mapped_reads/*.bam`
    `do`
    `# echo "Quantification: "$i`
    `htseq-count $i PROKKA_04122019.gtf -f bam -t CDS > $i.transcripts.txt`
`done`

#### Differential-expression-analysis


