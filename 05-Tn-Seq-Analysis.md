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

#Load modules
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

**Load libraries**

`source("https://bioconductor.org/biocLite.R")`
`library(DESeq2)`
`library(apeglm)`
`library(pheatmap)`
`library(ggplot2)`

**Load data**

`directory <- "/home/erik/sweden/courses/2nd_semester/Genome_Analysis/ga_course/de_analysis/input-tables/htseq_counting_tnseq/htseq_counts/for-pca/"`
`setwd("/home/erik/sweden/courses/2nd_semester/Genome_Analysis/ga_course/de_analysis/input-tables/htseq_counting_tnseq/htseq_counts/for-pca/")`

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

**DE Analysis**

`dds <- dds[, dds$condition %in% c("Serum","BH") ]`
`dds <- DESeq(dds)`
`res <- results(dds)`
`res`

res <- results(dds, name="condition_Serum_vs_BH")
res <- results(dds, contrast=c("condition","Serum","BH"))

**Log fold change shrinkage for visualization and ranking**

`resLFC <- lfcShrink(dds, coef="condition_Serum_vs_BH", type="apeglm")`
`resOrdered <- resLFC[order(resLFC$padj),]`
`resOrdered`

`res05 <- results(dds, alpha=0.05)`
`summary(res05)`
`sum(res05$padj < 0.05, na.rm=TRUE)`

**PCA on DE data**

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
    `ylim(-7, 7) +`
    `theme_bw() +`
    `geom_point(size = 5) + xlab(paste0("PC1: ", round(percentVar[1] * `
                                                        `100), "% variance")) + ylab(paste0("PC2: ", round(percentVar[2] * `
                                                                                                            `100), "% variance")) + coord_fixed()`
`}`

`new_plot(rld)`

![](https://github.com/zhivkoplias/ga_course/blob/master/de_analysis/tn-seq/PCA_DE_both_outliers.jpg.jpeg)

As we can see our sample are no so well clustered together, as samples of RNA Seq. The variance between one of the not-inactivated by heat Serum samples and the rest Serum samples is not very tolerable. Let's exclude the outlier, repeat the analysis with DESeq2 and plot PCA again.

![](https://github.com/zhivkoplias/ga_course/blob/master/de_analysis/tn-seq/PCA_DE_with_Human_outlier.jpg.jpeg)

As the total variance has changed, the disposition is different. Now we can see that another sample has quite different expression. Let's remove it as well.

![](https://github.com/zhivkoplias/ga_course/blob/master/de_analysis/tn-seq/PCA_on_DE_after_filtering.jpg.jpeg)

Now it's better. 

Let's look at the most variable genes.

**Heat map**

`rld <- rlog(dds)`
`resultsdds <- results(dds)`


`topVarGenes <- head(order(-rowVars(assay(rld))),20)`

`mat = assay(rld)[ head(order(res$padj),20), ] # select the top 30 genes with the lowest padj`
`mat = mat - rowMeans(mat) # Subtract the row means from each value`
`df <- as.data.frame(colData(rld)[,"condition"])`
`colnames(mat) <- c("BH-1","BH-2","BH-3","Serum-1","Serum-2","Serum-3","Serum-4")`
`colnames(df) <- "Condition"`
`rownames(df) <- colnames(mat)`

`pheatmap(mat, annotation_col=df)`

![](https://github.com/zhivkoplias/ga_course/blob/master/de_analysis/tn-seq/Heat-map-Tn-Seq.jpeg)

It looks much more interesting than RNA Seq variance between groups! Finally, let's plot MA plot with chosen filtering criteria (p-adj<0.05, LogFoldChange > 2 or 2 < LogFoldChange)

**MA plot**

`counts_table = counts( dds, normalized=TRUE )`

`filtered_norm_counts<-counts_table[!rowSums(counts_table==0)>=7, ]`

`filtered_norm_counts<-as.data.frame(filtered_norm_counts)`
`GeneID<-rownames(filtered_norm_counts)`
`filtered_norm_counts<-cbind(filtered_norm_counts,GeneID)`
`dim(filtered_norm_counts)`
`head(filtered_norm_counts)`

`res_ordered<-res[order(res$padj),]`
`GeneID<-rownames(res_ordered)`
`res_ordered<-as.data.frame(res_ordered)`
`res_genes<-cbind(res_ordered,GeneID)`
`dim(res_genes)`
`head(res_genes)`
`dim(res_genes)`
`res_genes_merged <- merge(res_genes,filtered_norm_counts,by=unique("GeneID"))`
`dim(res_genes_merged)`
`head(res_genes_merged)`
`res_ordered<-res_genes_merged[order(res_genes_merged$padj),]`

`plot(log2(res_ordered$baseMean), res_ordered$log2FoldChange, col=ifelse(res_ordered$padj < 0.05,`
                                                                        `"red","gray67"),main="MA plot (padj<0.05)", xlab = "Mean of normalized counts (log2)", ylab = "Log fold change", xlim=c(2,18),pch=20,cex=1,ylim=c(-7,5.8))`
`abline(h=c(-2,2), col="blue")`

`resSig <- subset(res_ordered, padj<0.05)`

`resSig = resSig[resSig$log2FoldChange > 2 | resSig$log2FoldChange < -2,]`

`genes<-resSig$GeneID`
`mygenes <- resSig[,]`
`baseMean_mygenes <- mygenes[,"baseMean"]`
`log2FoldChange_mygenes <- mygenes[,"log2FoldChange"]`
`text(log2(baseMean_mygenes),log2FoldChange_mygenes,labels=genes,pos=1,cex=0.80, offset = 0.5,adj = c(0,0))`

![](https://github.com/zhivkoplias/ga_course/blob/master/de_analysis/tn-seq/MA-Tn-Seq-final.jpeg)

**Conclusion**
_We identified 37 genes that significantly contributed to growth of E745 in human serum_

I found 31 essential genes (27 with LogFoldChange > 2 or 2 < LogFoldChange), 16 go up, 15 go down. Most genes are related to purine metabolism genes (the same conclusion as in the paper), however, there are a few genes that participate in carbohydrate metabolism. One gene that is involved in carbohydrate uptake (**manZ_5**: part of hosphoenolpyruvate-dependent sugar phosphotransferase system) might be a good candidate for antibiotic targeting, as it is a membrane-associated protein, and a quite distant homolog in primates (huntingtin: 40% homology). The rest are listed below (with know gene names):

dgaR_5, manZ_5, guaB, pyrF, purA, pyrK_1, pyrC, clsA_2, purD, brnQ_1, carB, gtaB_2, steT_1

Most genes that are needed for nucleotide biosynthesis are explained well in literature. For example, as [this paper reports](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2242838/) nucleotide biosynthesis is critical for growth of bacteria in human blood. The same logic applies for carbohydrate uptake, in poor medium it's very important to use any carbohydrate molecules that are available, so to increase the efficiency of uptake it's a good idea to express more proteins that are responsible for that metabolic process.

Genes that are upregulated in Transposon mutants (clsA_1 gene and lytA_2 gene) are responsible for cell wall and cell membrane remodeling, and these pathways appear to be non-essential for _Enterococcus faecium_ when it grows in poor environment.