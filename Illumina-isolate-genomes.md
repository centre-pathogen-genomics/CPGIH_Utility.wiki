### Introduction

The `illumina_genomesqc.sh` script is designed to perform quality control on whole genome sequencing data of bacterial isolates.  

It processes input FASTQ reads, assigns taxonomy using [Kraken2](https://github.com/DerrickWood/kraken2) and generates a draft assembly with [SPAdes](https://github.com/ablab/spades). 

It outputs a directory with sub-directories containing outputs from Kraken2 (taxonomic profiles) and Spades (assembled genomes).  

It will also generate a single `summary.tsv` file which describes, for each sample: 
- the number of input FASTQ read pairs
- the sum of their lengths
- the distribution of input FASTQ read lengths (min, average, max, N50) 
- the number of [contigs](https://en.wikipedia.org/wiki/Contig) in the final assembly
- total assembly length
- assembly [N50](https://en.wikipedia.org/wiki/N50,_L50,_and_related_statistics#N50)
- top 3 most abundant species as detected by Kraken2  
- the mean genome coverage calculated as (sum of read lengths / assembled genome length)

***

### Instructions
#### Step 1: Ensure you have the a Kraken2 database downloaded and the conda environment knows where to find it.  
If needed, you can follow the instructions [here](https://github.com/centre-pathogen-genomics/CPGIH_Utility/wiki/Downloading-and-installing-databases#kraken2).  

#### Step 2: Prepare input files
Ensure you have input FASTQ files in a single directory 

#### Step 3: Create a names file
This is a file containing a list of sample names you want to process, one per line
```
sample01
sample02
sample03
```

#### Step 4: Run the script
Execute the script with the following command
```bash
~/Tools/CPGIH_Utility/Scripts/illumina_genomesqc.sh names /path/to/input_directory/ /path/to/output_directory/
```

***

### Example:

You have performed Illumina whole genome sequencing on 10 bacterial isolates and the data is stored in a directory called `seq_illumina_001`.  

You want to run the script on three of these samples for quality control.  

#### Input directory structure
```bash
ls seq_illumina_001/
sample01_S1_R1_001.fastq.gz  sample03_S3_R1_001.fastq.gz  sample05_S4_R1_001.fastq.gz  sample07_S7_R1_001.fastq.gz  sample09_S9_R1_001.fastq.gz
sample01_S1_R2_001.fastq.gz  sample03_S3_R2_001.fastq.gz  sample05_S5_R2_001.fastq.gz  sample07_S7_R2_001.fastq.gz  sample09_S9_R2_001.fastq.gz
sample02_S2_R1_001.fastq.gz  sample04_S4_R1_001.fastq.gz  sample06_S6_R1_001.fastq.gz  sample08_S8_R1_001.fastq.gz  sample10_S10_R1_001.fastq.gz
sample02_S2_R2_001.fastq.gz  sample04_S4_R2_001.fastq.gz  sample06_S6_R2_001.fastq.gz  sample08_S8_R2_001.fastq.gz  sample10_S10_R2_001.fastq.gz
```

#### Create names file
```bash
echo -e "sample01\nsample02\nsample03" > names
```

This can also be done on the command line using a text editor like [emacs](https://www.gnu.org/software/emacs/tour/) or [vim](https://www.linuxfoundation.org/blog/blog/classic-sysadmin-vim-101-a-beginners-guide-to-vim), or uploaded from a notepad document.  
Be careful when uploading files from programs like Word or Excel as they can have additional hidden formatting.  
This additional formatting can usually be stripped like so:
```bash
dos2unix names # if you are using a Windows PC
mac2unix names # if you are using a Mac
```

#### Run the script
```bash
~/Tools/CPGIH_Utility/Scripts/illumina_genomesqc.sh names seq_illumina_001/ seq_illumina_001_qc/
```

#### Output directory structure
A lot of information will be printed to the screen while this runs, but we should be left with an output directory called `seq_illumina_001_qc/`.  
We can inspect this with the `tree` command  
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

Use `csvtk pretty` to view the `summary.tsv` output.  
```bash
csvtk pretty -t seq_illumina_001_qc/summary.tsv 

file       readpairs   min_len   avg_len   max_len   N50   contigs   assembly_length   assembly_N50   species1                             species2                               species3                        
--------   ---------   -------   -------   -------   ---   -------   ---------------   ------------   ----------------------------------   ------------------------------------   --------------------------------
sample01   1470217     35        126.2     151       150   115       4703057           286514         Enterobacter hormaechei_A (98.68%)   Enterobacter quasihormaechei (0.17%)   Enterobacter bugandensis (0.15%)
sample02   1470217     35        126.2     151       150   115       4703057           286514         Enterobacter hormaechei_A (98.68%)   Enterobacter quasihormaechei (0.17%)   Enterobacter bugandensis (0.15%)
sample03   1470217     35        126.2     151       150   115       4703057           286514         Enterobacter hormaechei_A (98.68%)   Enterobacter quasihormaechei (0.17%)   Enterobacter bugandensis (0.15%)
```
Note: this is just an example I put together using the same input FASTQ files three times with different names, all the summary statistics will not be identical in real data.

***

Notes:  
* Samples with empty FASTQ read files will be removed from the analysis
* The script will return and error and quit if any of these conditions are met:
    * names file does not exist
    * input directory does not exist
    * output directory already exists
    * any input FASTQ files do not exist
