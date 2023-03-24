Welcome to the Multiple-Sclerosis-RNA-Seq wiki!
Overview
A high-level summary that your classmates, and more importantly, your client (faculty member), should understand. It should be no more than 3 paragraphs.

Context (Description of problem)
A description of the problem at hand, why this project is necessary and what people need to know to assess this project.

Goals:
Our project consists of three main goals, which if met will deem the project as an overall success. 1) Conduct three comparisons of differential expression analysis amongst the three data groups given to us (CFA vs. EAE+Vehicle | CFA vs. EAE+Sephin1 | EAE+Vehicle vs. EAE+Sephin1). 2) Check for variation of gene expression and enriched gene sets through gene set enrichment analysis. 3) Plot our results either on a volcano plot and/or a heatmap. Depending on our findings Sephin1 may be considered as having therapeutic benefits as a treatment for delaying disease onset along with clinical symptoms in mice suffering from EAE.
 
Non-Goals:
We will strictly be working with the data that has been provided for us based on previous research. We plan on reporting our results back to Dr. Chen regardless of whether or not they align with our or her proposed hypothesis.  

Proposed Solution
Walk through a user experience to formalize your solution. Feel free to include many sub-sections and diagrams.
1. The three experimental groups (comparisons) given to us (listed below which are on class servers) as gz files will be ran through Kallisto program.
----> CFA group (negative control- no disease)
----> EAE treated with vehicle group (EAE+Vehicle)
----> EAE treated with Sephin1 group (EAE+Sephin1)
2. The three output files produced by kallisto for each comparisons listed above will be then read in by Sleuth.
3. A model will be produced by each of the comparisons by Sleuth which will be then used to perform differential expression analysis of gene isoforms.
4. Using a web-based tool such as WebGestalt, the sleuth output will be used for gene set enrichment analysis that will allow for the extraction of biological insight from genes of interest.
5. Differential expression analysis might include diagrams such as graph showing the significantly changed pathways, heatmaps, and/or volcano plot.

Milestones
A list of measurable checkpoints. This is essential to determine if you are on-track to complete the project or if you are falling behind. My recommendation: determine your milestones after you have written the rest of your design doc. Weekly milestones are recommended as they will keep your team on task. Your team’s milestones will also be highlighted in your initial group presentation.
I suggest you build a table with weeks as rows and group members as columns. In each cell, note what each person will plan to accomplish that week. The level of granularity for these tasks is up to you; this may be one ‘evolving’ section of the document as specifics of the functionality becomes clearer.
