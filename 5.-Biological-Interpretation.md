# Method
For the biological interpretation, I am using the results from the differential expression, more specifically the 10 most varying genes from the heatmap. For all of these 10 genes, I find their respective position (which contig and start/stop bp) in the BRAKER annotation file, and then try to find genes located at those contigs and start/stop positions in the EGGnog-mapper annotation file. After that I can extract ID and name of the gene and use that to search for the genes functionality. As standard, I start by searching NCBI for that gene to see if there is any documentation on its function. After that I browse scientific articles for a more in depth explanation of their functionality. 

# Result
The ten most varying genes, their regulation and name are presentd in table 5. <br />
*Table 5. 10 most varying genes and their protein names. Color indicates up (red)- and down (blue)-regulation of the genes in the aril.* <br />
<img width="463" alt="image" src="https://user-images.githubusercontent.com/98014460/168593873-cfbb4259-5956-4fc1-8e1e-2657be621397.png"> <br />

From the ten genes presented above, two genes were chosen as these have an important function for fruit tissue, compared to stem, leaf and root (non-fruit tissue). Presented in table 6. <br />
*Table 6. Proteins with fruit-specific importance. Up- and down- regulation in arils with respect to stem, root and leaf.* <br />
<img width="722" alt="image" src="https://user-images.githubusercontent.com/98014460/168599643-b7048e7b-0e7a-4700-90c0-1b7793d84cdc.png"> <br />

# Discussion
At the end I found 2 genes that, from a fruit-tissue standpoint, plays a functionally important role. These two genes are not the same as they found in the paper. This is quite expected considering I am only analysing one out of many hundred (600+) scaffolds. The two genes I found are a Oleosin 1-like protein and a Thaumatin-like protein. I found out that Oleosin plays an important role in lipid seed accumulation, improving freezing tolerance of the seeds [1]. This is quite obvious why this would be up-regulated in the aril and not in the stem, root or leaf. The other protein, Thaumatin-like protein, also plays a critical role in the survival of the aril. Thaumatin is a stress responsive protein that is involved in inducing osmotolerance in plants [2]. These proteins works excellent against fungis, as they can increase their membrane permeability, causing their membrane potential to dissipate. <br />

For this last analysis, I have only been focusing on fruit-tissue specific proteins that are either up- or down-regulated. Therefore, I have only been finding the functions of the genes from the first PCA. For further studies, one could analyse the functions of the most varying genes between the two cultivates Musang King and Monthong. It would also be interesting to focus on the irregularities found withing the HeatMap / PCA. This could be for example why the gene EOY22033 (UDP-glycosyltransferase) is very highly up-regulated compared to stem and root, or why one of the Musang King aril replicates (aril 3) deviates in expression a lot from the other two aril replicates. 


# References
1. Gene [Internet]. Bethesda (MD): National Library of Medicine (US), National Center for Biotechnology Information; 2004 – [cited 2022 05 16]. Available from: [https://www.ncbi.nlm.nih.gov/gene?Db=gene&Cmd=DetailsSearch&Term=828617](https://www.ncbi.nlm.nih.gov/gene?Db=gene&Cmd=DetailsSearch&Term=828617) <br />
2. Bashir, M. A., Silvestri, C., Ahmad, T., Hafiz, I. A., Abbasi, N. A., Manzoor, A., Cristofori, V., & Rugini, E. (2020). Osmotin: A Cationic Protein Leads to Improve Biotic and Abiotic Stress Tolerance in Plants. Plants (Basel, Switzerland), 9(8), 992. [https://doi.org/10.3390/plants9080992](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7464907#)