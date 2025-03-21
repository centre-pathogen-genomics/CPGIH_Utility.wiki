🚧 add example of renaming.tsv file and input directory structure.

The `ont_combine_fastq.sh` script will run some processing steps on the FASTQ files outputted by an ONT sequencer.  

The default data structure for FASTQ files outputted by ONT machines is a run directory (eg. `seq_ont_001/`) containing a subdirectory for the FASTQ files (eg. `seq_ont_001/fastq_pass/`) which then contains a subdirectory for each sample named by the barcode detected (eg. `seq_ont_001/fastq_pass/barcode01/`).   

These subdirectories can contain a single `fastq.gz` file or multiple files.  

This script will detect if there are multiple files per sample and combine them to a single file per sample, renaming that file based on information provided.  

Four positional arguments are required:
1. The input directory containing the sample subdirectories
2. The output directory you want to create 
3. A two column TSV file listing, for each sample, the barcode name (eg. `barcode01`) and the new sample name to use (eg. `sampleA`). One sample per line. 
4. The output format desired - this can take one of two values:  
    * `file` - the output directory will contain a single `fastq.gz` file for each sample
    * `subdir` - the output directory will contain a subdirectory for each sample, each containing a single `fastq.gz` file
    * if unspecified, or an invalid format is specified, it will default to `file`

Example:
```bash
~/Tools/CPGIH_Utility/Scripts/ont_combine_fastq.sh seq_ont_001/fastq_pass/ seq_ont_001/fastq_pass_merged/ renaming.tsv file
```
