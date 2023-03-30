'''Objective''': Homework :GSEA <br>
'''Time Estimated''': 1 hr '''Taken''': <br>
'''Start Date''': 03/29/2023 <br>
'''End Date''': <br>

== Parameters ==
[mesenchymal vs immuno rank fileLinks to an external site.](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
genesets from the [baderlab genesetLinks to an external site.](http://download.baderlab.org/EM_Genesets/) collection from March 1, 2021 containing GO biological process, no IEA and pathways.
maximum geneset size of 200
minimum geneset size of 15
gene set permutation


== Questions asked in homework==

1. Explain the reasons for using each of the above parameters.
Ranked list because non-thresholded analysis requires a ranked list of genes.
Geneset used from Bader lab 
Maximum gene set size so genesets with such a wide range of genes in it that is not significant does not get picked up
Minimum gene set, so small genesets do not skew the data

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:
 
Msenchymal: HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDBHALLMARK%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION
- What is its pvalue, ES, NES and FDR associated with it.
p-value: 0.00, ES: 0.87, NES: 2.54, FDR: 0.0
 - How many genes in its leading edge?
147
 - What is the top gene associated with this geneset.
FBN1

Immunoreactive: HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDBHALLMARK%HALLMARK_INTERFERON_ALPHA_RESPONSE
- What is its pvalue, ES, NES and FDR associated with it.
p-value: 0.00, ES: -0.86, NES: -2.91, FDR: 0.0
- How many genes in its leading edge?
79
 - What is the top gene associated with this geneset.
PROCR