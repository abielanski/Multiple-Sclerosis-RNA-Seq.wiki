Welcome to the Multiple-Sclerosis-RNA-Seq wiki!
# Overview:
Multiple sclerosis (MS) is a chronic, autoimmune disease in which the immune system eats away at the protective covering (myelin) of nerves. This disease is most often diagnosed in young adults. In MS, resulting nerve damage disrupts communication between the brain and the body, resulting in sensory, motor, and cognitive impairments. The most common type of multiple sclerosis is relapse-remitting. With this type, flare-ups (relapses) of the disease occur, and in between these flare-ups, there are periods of recovery (remissions). Most patients diagnosed with MS start off with this type before it progresses to a stage of permanent neurological damage. Although the cause of multiple sclerosis is unknown, some of its pathological properties include destruction of oligodendrocytes (the myelin-producing cells of the CNS), demyelination, and axon degeneration. 

Multiple sclerosis is deemed as an immune-mediated inflammatory demyelinating disorder. There have been multiple studies focused on the therapeutic potential of inflammatory and autoimmune regulators. In a previous study, they have demonstrated that the integrated stress response (ISR) is triggered in oligodendrocytes by CNS inflammation. ISR is a protective response activated by various cytotoxins, such as reactive nitrogen oxide species and glutamate excitotoxicity, involved in MS pathogenesis. This response reduces the cytotoxins' impact of inflammation of oligodendrocytes. This response is initiated by phosphorylation of eIF2α to decrease protein translation and selectively allow for the synthesis of protective proteins. The integrated stress response is terminated by dephosphorylation of eIF2α by GADD34-PP1c complex. Sephin1 inhibits eIF2α dephosphorylation, thereby extending the protective response of ISR.

Dr. Chen’s lab tested the effectiveness of Sephin1 in shielding oligodendrocytes against inflammatory stress. They confirmed that Sephin1 extended the duration of eIF2α phosphorylation in stressed primary oligodendrocyte cultures. By using the EAE (Experimental Autoimmune Encephalomyelitis) mouse model of MS, they demonstrated that Sephin1 delayed the onset of clinical symptoms, which correlated with an extended integrated stress response and reduced oligodendrocyte and axon loss. 
              
 ![image](https://user-images.githubusercontent.com/125702940/227606387-64a834a2-beed-48ac-aa00-978079e0c184.png)


# Context:
Multiple Sclerosis (MS)  is a degenerative disorder characterized by decreased mobility and motor function. It’s caused by the body’s own immune system attacking myelin, a protective coating that protects neurons. Without myelin, neurons degrade, and become incapable of properly functioning, thereby causing the symptoms seen in MS patients. Sephin1 is a molecule predicted to prolong a molecular pathway called the Integrated Stress Response, a pathway that can help save oligodendrocytes (a glial cell that helps produce myelin) from cytotoxins produced during inflammation. This could potentially serve as a treatment to MS- the exacerbation of the Integrated Stress Response saves oligodendrocytes, which help myelinate the neurons that get demyelinated in patients with MS.

# Goals:
Our project consists of three main goals, which if met will deem the project as an overall success.
 1) Conduct three comparisons of differential expression analysis amongst the three data groups given to us (CFA vs. EAE+Vehicle | CFA vs. EAE + Sephin1 | EAE + Vehicle vs. EAE + Sephin1). 
2) Check for variation of gene expression and enriched gene sets through gene set enrichment analysis. 
3) Plot our results either on a volcano plot and/or a heatmap. 

Depending on our findings Sephin1 may be considered as having therapeutic benefits as a treatment for delaying disease onset along with clinical symptoms in mice suffering from EAE.
 
# Non-Goals:
We will strictly be working with the data that Dr. Chen has provided for us based on previous research. We plan on reporting our results back to Dr. Chen regardless of whether or not they align with our or her proposed hypothesis.  

# Proposed Solution:
1. The three experimental groups given to us (listed below which are on class servers) as gz files will be ran through Kallisto program.
* CFA group (negative control- no disease)
* EAE treated with vehicle group (EAE + Vehicle)
* EAE treated with Sephin1 group (EAE + Sephin1)
2. The three output files produced by Kallisto for each experimental groups listed above will be then read in by Sleuth. Comparisons between the groups will be done using Sleuth.
* CFA vs. EAE + Vehicle
* CFA vs. EAE + Sephin1 
* EAE + Vehicle vs. EAE + Sephin1

3. A model will be produced by each of the comparisons by Sleuth which will be then used to perform differential expression analysis of gene isoforms.
4. Using a web-based tool such as WebGestalt, the sleuth output will be used for gene set enrichment analysis that will allow for the extraction of biological insight from genes of interest.
5. Differential expression analysis might include diagrams such as graph showing the significantly changed pathways, heatmaps, and/or volcano plot.
![image](https://user-images.githubusercontent.com/125702940/227602490-c9045c8c-856c-4b2c-a132-7d6c82f58ff3.png)


# Milestones: 
![image](https://user-images.githubusercontent.com/125702940/233714334-784961e0-db98-46c8-b889-234a7891b4f6.png) 

April 24- Convert transcript IDs to gene IDs using Biomart. Utilize Wald test in sleuth to generate beta coefficients to create a table with gene IDs and their beta coefficients. Run WebGestalt using the table for gene set enrichment analysis that will allow for the extraction of biological insight from genes of interest and generate visualization plots.
	

**Weekly milestones are subject to change

# Roadblocks and troubleshooting:

March 27th: Getting the correct outputs from Kallisto and rewriting Sleuth code (resolved)

-Kallisto: Defining sample groups and their corresponding FASTQ files

-Unable to find any target data under the Qval and Pval filters we have placed when running Sleuth

(resolved, 3/31): Re-ran Kallisto, changing the parameters from pair-end reads to single end reads. Kallisto output files can be seen in the kallisto&sleuth_results folder. 

April 3rd & 10th: Producing the correct format of the sleuth output to be used in WebGestalt 

-Converting transcript ids into gene ids to generate a file acceptable by WebGestalt

(troubleshooting attempt 1, 4/10): using BioMart to convert from Transcript IDs (output format from Sleuth) into Gene IDs (format required by WebGestalt).

April 15: Attempting to use Biomart to convert target_id (transcript ids) that are in fdr05_results.csv to gene ids to generate a rnk file to be used in Webgestalt.

May 1: Had trouble splitting the initial combined RNK files into three RNK files which pertain to each of the three comparisons.

May 2-4: Could not find any FDR (qval) under 0.10