The `ont_qcemu.sh` script will take demultiplexed FASTQ reads and perform length filtering and [taxonomic profiling](https://github.com/treangenlab/emu).  

Three positional arguments are required:
1. A file listing the basenames you want to include (the name of the file before `.fastq.gz`), one per line
2. The directory where those FASTQ files are stored
3. The output directory you want to create  

If you want to change the length filtering cutoffs you can open the script in your text editor of choice and modify the `MINLEN` and `MAXLEN` variables at the top of the script. The defaults of these are set to 1400 and 1700 respectively based on the expected elgnth distribution of the prokaryotic 16S gene.  

Example:
```bash
sh ~/Tools/CPGIH_Utility/Scripts/ont_qcemu.sh names inputdirectory outputdirectory
```


