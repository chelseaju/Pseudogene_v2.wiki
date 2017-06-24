## Welcome to the PseudoLasso_v2 wiki!

### Summary
PseudoLasso addresses the multiple alignments issue arises from Pseudogenes. In this approach, we group the homologous genomic regions into different communities using a community detection algorithm, followed by building a linear regression model separately for each community. The model learned from the training set is then applied to the testing.

Given a list of transcripts, the training set is generated through simulation. An example simulator would be RNAseqSim. The expected read count of each transcript can be computed from the simulated reads. These reads are then aligned to the reference genome using one of the popular mappers, such as TopHat2. Based on the alignment results, transcripts can be clustered into several communities depending on a number of reads shared by transcripts. For each community, a linear regression model is built. The coefficients of each gene contributing to the real abundance are estimated through the observed counts (from alignment results), and the real abundance (from the simulated ground truth), with the sparsity constraint. The model can be applied to other testing datasets.

### Overall Workflow
![](http://www.rna-seqblog.com/wp-content/uploads/2016/07/pseudo.png)