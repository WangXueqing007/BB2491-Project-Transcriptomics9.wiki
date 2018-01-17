### Nov 28th   
#### Morning:     
* Based on the suggestions from the class, tried to choose fro a bunch of popular blogging tools:   
> hml pages   
> overleaf   
> github.com
> wordpress.com    
> Canvas pages   
> Evernote -if shared notes   
The trail of overleaf gets a serious failure. It is my first time to explore website editing tools and I get confused a lot for the differences between the original code-editing stage and the finally displayed contents. Finally I decided to stick to GitHub, which I have used during former bioinformatics courses, but even for that I know little more than uploading code files...     
* Read about the Central paper by William Stafford Noble, get an idea of how to organize the project, and created several folders for the storing of relative files in the future...    
* Had a look of our raw data:    
> * In the raw count file, each column corresponds to a sample, each row corresponds to a transcript name. The values in the cells state how much the transcript is expressed in the sample, and if none, 0.    
> * The metadata file matched each sample name to the individual where it comes from. The individual index contains a letter and three numbers (e.g. N030). I know the samples come from four groups of people but I don't know how to recognize which individual belongs to which group. Further instructions are needed and looking forward to the meeting in the afternoon.    
#### Afternoon:   
* The first group meeting: 
> * From Muhammad, I got to know that the group of the individuals is actually referred to in the index names: H->healthy, S->Steatosis, N->NASH, C->HCC. This makes the data cleaning step easier than I thought: instead of looking into other informations and using specific packages, the data-cleaning can be done simply by python to combine the information from two files.        
> * We will need to pull out the genes corresponding to the transcripts. This information can be got from Ensembl GTF human file. (I don't really get it though, just know that we have a website to look into...)    
> * We can use DESeq2 for differential expression analysis; for me it is really good! I have given a presentation about DESeq and known the rationale of DESeq, and from the lab in the course we have tried to use DESeq.    
> * We settled down a valid timeline, with defined tasks for each week before Christmas:
> - Week 1-Identify replicates, combine transcripts to genes;   
> - Week 2-Differential expression analysis (co-expression network if time allowed)   
> - Week 3-Results validation   
> - After new year: Poster   

