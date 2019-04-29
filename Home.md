Welcome to the ATACseq Campeau Pipelines wiki!
This pipeline is used to generate ATACseq peak files and associated BAM files for paired-end FASTQ files. 

### I. Usage
This pipeline is used for human samples, but the alignment index can be changed, look-up your genome of interest at the [bowtie indexes](ftp://ftp.ccb.jhu.edu/pub/data/bowtie_indexes/) repository and change it in the .sh file. 

In order to use this pipeline, you need 
1. The address of the directory in which you want to work.
2. FASTQs named <sample_name>_R[0-9].fastq.gz, usually R1 and R2 for forward and reverse, but can be more files.
3. A .txt file with the adapters used in the sequencing.

### II. Workflow
First, upload the FASTQ files into a directory on your scratch space (i.e. ~/scratch/fastqs), and the .txt file containing the adapter sequences. The sequences can be obtained online from the name of the adapters and the name of the library preparation kit.
Then, create your working directory (the one into which the pipeline will output, e.g. ~/scratch/pipeline). 
Finally launch the pipeline:
```
bash atacseq.sh ~/scratch/pipeline ~scratch/fastqs ~/scratch/adapters.txt
```

### III. Output
1. Look at the stats for the alignment in the final_stats directory. Things you need to look for: mitochondrial reads should not be higher than ~50% of total reads. Mapping rate should be >50%. If lower, there might be contamination. 
2. Look at the number of peaks in your output peak files. A good ATACseq experiment should have at least 10 million mapped fragments (so 2 reads, forward/reverse) with at least 100,000 peaks.
