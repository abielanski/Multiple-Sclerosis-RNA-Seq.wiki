Welcome to the Multiple-Sclerosis-RNA-Seq wiki!
# Overview
Multiple sclerosis (MS) is a chronic, autoimmune disease in which the immune system eats away at the protective covering (myelin) of nerves. This disease is most often diagnosed in young adults. In MS, resulting nerve damage disrupts communication between the brain and the body, resulting in sensory, motor, and cognitive impairments. The most common type of multiple sclerosis is relapse-remitting. With this type, flare-ups (relapses) of the disease occur, and in between these flare-ups, there are periods of recovery (remissions). Most patients diagnosed with MS start off with this type before it progresses to a stage of permanent neurological damage. Although the cause of multiple sclerosis is unknown, some of its pathological properties include destruction of oligodendrocytes (the myelin-producing cells of the CNS), demyelination, and axon degeneration. 

Multiple sclerosis is deemed as an immune-mediated inflammatory demyelinating disorder. There have been multiple studies focused on the therapeutic potential of inflammatory and autoimmune regulators. In a previous study, they have demonstrated that the integrated stress response (ISR) is triggered in oligodendrocytes by CNS inflammation. ISR is a protective response activated by various cytotoxic sources, such as reactive nitrogen oxide species and glutamate excitotoxicity, involved in MS pathogenesis. This response reduces the cytotoxic sources’ impact of inflammation of oligodendrocytes. This response is initiated by phosphorylation of eIF2α to decrease protein translation and selectively allow for the synthesis of protective proteins. The integrated stress response is terminated by dephosphorylation of eIF2α by GADD34-PP1c complex. The small molecule Sephin1 inhibits eIF2α dephosphorylation, thereby prolonging the protective response. 

Dr. Chen’s lab tested the effectiveness of Sephin1 in shielding oligodendrocytes against inflammatory stress. They confirmed that Sephin1 extended the duration of eIF2α phosphorylation in stressed primary oligodendrocyte cultures. By using the EAE (Experimental Autoimmune Encephalomyelitis) mouse model of MS, they demonstrated that Sephin1 delayed the onset of clinical symptoms, which correlated with an extended integrated stress response and reduced oligodendrocyte and axon loss. 


## Context:
A description of the problem at hand, why this project is necessary and what people need to know to assess this project.

### Goals:
Our project consists of three main goals, which if met will deem the project as an overall success. 1) Conduct three comparisons of differential expression analysis amongst the three data groups given to us (CFA vs. EAE+Vehicle | CFA vs. EAE+Sephin1 | EAE+Vehicle vs. EAE+Sephin1). 2) Check for variation of gene expression and enriched gene sets through gene set enrichment analysis. 3) Plot our results either on a volcano plot and/or a heatmap. Depending on our findings Sephin1 may be considered as having therapeutic benefits as a treatment for delaying disease onset along with clinical symptoms in mice suffering from EAE.
 
#### Non-Goals:
We will strictly be working with the data that has been provided for us based on previous research. We plan on reporting our results back to Dr. Chen regardless of whether or not they align with our or her proposed hypothesis.  

##### Proposed Solution:
Walk through a user experience to formalize your solution. Feel free to include many sub-sections and diagrams.
1. The three experimental groups (comparisons) given to us (listed below which are on class servers) as gz files will be ran through Kallisto program.
* CFA group (negative control- no disease)
* EAE treated with vehicle group (EAE+Vehicle)
* EAE treated with Sephin1 group (EAE+Sephin1)
2. The three output files produced by kallisto for each comparisons listed above will be then read in by Sleuth.
3. A model will be produced by each of the comparisons by Sleuth which will be then used to perform differential expression analysis of gene isoforms.
4. Using a web-based tool such as WebGestalt, the sleuth output will be used for gene set enrichment analysis that will allow for the extraction of biological insight from genes of interest.
5. Differential expression analysis might include diagrams such as graph showing the significantly changed pathways, heatmaps, and/or volcano plot.

###### Milestones: 
A list of measurable checkpoints. This is essential to determine if you are on-track to complete the project or if you are falling behind. My recommendation: determine your milestones after you have written the rest of your design doc. Weekly milestones are recommended as they will keep your team on task. Your team’s milestones will also be highlighted in your initial group presentation.
I suggest you build a table with weeks as rows and group members as columns. In each cell, note what each person will plan to accomplish that week. The level of granularity for these tasks is up to you; this may be one ‘evolving’ section of the document as specifics of the functionality becomes clearer.
