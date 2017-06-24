## Welcome to the PseudoLasso_v2 wiki!

### Summary
PseudoLasso addresses the multiple alignments issue arises from Pseudogenes. In this approach, we group the homologous genomic regions into different communities using a community detection algorithm, followed by building a linear regression model separately for each community with the sparsity constraint. The model learned from the training set is then applied to the testing.

### Overall Workflow
![](http://www.rna-seqblog.com/wp-content/uploads/2016/07/pseudo.png)