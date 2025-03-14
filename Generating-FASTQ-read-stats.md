For quality control purposes is it often useful to look at the summary statistics for samples on a sequencing run. A great method for this is using the `seqkit stats` function that is included in the `cpgih_utility` conda environment.  
It will generate a table describing every FASTQ file specified - for a full description of the output you can check the documentation [here](https://bioinf.shenwei.me/seqkit/usage/#stats).  

### Illumina data 
I tend to only look at the forward reads for paired-end Illumina data. The number of reads will be the same in the reverse reads so I just use the `num_seqs` column to represent the "number of read pairs".  the length statistics aren't as importnt here as they are for ONT data but we will generate them anyway.  

