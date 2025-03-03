The `illumina_genomesqc.sh` script will take the input FASTQ reads, assign taxonomy to the reads using [Kraken2](https://github.com/DerrickWood/kraken2) and generate a draft assembly with [SPAdes](https://github.com/ablab/spades).  
Expected output is a directory with subdirectories for Kraken2 and Spades outputs - taxonomic profiles and assembled genomes respectively.  The user will likely be interested in the file `summary.tsv` which describes, for each sample: 
- the number of input FASTQ read pairs
- the distribution of the read lengths (min, average, max, N50) 
- the number of contigs in the final assembly
- total assembly length
- assembly N50
- top 3 most abundant species as detected by Kraken2 

When running the script, three positional arguments are required:
1. A file listing the basenames you want to include (the name of the sample), one per line
2. The path to the directory containing the `fastq.gz` reads
3. The output directory you want to create 

Example:
```bash
bash ~/Tools/CPGIH_Utility/Scripts/illumina_genomesqc.sh names inputdirectory outputdirectory
```