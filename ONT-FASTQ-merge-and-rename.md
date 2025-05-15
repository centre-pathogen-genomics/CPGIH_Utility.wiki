🚧 add example of renaming.tsv file and input directory structure.

This page outlines how to use a script (`ont_combine_fastq.sh`) to concatenate (combine) your FASTQ files, and rename them based on information you input.

The default data structure for FASTQ files outputted by ONT machines is a run directory (eg. `seq_ont_001/`) containing a subdirectory for the FASTQ files (eg. `seq_ont_001/fastq_pass/`) which then contains a subdirectory for each sample named by the barcode detected (eg. `seq_ont_001/fastq_pass/barcode01/`). For this code, we are assuming that your data is in the default data structure output by ONT machines.   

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



### Running the script:

First, you must make a 'renaming file', which the code will use to match the barcode to the sample name. To do this, I made a folder on my desktop called 'share_file_templates', in which I put my renaming file, 'renaming.tsv'.

The format for the 'renaming.tsv' file is 'barcode##	samplename' with the gap in between the two arguments being a TAB
Example:
```
barcode01	sample1_time1
barcode02	sample1_time2
barcode03	sample2_time1
barcode04	sample2_time2
barcode05	sample3_time1
barcode06	sample2_time2
```
This will combine any and all FASTQ files tagged as barcode01, and then rename that single file 'sample1_time1'.

Again, make sure that the gap in between the barcode and the file name is a TAB not a space - using excel to copy and paste in your data can result in strange formatting. I copy and paste my information from Slack to remove that formatting, however you can also use some code to make sure that there is no extra formatting

```
# change the format of the names file to be accepted by the code
dos2unix /Users/YOURNAME/Desktop/share_file_templates/renaming.tsv
```

Next, you want to find the location of your fastq_pass folder. Open the folder in your finder window, the standard location should be something like /Users/YOURNAME/data/RUN_NAME/no_sample_id/20250516_1444_MN(...)/fastq_pass

Right click on the fastq_pass folder in the finder window and select 'New Terminal at Folder' (Mac)/'Open in Terminal (Windows)
You can now output the exact location of that folder by using the following code
```
pwd
```
Copy that output as that will be the second argument of the code. You can also use this to find the absolute location of your renaming.tsv file if you are unsure.

Now, we put all of this together into the four arguments mentioned at the top of this article
First, we specify the location of the code you are running, default: ~/Tools/CPGIH_Utility/Scripts/ont_combine_fastq.sh
Then the arguments:
1. the location of your fastq_pass folder (copied from above) - Example: /Users/YOURNAME/data/RUN_NAME/no_sample_id/20250516_1444_MN34964_FAY25331_593d7f3f/fastq_pass
2. The desired output location - Example: /Users/YOURNAME/data/RUN_NAME/fastq_pass_merged/
3. The location of your completed renaming.tsv file - /Users/YOURNAME/Desktop/share_file_templates/renaming.tsv
4. The output format -  I use 'file'
 

Example:
```bash
~/Tools/CPGIH_Utility/Scripts/ont_combine_fastq.sh /Users/YOURNAME/data/RUN_NAME/no_sample_id/20250516_1444_MN34964_FAY25331_593d7f3f/fastq_pass /Users/YOURNAME/data/RUN_NAME/fastq_pass_merged/ /Users/YOURNAME/Desktop/share_file_templates/renaming.tsv file
```
