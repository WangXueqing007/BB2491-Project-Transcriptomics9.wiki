* Metadata and raw counts have been combined. We decided that technical replicates can just be summed up.    
> To-Do List:    
> 1. Try to find out the phenotypes of the patients (e.g. age, weight, sex).    
> 2. Differential Expression analysis (Hopefully will get a list of significantly differentially expressed genes; but what if there is no significant differential expression?)    
> 3. Next stage: Piano, R package, requiring gene set data (e.g. KEGG) and the output of DESeq as inputs, telling the directionally of regulation between 2 adjacent stages.    
> 4. Filter down the results to get statistically significant ones.    
> 5. David--Enrichment analysis, requiring list of genes, can try to get results from different pathway databases (e.g. GO, KEGG, from MSigDB).     
> 6. If have time, look into other tools (e.g. edgeR, Sle)    

> (Inspiration by Lukas) ANOVA test on each gene → Python ← stats models    
> (Inspiration by Lukas) LIMMA for each pairwise comparison  