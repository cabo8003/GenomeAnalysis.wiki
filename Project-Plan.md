# Project Plan Paper 4 - [The draft genome of tropical fruit durian (Durio zibethinus)](https://www.nature.com/articles/ng.3972) Teh *et al.* (2017)

## Aim of the project & Questions to answer 
My aim with the project is to get proficient with handling, in our case large, biological data and get familiar with some common analyzes and when to use them. My aims regarding the outcome of this project is to generate a draft genome assembly of the durian fruit and to examine differentially expressed genes of the durian fruit, related to some of its characteristic. 

## Analyses to perform
These are the main analyses I will perform, as for now, during this project. Information about analysis, type and software is based on *Appendix 1: software list*, from the student manual. Input and output formats is information gathered from the different softwares help pages and manuals. Running time and number of cores is based on *Appendix II: Estimated running time for analyses*. These times are estimates and should therefore be taken with a grain of salt. Some analyses, e.g. *BRAKER*, is missing this information, and is therefore marked as missing in the table. 

### Genome Assembly
|Analysis|Type|Software|Input format|Output format|Running time *(hr:min:sec)*|Cores|
|---|---|---|---|---|---|---|
|DNA assembly|PacBio|Canu|Fasta & FastQ|Fasta & FastQ|17:00:00|4|
|Alignment/Mapping|DNA|BWA|Fasta or FastQ|SAM|01:00:00|2|
|DNA assembly|Assembly improvement|Pilon|Fasta & BAM|Fasta|00:30:00|2|
|Assembly evaluation|Fasta sequences|Quast|Fasta|txt|00:15:00|1|

###  Transcriptome Assembly
|Analysis|Type|Software|Input format|Output format|Running time *(hr:min:sec)*|Cores|
|---|---|---|---|---|---|---|
|Reads Quality Control|Illumina|FastQC|BAM, SAM or FastQ|HTML|00:15:00|-|
|Reads preprocessing|Illumina|Trimmomatic|FastQ|FastQ|00:15:00|2|
|Alignment/Mapping|Eukaryotic RNA|STAR|Fasta or FastQ|SAM|00:15:00|8|
|RNA assembly|Illumina RNA|Trinity|Fasta or FastQ|FastQ|5:30:00|4|

###  Annotation
|Analysis|Type|Software|Input format|Output format|Running time *(hr:min:sec)*|Cores|
|---|---|---|---|---|---|---|
|Annotation|Eukaryotes|BRAKER|Fasta|GTF, GFF3 & Fasta|-|-|

### Differential Expression
|Analysis|Type|Software|Input format|Output format|Running time *(hr:min:sec)*|Cores|
|---|---|---|---|---|---|---|
|Differential Expression|Count features|HTseq|SAM|Table|00:00:05|1|
|Differential Expression|Comparison|Deseq2|Matrix of integer values|Count table|-|-|

## Workflow
My workflow will follow the pipeline presented below


![image](https://user-images.githubusercontent.com/98014460/160622515-6e2134d4-88e3-4105-aa7c-3e79da7b6d62.png)

## Time frame 
I will be following the deadlines available in our student manual.

I will be starting with the genome assembly as it has the longest estimated time. After I have evaluated the assembly, I will start with the transcriptome assembly. When both assemblies are controlled/evaluated, I will start with the annotation. Since the student manual is missing an estimated time for running BRAKER, I will guess that it will take around 1 hour to complete (based on the estimated time for the other annotation softwares). Then I will move on to the differential expression analyses (HTseq and Deseq2). 

I will plan so that longer analyses (e.g. the first genome assembly) will take place during the weekend and/or during nights, so that "dead" time is reduced. If that is not possible, I will work on the project in other forms, such as preparing for the next job I will send/analyses I will perform or writing and editing the wiki-pages. 

## Samples
### Genome Assembly
The samples used for the genomic analysis are DNA sequences from the fruit stalk of the Musang King cultivar of *D.zibethinus*. 
### Transcriptome Assembly
The samples used for the transcriptome analysis are RNA sequences from the stem, root and leaf of the Monthong and Puang Manee cultivar of *D.zibethinus*.
## Data
The data is stored and available to us in a project folder in Uppmax. Soft links will be created the raw data and stored in my own personal folder "raw_data". This folder is divided into three folders; pacbio_dna, transcriptome_rna and illumina_dna. Trimmed and untrimmed illumina reads are stored seperately in the transcriptome_rna folder. 
### Genomic Data
DNA-seq - Illumina reads
DNA-seq - PacBio reads
### Transcriptomic Data
RNA-seq - Illumina reads (untrimmed)
RNA-seq - Illumina reads (trimmed)



