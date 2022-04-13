This page will describe the workflow and explain the analyses used to perform the transcriptome assembly. The softwares used and their estimated running times are available in the project plan.


#Preprocessing - FastQC
For the project, we were given both trimmed and untrimmed RNA illumina reads. Therefore, before starting with the assembly, the untrimmed illumina reads have to be trimmed. Before trimming the illumina reads, they will be quality checked using FastQC, which will be used to compare with the illumina reads after trimming. 

To run FastQC on the untrimmed data I loaded the module ```Bioinfo-tools``` and ```FastQC```. I then ran the following line of code: <br />
```fastqc -o /home/cabo8003/Project/GenomeAnalysis/analysis/fastqc_untrimmed_illumina/ SRR6040095_scaffold_06.1.fastq.gz SRR6040095_scaffold_06.2.fastq.gz``` <br />
The output was copied to my local computer and viewed in the browser.<br />
![image](https://user-images.githubusercontent.com/98014460/163153040-6e571e3d-387e-472c-9169-f938625a97e8.png)
<br />

