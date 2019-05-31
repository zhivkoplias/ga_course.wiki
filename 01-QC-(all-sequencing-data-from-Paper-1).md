**FASTQ file questions**
> - What is the structure of a FASTQ file?
> - How is the quality of the data stored in the FASTQ files? How are paired reads
> identified?
> - How is the quality of your data?
> - What can generate the issues you observe in your data? Can these cause any
> problems during subsequent analyses?

To understand how quality control is done I need to get familiar with the structure of FASTQ-file first.

![](https://github.com/zhivkoplias/ga_course/blob/master/wiki/pictures/fastq-file-structure.png)

_Figure 2. Example of FASTQ file. It describes the result of NGS experiment: sequencing reads. The first line is a header: the header is unique for every read sequence in file. The second line is read sequence. The third line is quality score for every nucleotide in read sequence ([Phred score](https://en.wikipedia.org/wiki/Phred_quality_score))_

The structure of FASTQ file is shown above. For the sake of storage, the quality of each nucleotide is stored by just one symbol. That's why Phred quality score is used. Every read pair have the same header, so it's easy to identify forward and reverse reads that come from the same sequenced DNA fragment. Reflections on the quality of my data as well as possible issues that may cause problems during subsequent analyses are done below.

**Trimmomatic questions**
> To think about:
> - How many reads have been discarded after trimming?
> - How can this affect your future analyses and results?
> - How is the quality of your data after trimming?
> - What do the LEADING, TRAILING and SLIDINGWINDOW options do?

With LEADING option we specify quality threshold for nucleotides at 5' end, and with TRAILING option we specify quality threshold for nucleotides at 3' end of the read. For SLIDINGWINDOW we need to specify window size: it performs
sliding window trimming approach: it clips the read once the average quality within the window falls below a threshold.

Everything else is explained below.



**FastQC**

Let's get familiar with the output of FastQC

#### QC of Genomic data
**Illumina reads**

Illumina reads: quality per read, raw data. For the sake of space the FastQC output only for one pair of reads is shown, as the quality for all samples from the same experiment was the same.

**Forward reads:**

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/Genomics/Illumina/raw/E745-1.L500_SZAXPI015146-56_1_clean_fastqc_Images/per_base_quality.png)

As we see all reads have perfect quality, the average quality, as well as variance, never drops below 30 (which means that the chances that this base is called incorrectly are 1 in 1000). Note, that reads are 90 bp long, therefore it was preprocessed before as the standart Illumina read length is 100.

**Reverse reads:**

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/Genomics/Illumina/raw/E745-1.L500_SZAXPI015146-56_2_clean_Images/per_base_quality.png)

As we see reads have the less perfect quality, especially at their ends. This is because Illumina sequencing is done by the synthesis of many copies of the same DNA molecules at the same time, and as time goes by, synthesis becomes desynchronized due to the bias of processivity rate of different DNA polymerase molecules. [More about it](https://sequencing.qcfail.com/articles/loss-of-base-call-accuracy-with-increasing-sequencing-cycles/). But still, quality is acceptable.

**QC of Genomic data: Pacbio reads**

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/Genomics/PacBio/m131023_233432_42174_c100519312550000001823081209281335_s1_X0.1.subreads_fastqc_Images/per_base_quality.png)

Usually, the accuracy of Pacbio sequencing data is about 85-90%, therefore if our Phred score on average is 6 it means that the accuracy is 86% which is fine. Unfortunately, there is nothing we can do it to improve the quality. Note, that the quality is not biased towards the end, as with Pacbio we sequence one molecule at the time, not the whole cluster.

**QC of RNA-Seq data: Illumina reads**

Raw data:

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/Transcriptomics/RNA-Seq/raw/trim_paired_ERR1797969_pass_1_fastqc_Images/per_base_quality.png)

Trimmed data:

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/Transcriptomics/RNA-Seq/trimmed/Serum_trim_paired_ERR1797969_pass_1_trimmed_fastqc_Images/per_base_quality.png)

Nothing has changed, as reads were already filtered

**QC of Tn-Seq data: Illumina reads**

Raw data:

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/Transcriptomics/Tn-Seq/raw/trim_ERR1801012_pass_fastqc_Images/per_base_quality.png)

And adapters:

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/Transcriptomics/Tn-Seq/raw/trim_ERR1801012_pass_fastqc_Images/per_base_sequence_content.png)

Trimmed data:

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/Transcriptomics/Tn-Seq/trimmed/Tn-Seq_BHI_trim_ERR1801012_pass_fastqc_Images/per_base_quality.png)

And no more adapters:

![](https://github.com/zhivkoplias/ga_course/blob/master/fastqc-reports/Transcriptomics/Tn-Seq/trimmed/Tn-Seq_BHI_trim_ERR1801012_pass_fastqc_Images/per_base_sequence_content.png)