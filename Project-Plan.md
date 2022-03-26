# Project Plan Paper 4 - The draft genome of tropical fruit durian (Durio zibethinus) 

## Aim of the project & Questions to answer 
My aim with the project is to get proficient with handling, in our case large, biological data and get familiar with some common analyzes and when to use them. My aims regarding the outcome of this project is to generate a draft genome assembly of the durian fruit and to examine differentially expressed genes of the durian fruit, related to some of its characteristic. 

## Analyses to perform

###  DNA-seq data
|Analysis|Type|Software|Input format|Output format|Running time *(hr:min:sec)*|Cores|
|---|---|---|---|---|---|---|
|DNA assembly|PacBio|Canu|Fasta & FastQ|Fasta & FastQ|17:00:00|4|
|Alignment/Mapping|DNA|BWA|Fasta or FastQ|SAM|01:00:00|2|
|DNA assembly|Assembly improvement|Pilon|Fasta & BAM|Fasta|00:30:00|2|
|Assembly evaluation|Fasta sequences|Quast|Fasta|txt|00:15:00|1|

###  RNA-seq data
|Analysis|Type|Software|Input format|Output format|Running time *(hr:min:sec)*|Cores|
|---|---|---|---|---|---|---|
|Reads Quality Control|Illumina|FastQC|BAM, SAM or FastQ|HTML|00:15:00|?|
|Reads preprocessing|Illumina|Trimmomatic|FastQ|FastQ|00:15:00|2|
|Alignment/Mapping|Eukaryotic RNA|STAR|Fasta or FastQ|SAM|00:15:00|8|
|RNA assembly|Illumina RNA|Trinity|Fasta or FastQ|FastQ|5:30:00|4|

###  RNA/DNA-seq
|Analysis|Type|Software|Input format|Output format|Running time *(hr:min:sec)*|Cores|
|---|---|---|---|---|---|---|
|Reads Quality Control|Illumina|FastQC|BAM, SAM or FastQ|HTML|00:15:00|?|


## Time frame 

## Data




