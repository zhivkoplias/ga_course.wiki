![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/Project_Plan_RNASEQ.png)

> - What percentage of your reads map back to your contigs? Why do you think that
> is?
> - What potential issues can cause mRNA reads not to map properly to gene in the
> chromosome? Do you expect this to differ between prokaryotic and eukaryotic
> projects?
> - What percentage of reads map to genes?
> - How many reads do not map to genes? What does that mean? How does that
> relate to the type of sequencing data you are mapping?
> - What do you interpret from your reads coverage differences across the genome?
> - Do you see big differences between replicates?

`bowtie2 -x final_assembly_canu_and_spades_node3_120419 -1 E745-1.L500_SZAXPI015146-56_1_clean.fq.gz -2 E745-1.L500_SZAXPI015146-56_2_clean.fq.gz -S Illumina_reads_for_SNP.sam`
`1666667 reads; of these:`
  `1666667 (100.00%) were paired; of these:`
    `62157 (3.73%) aligned concordantly 0 times`
    `1437252 (86.24%) aligned concordantly exactly 1 time`
    `167258 (10.04%) aligned concordantly >1 times`
    `----`
    `62157 pairs aligned concordantly 0 times; of these:`
      `14631 (23.54%) aligned discordantly 1 time`
    `----`
    `47526 pairs aligned 0 times concordantly or discordantly; of these:`
      `95052 mates make up the pairs; of these:`
        `66834 (70.31%) aligned 0 times`
        `20368 (21.43%) aligned exactly 1 time`
        `7850 (8.26%) aligned >1 times`
`97.99% overall alignment rate`

Not all of FASTQ data was used for assembly for quality reasons, therefore the reads that were disregarded at the time when we assembled the genome don't map now.

Again, in Eukaryotes genes undergo alternative splicing and it potentially **may cause problems for mRNA reads**. Usually, it's not an issue to the sequence alignment tools, they can split the read into pieces and align different pieces to different (but located closely) places in the genome. But still it could be a potential source of troubles, that's why some researches prefer to align to the transcriptome (if it's available).

**Total number of reads aligned to genes** in RNA Seq experiment (one sample is shown) is 99.16%:

`samtools flagstat ERR1797974_sorted.bam`
`22788574 + 0 in total (QC-passed reads + QC-failed reads)`
`0 + 0 secondary`
`0 + 0 supplementary`
`0 + 0 duplicates`
`22597958 + 0 mapped (99.16% : N/A)`
`22788574 + 0 paired in sequencing`
`11394287 + 0 read1`
`11394287 + 0 read2`
`20206576 + 0 properly paired (88.67% : N/A)`
`22574856 + 0 with itself and mate mapped`
`23102 + 0 singletons (0.10% : N/A)`
`4126 + 0 with mate mapped to a different chr`
`382 + 0 with mate mapped to a different chr (mapQ>=5)`

**That's quite reliable**, as we used trimmed FASTQ files, and didn't expect to see a lot of contamination in our data. As it's gene expression data all reads have to map to genes, not intergenic regions.

**Reads coverage is different** across the genome because some operons are expressed more, and some operons are expressed less in respect to experimental conditions. Visually there is not so much difference between replicates when we load BAM files to IGV Browser, however there is a difference between conditions.

#### Read mapping
Read mapping consist of three steps: mapping reads on reference and creation of SAM file, conversion of SAM file (text) to BAM file (binary), and BAM file sorting. I didn't use much of bash scripting before, that's why for the first time I decided just to run commands in the terminal.

**Alignment and SAM-BAM conversion:**

`bowtie2 -x final_assembly_canu_and_spades_node3_120419 -1 ~/transcriptomics_data/trimed_reads/BH_trim_paired_ERR1797972_pass_1_trimmed.fastq.gz -2 ~/transcriptomics_data/trimed_reads/BH_trim_paired_ERR1797972_pass_2_trimmed.fastq.gz -S ERR1797972.sam`
`samtools view -Sb ERR1797972.sam > ERR1797972.bam`
`rm ERR1797972.sam`

`bowtie2 -x final_assembly_canu_and_spades_node3_120419 -1 ~/transcriptomics_data/trimed_reads/BH_trim_paired_ERR1797973_pass_1_trimmed.fastq.gz -2 ~/transcriptomics_data/trimed_reads/BH_trim_paired_ERR1797973_pass_2_trimmed.fastq.gz -S ERR1797973.sam`
`samtools view -Sb ERR1797973.sam > ERR1797973.bam`
`rm ERR1797973.sam`

`bowtie2 -x final_assembly_canu_and_spades_node3_120419 -1 ~/transcriptomics_data/trimed_reads/BH_trim_paired_ERR1797974_pass_1_trimmed.fastq.gz -2 ~/transcriptomics_data/trimed_reads/BH_trim_paired_ERR1797974_pass_2_trimmed.fastq.gz -S ERR1797974.sam`
`samtools view -Sb ERR1797974.sam > ERR1797974.bam`
`rm ERR1797974.sam`

`bowtie2 -x final_assembly_canu_and_spades_node3_120419 -1 ~/transcriptomics_data/trimed_reads/Serum_trim_paired_ERR1797969_pass_1_trimmed.fastq.gz -2 ~/transcriptomics_data/trimed_reads/Serum_trim_paired_ERR1797969_pass_2_trimmed.fastq.gz -S ERR1797969.sam`
`samtools view -Sb ERR1797969.sam > ERR1797969.bam`
`rm ERR1797969.sam`

`bowtie2 -x final_assembly_canu_and_spades_node3_120419 -1 ~/transcriptomics_data/trimed_reads/Serum_trim_paired_ERR1797970_pass_1_trimmed.fastq.gz -2 ~/transcriptomics_data/trimed_reads/Serum_trim_paired_ERR1797970_pass_2_trimmed.fastq.gz -S ERR1797970.sam`
`samtools view -Sb ERR1797970.sam > ERR1797970.bam`
`rm ERR1797970.sam`

`bowtie2 -x final_assembly_canu_and_spades_node3_120419 -1 ~/transcriptomics_data/trimed_reads/Serum_trim_paired_ERR1797971_pass_1_trimmed.fastq.gz -2 ~/transcriptomics_data/trimed_reads/Serum_trim_paired_ERR1797971_pass_2_trimmed.fastq.gz -S ERR1797971.sam`
`samtools view -Sb ERR1797971.sam > ERR1797971.bam`
`rm ERR1797971.sam`

`12628611 reads; of these:`
  `12628611 (100.00%) were paired; of these:`
    `1524397 (12.07%) aligned concordantly 0 times`
    `10935663 (86.59%) aligned concordantly exactly 1 time`
    `168551 (1.33%) aligned concordantly >1 times`
    `----`
    `1524397 pairs aligned concordantly 0 times; of these:`
      `1380207 (90.54%) aligned discordantly 1 time`
    `----`
    `144190 pairs aligned 0 times concordantly or discordantly; of these:`
      `288380 mates make up the pairs; of these:`
        `221166 (76.69%) aligned 0 times`
        `27013 (9.37%) aligned exactly 1 time`
        `40201 (13.94%) aligned >1 times`
`99.12% overall alignment rate`

`12642446 reads; of these:`
  `12642446 (100.00%) were paired; of these:`
    `1315197 (10.40%) aligned concordantly 0 times`
    `11160537 (88.28%) aligned concordantly exactly 1 time`
    `166712 (1.32%) aligned concordantly >1 times`
    `----`
    `1315197 pairs aligned concordantly 0 times; of these:`
      `1172520 (89.15%) aligned discordantly 1 time`
    `----`
    `142677 pairs aligned 0 times concordantly or discordantly; of these:`
      `285354 mates make up the pairs; of these:`
        `225904 (79.17%) aligned 0 times`
        `25616 (8.98%) aligned exactly 1 time`
        `33834 (11.86%) aligned >1 times`
`99.11% overall alignment rate`

`11394287 reads; of these:`
  `11394287 (100.00%) were paired; of these:`
    `1290999 (11.33%) aligned concordantly 0 times`
    `9951140 (87.33%) aligned concordantly exactly 1 time`
    `152148 (1.34%) aligned concordantly >1 times`
    `----`
    `1290999 pairs aligned concordantly 0 times; of these:`
      `1166790 (90.38%) aligned discordantly 1 time`
    `----`
    `124209 pairs aligned 0 times concordantly or discordantly; of these:`
      `248418 mates make up the pairs; of these:`
        `190616 (76.73%) aligned 0 times`
        `23514 (9.47%) aligned exactly 1 time`
        `34288 (13.80%) aligned >1 times`
`99.16% overall alignment rate`

`139664 reads; of these:`
  `139664 (100.00%) were paired; of these:`
    `18663 (13.36%) aligned concordantly 0 times`
    `118258 (84.67%) aligned concordantly exactly 1 time`
    `2743 (1.96%) aligned concordantly >1 times`
    `----`
    `18663 pairs aligned concordantly 0 times; of these:`
      `16763 (89.82%) aligned discordantly 1 time`
    `----`
    `1900 pairs aligned 0 times concordantly or discordantly; of these:`
      `3800 mates make up the pairs; of these:`
        `2813 (74.03%) aligned 0 times`
        `357 (9.39%) aligned exactly 1 time`
        `630 (16.58%) aligned >1 times`
`98.99% overall alignment rate`

`13601980 reads; of these:`
  `13601980 (100.00%) were paired; of these:`
    `1548674 (11.39%) aligned concordantly 0 times`
    `11757103 (86.44%) aligned concordantly exactly 1 time`
    `296203 (2.18%) aligned concordantly >1 times`
    `----`
    `1548674 pairs aligned concordantly 0 times; of these:`
      `1373036 (88.66%) aligned discordantly 1 time`
    `----`
    `175638 pairs aligned 0 times concordantly or discordantly; of these:`
      `351276 mates make up the pairs; of these:`
        `257934 (73.43%) aligned 0 times`
        `36753 (10.46%) aligned exactly 1 time`
        `56589 (16.11%) aligned >1 times`
`99.05% overall alignment rate`

`12947386 reads; of these:`
  `12947386 (100.00%) were paired; of these:`
    `1581646 (12.22%) aligned concordantly 0 times`
    `11096437 (85.70%) aligned concordantly exactly 1 time`
    `269303 (2.08%) aligned concordantly >1 times`
    `----`
    `1581646 pairs aligned concordantly 0 times; of these:`
      `1410695 (89.19%) aligned discordantly 1 time`
    `----`
    `170951 pairs aligned 0 times concordantly or discordantly; of these:`
      `341902 mates make up the pairs; of these:`
        `253158 (74.04%) aligned 0 times`
        `34765 (10.17%) aligned exactly 1 time`
        `53979 (15.79%) aligned >1 times`
`99.02% overall alignment rate`

**Sorting**

`samtools sort ERR1797969.bam -o ERR1797969_sorted.bam`
`rm ERR1797969.bam`

`samtools sort ERR1797970.bam -o ERR1797970_sorted.bam`
`rm ERR1797970.bam`

`samtools sort ERR1797971.bam -o ERR1797971_sorted.bam`
`rm ERR1797971.bam`

`samtools sort ERR1797972.bam -o ERR1797972_sorted.bam`
`rm ERR1797972.bam`

`samtools sort ERR1797973.bam -o ERR1797973_sorted.bam`
`rm ERR1797973.bam`

`samtools sort ERR1797974.bam -o ERR1797974_sorted.bam`
`rm ERR1797974.bam`


**Indexing (to load to IGV browser)**

#!/bin/bash

`for i in *.bam`

    `do`
    `echo "Indexing: "$i`
    `samtools index $i $i".bai"`
`done`

Now let's proceed with transcript quantification.


#### Transcript-quantification
> What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?

**Distribution of count** usually has a form of Poisson distribution, and most of the genes are expressed at the low level. It's hard to say how many counts are needed to distinguish the expressed gene from non-expressed, as different genes have different length, and different samples have different sequencing depth. It's better to take into account these factors and use [RPKM value](https://www.rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/). Yet, as samples in your experiment were collected at specific experimental conditions, it's always the researcher's job to decide on minimal RPKM threshold.

For transcript quantification I will use Htseq:

`#!/bin/bash -l`

`#SBATCH -A g2019003`
`#SBATCH -p core`
`#SBATCH -n 2`
`#SBATCH -t 04:00:00`
`#SBATCH -J htseq_counting`
`#SBATCH --mail-type=ALL`
`#SBATCH --mail-user homo.korvin@gmail.com`

`# Load modules`
`module load bioinfo-tools`
`module load htseq`

`for i in ~/transcriptomics_data/aligned_reads/*_sorted.bam `
    `do`
    `echo "Indexing: "$i`
    `htseq-count $i PROKKA_04122019.gtf -f bam -t CDS > ~/ga_course/htseq_counting/$i_htseq_out.txt`
`done`

Now it's time to finish with...

#### Differential expression analysis


**Expression analysis questions**

> - What effect and implications has the p-value selection in the expression results?
> - What is the q-value and how does it differ from the p-value? Which one should you
> use to determine if the result is statistically significant?
> - Do you need any normalization step? What would you normalize against? Does
> DESeq do it?
> - What would you do to increase the statistical power of your expression analysis?

**The P-value** gives the probability to observe your effect size (the measured difference in mean expression of a particular gene between samples) given that the null hypothesis (there is no difference between samples) is true. As we need to control for false positives we look for adjusted p-values (q-values), as more significant results will be for data with the higher number of genes just by chance.

**The q-values** are adjusted p-values. We need to adjust the p-value while doing multiple comparisons in the statistical test. q-value is a parameter, which indicates for every gene how many p-values in the list of genes we should expect with a value less than this to be false positives. Usually, to control for false positives we take those genes that have q-value less than 5%.

We normally need **normalization step** to normalize for sequencing depth and gene length (see RPKM), but DEseq does it automatically, we need to provide raw counts for input.

**Power** = Pr (reject H0 | H1 is true)

There are two ways to increase statistical power: to increase sample size n (the greater the sample size, the greater the power of the test), and to increase the significance level α of statistical test (the higher the significance level, the greater the power of the test). We cannot increase sample size because samples are already collected, so the best way to increase the power at the analysis stage of the experiment is to increase probability α

> - If your expression results differ from those in the published article, why could it be?
> - How do the different samples and replicates cluster together?

Please see reflections on that below.

Let's open R Studio and analyze our data with DESeq2.

**Load libraries**

`source("https://bioconductor.org/biocLite.R")`
`#biocLite("DESeq2")`
`library(DESeq2)`
`library(ggplot2)`
`library(pheatmap)`
`library(apeglm)`

**Load data**

`directory <- "/home/erik/sweden/courses/2nd_semester/Genome_Analysis/ga_course/de_analysis/input-tables/htseq_counting/for-r"`
`setwd("/home/erik/sweden/courses/2nd_semester/Genome_Analysis/ga_course/de_analysis/input-tables/htseq_counting/for-r")`

`sampleFiles_Serum <- grep("Serum",list.files(directory),value=TRUE)`
`sampleCondition_Serum <- sub("(.*Serum).*","\\1",sampleFiles_Serum)`
`sampleTable_Serum <- data.frame(sampleName = sampleFiles_Serum,`
                          `fileName = sampleFiles_Serum,`
                          `condition = sampleCondition_Serum)`

`sampleFiles_BH <- grep("BH",list.files(directory),value=TRUE)`
`sampleCondition_BH <- sub("(.*BH).*","\\1",sampleFiles_BH)`
`sampleTable_BH <- data.frame(sampleName = sampleFiles_BH,`
                                `fileName = sampleFiles_BH,`
                                `condition = sampleCondition_BH)`

`sampleCondition <- c(sampleCondition_Serum, sampleCondition_BH)`
`sampleTable <- merge(sampleTable_BH, sampleTable_Serum, all=TRUE)`

`ddsHTSeq <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable,`
                                       `directory = directory,`
                                       `design= ~ condition)`

**Pre-filtering**

`keep <- rowSums(counts(ddsHTSeq)) >= 10`
`ddsHTSeq <- ddsHTSeq[keep,]`
`dds <- ddsHTSeq `

**Choosing the reference condition**

`dds$condition <- relevel(dds$condition, ref = "BH")`

**DE analysis**

`dds <- dds[, dds$condition %in% c("Serum","BH") ]`
`dds <- DESeq(dds)`
`res <- results(dds)`
`res`

`res <- results(dds, name="condition_Serum_vs_BH")`
`res <- results(dds, contrast=c("condition","Serum","BH"))`

**Plot PCA**

`rld <- rlogTransformation(dds, blind=TRUE)`

`new_plot <- function (object, intgroup = "condition", ntop = 500, `
                      `returnData = FALSE) `
`{`
  `rv <- rowVars(assay(object))`
  `select <- order(rv, decreasing = TRUE)[seq_len(min(ntop, `
                                                     `length(rv)))]`
  `pca <- prcomp(t(assay(object)[select, ]))`
  `percentVar <- pca$sdev^2/sum(pca$sdev^2)`
  `if (!all(intgroup %in% names(colData(object)))) {`
    `stop("the argument 'intgroup' should specify columns of colData(dds)")`
  `}`
  `intgroup.df <- as.data.frame(colData(object)[, intgroup, `
                                               `drop = FALSE])`
  `group <- if (length(intgroup) > 1) {`
    `factor(apply(intgroup.df, 1, paste, collapse = ":"))`
  `}`
  `else {`
    `colData(object)[[intgroup]]`
  `}`
  `d <- data.frame(PC1 = pca$x[, 1], PC2 = pca$x[, 2], group = group, `
                  `intgroup.df, name = colnames(object))`
  `if (returnData) {`
    `attr(d, "percentVar") <- percentVar[1:2]`
    `return(d)`
  `}`
  `ggplot(data = d, aes_string(x = "PC1", y = "PC2", color = "group")) + `
    `ylim(-20, 20) +`
    `theme_bw() +`
    `geom_point(size = 10) + xlab(paste0("PC1: ", round(percentVar[1] * `
                                                         `100), "% variance")) + ylab(paste0("PC2: ", round(percentVar[2] * `
                                                                                                             `100), "% variance")) + coord_fixed()`
`}`

`new_plot(rld)`

![](https://github.com/zhivkoplias/ga_course/blob/master/de_analysis/rna-seq/PCA-Plot-RNA-Seq.jpeg)

As we see our samples well-clustered together with respect to condition. Let's look which genes contribute most to explained variance difference.

![](https://github.com/zhivkoplias/ga_course/blob/master/de_analysis/rna-seq/PCA-Plot-RNA-Seq-unfiltered.png)

Interestingly, the top 20 genes that contribute most to the variance between groups are hypothetical proteins! Basically, we don't know anything about their function. Let's filter all hypothetical proteins from the expression data and repeat the analysis to see if the difference between groups will remain.

![](https://github.com/zhivkoplias/ga_course/blob/master/de_analysis/rna-seq/LogFoldChange-variance-RNASeq.jpeg)

As we see two groups are quite different, that's good. Let's continue with the analysis. Now let's plot all genes are significantly expressed between groups

**p-values ordering**

`resOrdered <- res[order(-res$log2FoldChange),]`
`summary(res)`

`res05 <- results(dds, alpha=0.001)`
`summary(res05)`

`sum(res05$padj < 0.001, na.rm=TRUE)`

`out of 1523 with nonzero total read count`
`adjusted p-value < 0.001`
`LFC > 0 (up)     : 586, 38% `
`LFC < 0 (down)   : 607, 40% `

![](https://github.com/zhivkoplias/ga_course/blob/master/de_analysis/rna-seq/MA-plot-RNA-Seq.jpeg)

With MA plot we can control all three parameters at the same time: significance level, LogFoldChange, and the number of normalized counts.

Let's count number of significantly expressed genes and save the data.

**Save data**

`save_it <- as.data.frame(resOrdered)`
`save_it <- subset(save_it, padj<0.001)`
`save_it_up <- subset(save_it, log2FoldChange > 2 )`
`save_it_down <- subset(save_it, log2FoldChange < 0.5 )`

`write.table(save_it_up, `
            `file="/home/erik/sweden/courses/2nd_semester/Genome_Analysis/ga_course/de_analysis/rna-seq/genes_up_in_Serum.csv",row.names=TRUE, sep='\t')`
`write.table(save_it_up[0], `
          `file="/home/erik/sweden/courses/2nd_semester/Genome_Analysis/ga_course/de_analysis/rna-seq/genes_up_in_Serum_gene_names.csv", row.names=TRUE, sep='\t')`
          

`write.table(save_it_down, `
            `file="/home/erik/sweden/courses/2nd_semester/Genome_Analysis/ga_course/de_analysis/rna-seq/genes_down_in_Serum.csv",row.names=TRUE, sep='\t')`
`write.table(save_it_down[0], `
            `file="/home/erik/sweden/courses/2nd_semester/Genome_Analysis/ga_course/de_analysis/rna-seq/genes_down_in_Serum_gene_names.csv", row.names=TRUE, sep='\t')`

**Conclusion**

_A comparative analysis of the E745 transcriptome during growth in BHI and in human serum, showed that **860** genes exhibited significantly (q < 0.001 and a fold change in expression of >2 or <0.5 between cultures grown in BHI versus heat-inactivated serum) different expression between these conditions_

I found 832 genes applying the same filtering criteria, where most of them showed a decrease in expression (702 go down, 130 go up). At the same time if I don't filter for hypothetical proteins then the number of genes rises up to 1381. Moreover, it's hard to tell which filtering criteria they used for rowSums counts (I used 10 as default DESeq2 value).

At this point it's still hard to tell which genes are really needed for _Enterococcus faecium_ survival in the bloodstream environment, we need to analyze Tn Seq data as well.