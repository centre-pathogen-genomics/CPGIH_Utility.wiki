The `ont_qcemu.sh` script will take demultiplexed FASTQ reads and perform length filtering and [taxonomic profiling](https://github.com/treangenlab/emu).  

Three positional arguments are required:
1. A file listing the basenames you want to include (the name of the file before `.fastq.gz`), one per line
2. The directory where those FASTQ files are stored
3. The output directory you want to create  

If you want to change the length filtering cutoffs you can open the script in your text editor of choice and modify the `MINLEN` and `MAXLEN` variables at the top of the script. The defaults of these are 1400 and 1700 respectively.  

Example:
```bash
sh ~/Tools/CPGIH_Utility/Scripts/ont_qcemu.sh names inputdirectory outputdirectory
```

The `barplots.R` script will make stacked barplots showing the 25 most abundant species identfied in the `ONT 16S DATA PROCESSING` section above.  

Three positional arguments are required:
1. A file listing the basenames you want to include (the name of the file before `.fastq.gz`), one per line
2. The path to the Emu output generated in the previous step is stored (will likely be in `outputdirectory/EmuResults/`)
3. The output PDF you want to create  

Examples:
```bash
Rscript ~/Tools/CPGIH_Utility/Scripts/barplots.R names emu-combined-abundance-species.tsv barplot.pdf

Rscript ~/Tools/CPGIH_Utility/Scripts/barplots.R names emu-combined-abundance-species.tsv barplot.pdf 24 8
```

The first option will run the script as default, the second option will modify the width and height (in inches) of the output PDF (the defaults are 12 and 8 respecively so this will double the width, useful if you have a lot of samples). If you want to modify the height or width, you will need to specify both - even if the other is the same as a default value.  
