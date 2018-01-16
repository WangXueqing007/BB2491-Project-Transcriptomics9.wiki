* Ok today I finally finished the cleaning-up of data.   
   >Code: [02_cleaning_data_stage2.py](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/blob/master/scripts/02_cleaning_data_stage2.py)         
   >Result (only the first 20 lines are shown since the file is a bit huge):[cleaned_data_sample.tsv](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/blob/master/Results/cleaned_data_sample.tsv)    
   >Statistics: 87 individuals, 190053 transcripts.          
* I also finished rewriting the transcript names into gene names.         
   >Code: [03_transcripts_to_genes.py](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/blob/master/scripts/03_Transcript_to_gene.py)        
   >Statistics: 87 individuals, 164802 transcripts (wrote in gene names) that can be mapped to genes.     
* Then I tried to sum up all the transcripts mapping to the same gene. Initially I wrote a [code](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/blob/master/scripts/04_combine_genes_failed.py).    
   >This takes a long time to run and still doesn't show the result ideally.     
* Write codes to filter out the non-coding genes([06_proteinatlas_filter1.py](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/blob/master/scripts/06_proteinatlas_filter1.py)) as well as not significantly differentially expressed genes([07_p_value_filter2.py](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/blob/master/scripts/07_p_value_filter2.py)). 
  