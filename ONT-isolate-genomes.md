The `ont_genomesqc.sh` script is designed to perform quality control on whole genome sequencing data of bacterial isolates.  

It processes input FASTQ reads, assigns taxonomy using [Kraken2](https://github.com/DerrickWood/kraken2) and generates a draft assembly with [flye](https://github.com/mikolmogorov/Flye).  

It will also generate a single `summary.tsv` file which describes, for each sample: 
- the number of input FASTQ read pairs
- the sum of their lengths
- the distribution of input FASTQ read lengths (min, average, max, N50) 
- the number of [contigs](https://en.wikipedia.org/wiki/Contig) in the final assembly
- total assembly length
- assembly [N50](https://en.wikipedia.org/wiki/N50,_L50,_and_related_statistics#N50)
- top 3 most abundant species as detected by Kraken2  
- the mean genome coverage calculated as (sum of read lengths / assembled genome length)

:construction:Simple Instructions for non-bioinformaticians:construction:

### Instructions
#### Step 1: Ensure you have the a Kraken2 database downloaded and the conda environment knows where to find it.  
If needed, you can follow the instructions [here](https://github.com/centre-pathogen-genomics/CPGIH_Utility/wiki/Downloading-and-installing-databases#kraken2).  

#### Step 2: Prepare input files
Ensure you have input FASTQ files in a single directory, concatenated (if needed), and named appropriately.
If needed, you can use a script to concatenate and rename your output fastq file, by following the instructions [here](https://github.com/centre-pathogen-genomics/CPGIH_Utility/wiki/ONT-FASTQ-merge-and-rename).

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
~/Tools/CPGIH_Utility/Scripts/ont_genomesqc.sh names /path/to/input_directory/ /path/to/output_directory/
```

### Example:

You have performed ONT whole genome sequencing on 5 bacterial isolates, you have [merged and renamed the FASTQ files](https://github.com/centre-pathogen-genomics/CPGIH_Utility/wiki/ONT-FASTQ-merge-and-rename) and they are stored in a run directory called `seq_ont_001`.  
Note: Unless you have moved them, ONT reads will normally be in a subdirectory called `fastq_pass_merged` within the run directory. 

You want to run the script on three of these samples for quality control.  

#### Input directory structure
```bash
ls seq_ont_001/fastq_pass/
sample01.fastq.gz  sample02.fastq.gz  sample03.fastq.gz  sample04.fastq.gz  sample05.fastq.gz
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
~/Tools/CPGIH_Utility/Scripts/ont_genomesqc.sh names seq_ont_001/fastq_pass/ seq_ont_001_qc
```

#### Output directory structure
A lot of information will be printed to the screen while this runs, but we should be left with an output directory called `seq_ont_001_qc/`.  
We can inspect this with the `tree` command  
```
tree /home/cwwalsh/seq_ont_001_qc/
/home/cwwalsh/seq_ont_001_qc/
├── assembly_stats.tsv
├── FLYE
│   ├── sample01
│   │   ├── 00-assembly
│   │   │   ├── draft_assembly.fasta
│   │   │   └── draft_assembly.fasta.fai
│   │   ├── 10-consensus
│   │   │   ├── consensus.fasta
│   │   │   ├── minimap.bam.bai
│   │   │   └── minimap.stderr
│   │   ├── 20-repeat
│   │   │   ├── graph_after_rr.gv
│   │   │   ├── graph_before_rr.fasta
│   │   │   ├── graph_before_rr.gfa
│   │   │   ├── graph_before_rr.gv
│   │   │   ├── read_alignment_dump
│   │   │   ├── repeat_graph_dump
│   │   │   └── repeat_graph_edges.fasta
│   │   ├── 30-contigger
│   │   │   ├── contigs.fasta
│   │   │   ├── contigs.fasta.fai
│   │   │   ├── contigs_stats.txt
│   │   │   ├── graph_final.fasta
│   │   │   ├── graph_final.gfa
│   │   │   ├── graph_final.gv
│   │   │   └── scaffolds_links.txt
│   │   ├── 40-polishing
│   │   │   ├── base_coverage.bed.gz
│   │   │   ├── contigs_stats.txt
│   │   │   ├── edges_aln.bam.bai
│   │   │   ├── filtered_contigs.fasta
│   │   │   ├── filtered_contigs.fasta.fai
│   │   │   ├── filtered_stats.txt
│   │   │   ├── minimap_1.bam.bai
│   │   │   ├── minimap.stderr
│   │   │   └── polished_edges.gfa
│   │   ├── assembly_graph.gfa
│   │   ├── assembly_graph.gv
│   │   ├── assembly_info.txt
│   │   ├── flye.log
│   │   └── params.json
│   ├── sample01_assembly.fasta
│   ├── sample02
│   │   ├── 00-assembly
│   │   │   ├── draft_assembly.fasta
│   │   │   └── draft_assembly.fasta.fai
│   │   ├── 10-consensus
│   │   │   ├── consensus.fasta
│   │   │   ├── minimap.bam.bai
│   │   │   └── minimap.stderr
│   │   ├── 20-repeat
│   │   │   ├── graph_after_rr.gv
│   │   │   ├── graph_before_rr.fasta
│   │   │   ├── graph_before_rr.gfa
│   │   │   ├── graph_before_rr.gv
│   │   │   ├── read_alignment_dump
│   │   │   ├── repeat_graph_dump
│   │   │   └── repeat_graph_edges.fasta
│   │   ├── 30-contigger
│   │   │   ├── contigs.fasta
│   │   │   ├── contigs.fasta.fai
│   │   │   ├── contigs_stats.txt
│   │   │   ├── graph_final.fasta
│   │   │   ├── graph_final.gfa
│   │   │   ├── graph_final.gv
│   │   │   └── scaffolds_links.txt
│   │   ├── 40-polishing
│   │   │   ├── base_coverage.bed.gz
│   │   │   ├── contigs_stats.txt
│   │   │   ├── edges_aln.bam.bai
│   │   │   ├── filtered_contigs.fasta
│   │   │   ├── filtered_contigs.fasta.fai
│   │   │   ├── filtered_stats.txt
│   │   │   ├── minimap_1.bam.bai
│   │   │   ├── minimap.stderr
│   │   │   └── polished_edges.gfa
│   │   ├── assembly_graph.gfa
│   │   ├── assembly_graph.gv
│   │   ├── assembly_info.txt
│   │   ├── flye.log
│   │   └── params.json
│   ├── sample02_assembly.fasta
│   ├── sample03
│   │   ├── 00-assembly
│   │   │   ├── draft_assembly.fasta
│   │   │   └── draft_assembly.fasta.fai
│   │   ├── 10-consensus
│   │   │   ├── consensus.fasta
│   │   │   ├── minimap.bam.bai
│   │   │   └── minimap.stderr
│   │   ├── 20-repeat
│   │   │   ├── graph_after_rr.gv
│   │   │   ├── graph_before_rr.fasta
│   │   │   ├── graph_before_rr.gfa
│   │   │   ├── graph_before_rr.gv
│   │   │   ├── read_alignment_dump
│   │   │   ├── repeat_graph_dump
│   │   │   └── repeat_graph_edges.fasta
│   │   ├── 30-contigger
│   │   │   ├── contigs.fasta
│   │   │   ├── contigs.fasta.fai
│   │   │   ├── contigs_stats.txt
│   │   │   ├── graph_final.fasta
│   │   │   ├── graph_final.gfa
│   │   │   ├── graph_final.gv
│   │   │   └── scaffolds_links.txt
│   │   ├── 40-polishing
│   │   │   ├── base_coverage.bed.gz
│   │   │   ├── contigs_stats.txt
│   │   │   ├── edges_aln.bam.bai
│   │   │   ├── filtered_contigs.fasta
│   │   │   ├── filtered_contigs.fasta.fai
│   │   │   ├── filtered_stats.txt
│   │   │   ├── minimap_1.bam.bai
│   │   │   ├── minimap.stderr
│   │   │   └── polished_edges.gfa
│   │   ├── assembly_graph.gfa
│   │   ├── assembly_graph.gv
│   │   ├── assembly_info.txt
│   │   ├── flye.log
│   │   └── params.json
│   └── sample03_assembly.fasta
├── KRAKEN
│   ├── sample01_report_species.tsv
│   ├── sample01_report_top10species.tsv
│   ├── sample01_report.tsv
│   ├── sample02_report_species.tsv
│   ├── sample02_report_top10species.tsv
│   ├── sample02_report.tsv
│   ├── sample03_report_species.tsv
│   ├── sample03_report_top10species.tsv
│   ├── sample03_report.tsv
│   └── top3species.tsv
├── read_stats.tsv
└── summary.tsv

20 directories, 115 files
```

Use `csvtk pretty` to view the `summary.tsv` output.  

***

Notes:  
* Samples with empty FASTQ read files will be removed from the analysis and reported in the emptysamples.info file
* The script will return and error and quit if any of these conditions are met:
    * names file does not exist
    * input directory does not exist
    * output directory already exists
    * any input FASTQ files do not exist
