**Quantification questions**

To think about:
- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?
- In the metagenomics project, ​ the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts?

**Expression analysis questions**

To think about:
- If your expression results differ from those in the published article, why could it be?
- How do the different samples and replicates cluster together?
- What effect and implications has the p-value selection in the expression results?
- What is the q-value and how does it differ from the p-value? Which one should you
use to determine if the result is statistically significant?
- Do you need any normalization step? What would you normalize against? Does
DESeq do it?
- What would you do to increase the statistical power of your expression analysis?
- In the metagenomics project, ​ the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data?

_A comparative analysis of the E745 transcriptome during growth in BHI and in human serum, showed that 860 genes exhibited significantly (q < 0.001 and a fold change in expression of >2 or <0.5 between cultures grown in BHI versus heat-inactivated serum) different expression between these conditions (Additional file 4)._

I found 832, 702 go down, 130 go up 

_We identified 37 genes that significantly contributed to growth of E745 in human serum_

I found 31 (27 with significant LogFoldChange), 16 go up, 15 go down (these are essential ones)