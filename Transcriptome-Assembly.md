This page will describe the workflow and explain the analyses used to perform the transcriptome assembly. The softwares used and their estimated running times are available in the project plan.


#Preprocessing - FastQC
For the project, we were given both trimmed and untrimmed RNA illumina reads. Therefore, before starting with the assembly, the untrimmed illumina reads have to be trimmed. Before trimming the illumina reads, they will be quality checked using FastQC, which will be used to compare with the illumina reads after trimming. 

To run FastQC on the untrimmed data I loaded the module 