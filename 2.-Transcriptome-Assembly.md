This page will describe the workflow and explain the analyses used to perform the transcriptome assembly. The softwares used and their estimated running times are available in the project plan.


# Quality check - FastQC
For the project, we were given both trimmed and untrimmed RNA illumina reads. Therefore, before starting with the assembly, the untrimmed illumina reads have to be trimmed. Before trimming the illumina reads, they will be quality checked using FastQC, which will be used to compare with the illumina reads after trimming. 

To run FastQC on the untrimmed data I loaded the module ```Bioinfo-tools``` and ```FastQC```. I then ran the following line of code: <br />
```fastqc -o /home/cabo8003/Project/GenomeAnalysis/analysis/fastqc_untrimmed_illumina/ SRR6040095_scaffold_06.1.fastq.gz SRR6040095_scaffold_06.2.fastq.gz``` <br />
The output was copied to my local computer and viewed in the browser.<br />
![image](https://user-images.githubusercontent.com/98014460/163153040-6e571e3d-387e-472c-9169-f938625a97e8.png)
<br />

# Trimming - Trimmomatic
To trim the untrimmed illumina reads, I have chosen to work with Trimmomatic. Trimmomatic allows the user to input forward and reverse illumins reads (by specifying "PE" in the line of code). The input will be the reverse and forward untrimmed illumina reads and 4 output files will be generated. I used the default parameters for trimmomatic (LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36). These parameters tells the script to remove low quality bases (bases with a quality of less than 3) from the end (Trailing) and the beginning (Leading). Trimmomatic will also perform a sliding window (Slidingwindow) approach where the window size is 4 and the average required quality should be 15. The Minlen parameter will remove all reads shorter than 36.

Trimmomatic was run on 2 cores and took 1 min and 38 sec.

# Quality check - FastQC
After the trimming, the quality of the trimmed data is checked again, using FastQC. The result from FastQC is compared to the first quality check done on the untrimmed illumina data to see if any improvement in the reads. FastQC is loaded as desrcibed in the first quality check header of this page. The line of code used will also be the same except for the input used. 
![image](https://user-images.githubusercontent.com/98014460/163322657-a2bac0d2-0f4d-4fd6-a151-21db814181d5.png) <br />

Based on the FastWC results we can see that the mean quality of the reads are generally higher after the trimming. 

# Alignment - STAR
To align the trimmed illumina RNA reads we will use the genome assembly as a reference genome. But before aligning the reads, the reference genome has to be indexed. The indexing and the aligning will be run in 2 seperate scripts, but both of them will utilize STAR. For the indexing, the default parameters were used.  
The indexing job took 52 seconds to complete.
Now we will align the indexed reference genome with the 9 forward and reverse trimmed illumina RNA reads. Default parameters are used for STAR aligning, however, since the default parameters are optimized for mammalian genomes, some parameters may have to be altered if the output is not sufficient. 

STAR was run on 8 cores and took 5 min and 33 sec. The output was 9 .sam files. 

# Assembly - Trinity
After all the illumina RNA reads are assembled, it is time to assemble them with ```Trinity```. In order to run trinity we have to first convert the .sam files into .bam files, then merge and sort the bam files using ```Samtools```. The conversion between .sam and .bam is done in the same way as for the genome assembly, using this line of code: <br />
```samtools view -S -b file.sam > file.bam``` <br />
I then merged all the newly converted .bam files using ```samtools merge```. After merging the files, the merged .bam files are sorted, again using samtools (script can be found in the folder "code", here on github). 

Now that our .bam file is ready, it is time to run Trinity. I am using these parameters ```--max_memory 30G --genome_guided_max_intron 10000 --CPU 4``` along with the ```--genome_guided_bam``` option so that the reads are assembled against our genome assembly, as a reference genome. The parameter values for ```max_memory``` and ```genome_guided_max_intron``` may come to change. 

Trinity was run on 4 cores, however, it was not able to run. Therefore, for now, this part of the project is put on hold and the Annotation will be started. Since the annotation does not require a assembled transcriptome (only the RNA illumina reads), this process can be scipped for now.
 

