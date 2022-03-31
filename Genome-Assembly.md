This page will describe the workflow and explain the analyses used to perform the genome assembly. The softwares used and their estimated running time is available in the project plan.

# Assembly - Canu
For the *de novo* genome assembly, the system *Canu* will be used. Canu specializes in assembling PacBio data and automatically corrects and trims the data before assembling. This means that no preprocessing is necessary for our PacBio DNA data. A minimum coverage of 20x is needed and a coverage between 30x-60x is recommended. The PacBio DNA data has a coverage of 30x (according to the researches supplementary table 1). In this project, I will be using a scaffold of the PacBio DNA data, but this should not change the coverage value, and therefore should have a sufficient coverage for using Canu (Canu will determine coverage in the input by itself). 

To run Canu, the parameter *genomesize* was set to 26.5 Mbp after finding the genome size of scaffold 6 in NCBI. *PacBio-raw* will also be specified as our PacBio data has not been pre-processed. The outputs will be saved in the *Analysis* folder. 

The run took 12:16:20 (hrs:min:sec) and the bash script used can be found under code/genome_assembly/canu_assembly.sh