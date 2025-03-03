The `illumina_genomesqc.sh` script is used to perform some light quality control sample whole genome sequencing of bacterial isolates.  

It accepts input FASTQ reads, assigns taxonomy to the reads using [Kraken2](https://github.com/DerrickWood/kraken2) and generates a draft assembly with [SPAdes](https://github.com/ablab/spades).  

It outputs a directory containing subdirectories for outputs from Kraken2 (taxonomic profiles) and Spades (assembled genomes).  

It will also contain a single `summary.tsv` file which describes, for each sample: 
- the number of input FASTQ read pairs
- the distribution of input FASTQ read lengths (min, average, max, N50) 
- the number of [contigs](https://en.wikipedia.org/wiki/Contig) in the final assembly
- total assembly length
- assembly [N50](https://en.wikipedia.org/wiki/N50,_L50,_and_related_statistics#N50)
- top 3 most abundant species as detected by Kraken2 

When running the script, three positional arguments are required:
1. A file listing the basenames you want to include (the name of the sample), one per line
2. The path to the directory containing the `fastq.gz` reads
3. The output directory you want to create 

Example:

We performed Illumina sequencing on 10 bacterial isolates and the data is stored in a directory called `seq_illumina_001`.  
We want to run the `illumina_genomesqc` script on three of these samples for quality control.  

The input directory will look like this: 
```bash
ls seq_illumina_001/
sample01_S1_R1_001.fastq.gz  sample03_S3_R1_001.fastq.gz  sample05_S4_R1_001.fastq.gz  sample07_S7_R1_001.fastq.gz  sample09_S9_R1_001.fastq.gz
sample01_S1_R2_001.fastq.gz  sample03_S3_R2_001.fastq.gz  sample05_S5_R2_001.fastq.gz  sample07_S7_R2_001.fastq.gz  sample09_S9_R2_001.fastq.gz
sample02_S2_R1_001.fastq.gz  sample04_S4_R1_001.fastq.gz  sample06_S6_R1_001.fastq.gz  sample08_S8_R1_001.fastq.gz  sample10_S10_R1_001.fastq.gz
sample02_S2_R2_001.fastq.gz  sample04_S4_R2_001.fastq.gz  sample06_S6_R2_001.fastq.gz  sample08_S8_R2_001.fastq.gz  sample10_S10_R2_001.fastq.gz
```

We need to create a `names` file that looks like this:
```
sample01
sample02
sample03
```
One sample per line.

We then call the quality control script, providing the `names` file, the path to the input directory, and the name of (and, optionally, path to) the output directory we want to create.  

```bash
~/Tools/CPGIH_Utility/Scripts/illumina_genomesqc.sh names /home/cpgih/seq_illumina_001/ seq_illumina_001_qc/
```

A lot of information will be printed to the screen while this runs, but we should be left with an output directory called `seq_illumina_001_qc/` can we can inspect with the `tree` command  

```
tree seq_illumina_001_qc/

seq_illumina_001_qc/
├── assembly_stats.tsv
├── KRAKEN
│   ├── sample01_report_species.tsv
│   ├── sample01_report_top10species.tsv
│   ├── sample01_report.tsv
│   ├── sample02_report_species.tsv
│   ├── sample02_report_top10species.tsv
│   ├── sample02_report.tsv
│   ├── sample03_report_species.tsv
│   ├── sample03_report_top10species.tsv
│   ├── sample03_report.tsv
│   └── top3species.tsv
├── read_stats.tsv
├── SPADES
│   ├── sample01_assembly_graph_with_scaffolds.gfa
│   ├── sample01_contigs.fa
│   ├── sample01_spades.log
│   ├── sample02_assembly_graph_with_scaffolds.gfa
│   ├── sample02_contigs.fa
│   ├── sample02_spades.log
│   ├── sample03_assembly_graph_with_scaffolds.gfa
│   ├── sample03_contigs.fa
│   └── sample03_spades.log
└── summary.tsv

2 directories, 22 files
```

And you can look at the `summary.tsv` output using `csvtk pretty`.  
Note: the summary below is just an example I put together using the same input FASTQ files three times with different names, all the summary statistics will not be identical in real data.

```bash
csvtk pretty -t seq_illumina_001_qc/summary.tsv 

file       readpairs   min_len   avg_len   max_len   N50   contigs   assembly_length   assembly_N50   species1                             species2                               species3                        
--------   ---------   -------   -------   -------   ---   -------   ---------------   ------------   ----------------------------------   ------------------------------------   --------------------------------
sample01   1470217     35        126.2     151       150   115       4703057           286514         Enterobacter hormaechei_A (98.68%)   Enterobacter quasihormaechei (0.17%)   Enterobacter bugandensis (0.15%)
sample02   1470217     35        126.2     151       150   115       4703057           286514         Enterobacter hormaechei_A (98.68%)   Enterobacter quasihormaechei (0.17%)   Enterobacter bugandensis (0.15%)
sample03   1470217     35        126.2     151       150   115       4703057           286514         Enterobacter hormaechei_A (98.68%)   Enterobacter quasihormaechei (0.17%)   Enterobacter bugandensis (0.15%)
```

Notes:  
* Samples with empty FASTQ read files will be removed from the analysis
* The script will return and error and quit if any of these conditions are met:
    * names file does not exist
    * input directory does not exist
    * output directory already exists
    * any input FASTQ files do not exist
