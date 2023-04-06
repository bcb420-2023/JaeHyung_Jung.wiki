'''Objective''': g:profiler <br>
'''Time Estimated''': 1 hr '''Taken''': <br>
'''Start Date''': 04/06/2023 <br>
'''End Date''': 04/06/2023 <br>

I conducted this homework assignment past the due date. I'm conducting this assignment in the hopes I could be able to get the mark. <br>
Thank you. <br>

== Homework Question == 

Use this list of genes:[genelist.txtLinks to an external site.](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as your query set and run a [g:profilerLinks to an external site.](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis with the following parameters: <br>

- Data sources : Reactome, Go biologoical process, and Wiki pathways <br>
- Multiple hypothesis testing - Benjamini hochberg <br>
Answer the questions below: <br>

1. What is the top term returned in each data source? <br>
GO: immune system process <br>
Reactome: Immune System<br>
Wikipathways: Allograft rejection<br>

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term) <br>
GO: 21128 <br>
Reactome: 10777 <br>
Wiki: 7899 <br>


3. How many genes from our query are found in the above genesets?
GO: 2683 <br>
Reactome: 2041 <br>
Wiki: 88<br>

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?
Yes it did change the results except for wiki. <br>
GO: antigen processing and presentation <br>
Reactome: immunoregulatory interactions between a lymphoid and a non-lymphoid cell  <br>
Wiki: Allograft rejection <br>

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?
Types of ovarian cancer by Cancer research UK (https://www.cancerresearchuk.org/about-cancer/ovarian-cancer/types).
- Epithelial ovarian cancer <br>
- Germ cell ovarian tumours <br>
- Sex cord stromal tumours <br>
- Borderline ovarian tumours <br>
I'm not sure what it has to do with the 4, but I believe the cancer has to do something with lymphocytes. <br>

== Conclusion ==
g:profiler is a very quick and easy tool for pathway analysis. The problem I encountered in my assignment was that datasets that are too large are not possible on the  web browser. In the future should use if available the app or through R. 

