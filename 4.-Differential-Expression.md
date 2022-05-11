# Count features - HTSeq
Now that we have generated our annotation, it is time to count the number of genes mapped against the annotated genes. To run HTSeq, two types of input files are needed. The first one is the .gff file outputed from BRAKER, and the second is sorted alignment files in either .bam or .sam format. Becuase my output from STAR was in .bam format, I will indicate that the input files are in that format. But before running the script, the .bam alignment files must be sorted using ```SAMtools```. 

There are a number of different paramters and flags available when running HTSeq. The ones I found necessary to use where these ```-f bam -t CDS -r pos -i ID```. This indicates that the input files are in .bam format, that the features I am interested in are coding sequences, the attribute I am looking for, and lastly that the sorted reads are sorted by position. It turned out that I also had to index the sorted .bam files before running HTSeq. Indexing was done with ```SAMtools``` using the same syntax as before ```samtools index sorted_file.bam```. I ran HTseq-count with the indexed .bam files and the .gff3 file from BRAKER. 
I ran HTseq-count on 4 cores and it took 51 min and 26 sec. I had to re-run HTseq-count a couple of times due to an error of the annotation file. This was due to HTseq-count not being able to read the first row of my previous .gtf and .gff files used as input. This error was solved by rerunning BRAKER with the -gff3 flag. 

# Comparison - Deseq2
The last step for the expression analysis is the actual analysis. For this I am using Deseq2, which is a package available in R. I have chosen to do two different expression analyses. One where I compare the gene expression of different plant organs within the same cultivate (Musang King), and one where the same plant organ (Aril) is compared between two cultivates (Musang King & Monthong). For both analyses, I will do a principal component analysis (PCA) and a heatmap (both according to the instructions available in the Deseq2 manual). The PCA will show me if/how expression differentiates between the groups (plant organs / cultivate). The heatmap will show me if/how the expression level of genes (up/down-regulated) between the groups. 
All the code written will be written in R, following [Deseq2 manual instructions](https://bioc.ism.ac.jp/packages/2.14/bioc/vignettes/DESeq2/inst/doc/beginner.pdf).

## Plant organs
I will start by comparing the different plant organs (aril, stem, root & aril) within the same cultivate (Musang King).

### PCA - Principal Component Analysis
![PCA_plant_organs](https://user-images.githubusercontent.com/98014460/167655980-aa47d9a8-09a9-4f7a-8d49-b16af9b7c803.png)

### HeatMap
![HM_plant_organs](https://user-images.githubusercontent.com/98014460/167656062-826d6986-da9d-44ee-921d-1b3446634573.png)

## Cultivars
Now I will compare the same plant organ (aril) between two cultivates (Musang King & Monthong)

### PCA - Principal Component Analysis
![PCA_cultivars](https://user-images.githubusercontent.com/98014460/167658663-4e0b84d3-9b41-48e0-9a6b-7774aed8a30b.png)

### Heatmap
![HM_cultivars](https://user-images.githubusercontent.com/98014460/167658724-c5fb0a5b-30fa-437b-bddb-1a503abf1ecb.png)
