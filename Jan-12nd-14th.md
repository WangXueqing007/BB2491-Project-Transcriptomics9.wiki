### Poster making session! 
* Though on Jan 11st, the landscape of our poster was basically settled down, for the interpretation of our results we still need to add some solid information. To make it into an integrity, I put what we have searched and learnt in these three days together:     
   > * Aim: To investigate the differential expression and enrich regulated pathways through the progression process of hepatocellular carcinoma.    
   > * Background: Nonalcoholic fatty liver disease is marked by accumulation of lipid in the liver, with a histological spectrum from steatosis to the most extreme case, nonalcoholic steatohepatitis (NASH). This may lead to the development of HCC. HCC is the most common primary malignancy of the liver with a low 5-year survival rate. Transcript analysis can provide mechanistic insights into its oncogenic process, and suggest potential early diagnostic biomarkers.
   > * Methods (main): DESeq2, Piano     
   > * Results: We agreed to include four figures. Through these intensive literature searching days, finally I got to know a few of the annotations of our findings: 
   > #### HS volcano plot: 
   > ![HS DESeq2](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/blob/master/Plots/from_others/volcanoHS.png)
   > * 5 differentially expressed genes, all up-regulated.
   > * CCL2, CCL20--chemokines       
   > * CHIT1--chitin degradation      
   > * KRT23--keratin formation. A marker for hepatitis and liver injury, proposed to be a marker for steatohepatitis and the progression to HCC (N->C). It is kind of weird that in our result it shows up in H->S stage, but it can be explained such that we don't have detailed information about the patient phenotypes until a late stage.     
   > * LOXL4--the synthesis of proteins essential to the biogenesis of connective tissue and regulator of collagen matrix
formation.          
   > #### SN volcano plot:     
   > ![SN volcano plot](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/blob/master/Plots/from_others/volcanoSN.png)
   > * 5 differentially expressed genes, all down-regulated.      
   > * LRFN5--cell-cell adhesion       
   > * DNAH5--force generation for respiratory cilia        
   > * RAB3B--protein transport         
   > * IL1RL1--IL-33 receptor
   > * SAA1--a major acute phase protein
   > * The inflammation and damage in relation to NASH may correspond to the decreased expression of genes involving immune molecules, i.e. relative cells are not adherent to their neighbors and thus more prone to mobilize.          
   > #### NC volcano plot:       
   > ![NC volcano](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/blob/master/Plots/from_others/volcanoNC.png)
   > * A bunch of up- or down-regulated genes detected.      
   > * PNPLA3, PCSK9 and FASN: either potential or FDA-approved drug targets, are strongly involved in the metabolism of fatty acids. Further info I collected: [PNPLA3, PCSK9 and FASN](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/wiki/PNPLA3,-PCSK9,-FASN-info)       
   > * While multiple new mechanisms have been implicated in the development of HCC in NASH, further prospective long-term studies are needed to validate these findings.       
   > #### KEGG pathway network in all stages:           
   > ![Network](https://github.com/WangXueqing007/BB2491-Project-Transcriptomics9/blob/master/Plots/from_others/Network_done_v2.png)     
   > * Fatty acid metabolism pathway, involved in all three stages; other related pathways are mainly amino acid pathways.        
* I would say that through these days I actually learn about the solid biological meanings of our results. For almost all the genes in our findings, I have totally no idea of them. From the beginning, I was more focused on the technical operation of the tools, and even when I was doing literature searching, I just collected info regarding the genes and pathways we found, without thinking much about why they are differentially expressed or giving out any hypothesis basing on my current knowledge. Through the last three intensive working days I got to know more about HCC and each stage of it, their pathologies, current research status, as well as the suggested drug targets.       