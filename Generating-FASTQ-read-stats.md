For quality control purposes is it often useful to look at the summary statistics for samples on a sequencing run. A great method for this is using the `seqkit stats` function that is included in the `cpgih_utility` conda environment.  
It will generate a table describing every FASTQ file specified - for a full description of the output you can check the documentation [here](https://bioinf.shenwei.me/seqkit/usage/#stats).  

### Illumina data 
I tend to only look at the forward reads for paired-end Illumina data. The number of reads will be the same in the reverse reads so I just use the `num_seqs` column to represent the "number of read pairs".  
Read length statistics aren't as important here as they are for ONT data but we will generate them anyway.  

The general format of the command is:
```bash
seqkit stats -baT RUNDIRECTORY/*_R1_001.fastq.gz 
```

This will print the output to the screen, you can redirect this to a file using the `-o` flag.
```bash
seqkit stats -baT RUNDIRECTORY/*_R1_001.fastq.gz -o seqkit_stats.tab
```

Using the example from the [[Illumina isolate genomes]] page, we would do this
```bash
seqkit stats -baT seq_illumina_001/*_R1_001.fastq.gz
```
and our output would look like this:
```
file	format	type	num_seqs	sum_len	min_len	avg_len	max_len	Q1	Q2	Q3	sum_gap	N50	Q20(%)	Q30(%)
sample01_S1_R1_001.fastq.gz	FASTQ	DNA	1470217	185509205	35	126.2	151	104.0	150.0	151.0	0	150	94.24	88.00
sample02_S2_R1_001.fastq.gz	FASTQ	DNA	1470217	185509205	35	126.2	151	104.0	150.0	151.0	0	150	94.24	88.00
sample03_S3_R1_001.fastq.gz	FASTQ	DNA	1470217	185509205	35	126.2	151	104.0	150.0	151.0	0	150	94.24	88.00
sample04_S4_R1_001.fastq.gz	FASTQ	DNA	1470217	185509205	35	126.2	151	104.0	150.0	151.0	0	150	94.24	88.00
sample05_S4_R1_001.fastq.gz	FASTQ	DNA	1470217	185509205	35	126.2	151	104.0	150.0	151.0	0	150	94.24	88.00
sample06_S6_R1_001.fastq.gz	FASTQ	DNA	1470217	185509205	35	126.2	151	104.0	150.0	151.0	0	150	94.24	88.00
sample07_S7_R1_001.fastq.gz	FASTQ	DNA	1470217	185509205	35	126.2	151	104.0	150.0	151.0	0	150	94.24	88.00
sample08_S8_R1_001.fastq.gz	FASTQ	DNA	1470217	185509205	35	126.2	151	104.0	150.0	151.0	0	150	94.24	88.00
sample09_S9_R1_001.fastq.gz	FASTQ	DNA	1470217	185509205	35	126.2	151	104.0	150.0	151.0	0	150	94.24	88.00
sample10_S10_R1_001.fastq.gz	FASTQ	DNA	1470217	185509205	35	126.2	151	104.0	150.0	151.0	0	150	94.24	88.00
```
You can also pipe the output to another installed tool called `csvtk` to make the output look nicer on screen
```bash
seqkit stats -baT seq_illumina_001/*_R1_001.fastq.gz | csvtk pretty -t
```
which looks like this
```
file                           format   type   num_seqs   sum_len     min_len   avg_len   max_len   Q1      Q2      Q3      sum_gap   N50   Q20(%)   Q30(%)
----------------------------   ------   ----   --------   ---------   -------   -------   -------   -----   -----   -----   -------   ---   ------   ------
sample01_S1_R1_001.fastq.gz    FASTQ    DNA    1470217    185509205   35        126.2     151       104.0   150.0   151.0   0         150   94.24    88.00
sample02_S2_R1_001.fastq.gz    FASTQ    DNA    1470217    185509205   35        126.2     151       104.0   150.0   151.0   0         150   94.24    88.00
sample03_S3_R1_001.fastq.gz    FASTQ    DNA    1470217    185509205   35        126.2     151       104.0   150.0   151.0   0         150   94.24    88.00
sample04_S4_R1_001.fastq.gz    FASTQ    DNA    1470217    185509205   35        126.2     151       104.0   150.0   151.0   0         150   94.24    88.00
sample05_S4_R1_001.fastq.gz    FASTQ    DNA    1470217    185509205   35        126.2     151       104.0   150.0   151.0   0         150   94.24    88.00
sample06_S6_R1_001.fastq.gz    FASTQ    DNA    1470217    185509205   35        126.2     151       104.0   150.0   151.0   0         150   94.24    88.00
sample07_S7_R1_001.fastq.gz    FASTQ    DNA    1470217    185509205   35        126.2     151       104.0   150.0   151.0   0         150   94.24    88.00
sample08_S8_R1_001.fastq.gz    FASTQ    DNA    1470217    185509205   35        126.2     151       104.0   150.0   151.0   0         150   94.24    88.00
sample09_S9_R1_001.fastq.gz    FASTQ    DNA    1470217    185509205   35        126.2     151       104.0   150.0   151.0   0         150   94.24    88.00
sample10_S10_R1_001.fastq.gz   FASTQ    DNA    1470217    185509205   35        126.2     151       104.0   150.0   151.0   0         150   94.24    88.00
```
You can also use `cut` to only keep columns you are interested in.  
For example: you don't care about length or quality, just the number of reads, so you can keep only columns 1 and 4 like this:
```bash
seqkit stats -baT seq_illumina_001/*_R1_001.fastq.gz | cut -f 1,4 | csvtk pretty -t
```
to get this
```
file                           num_seqs
----------------------------   --------
sample01_S1_R1_001.fastq.gz    1470217
sample02_S2_R1_001.fastq.gz    1470217
sample03_S3_R1_001.fastq.gz    1470217
sample04_S4_R1_001.fastq.gz    1470217
sample05_S4_R1_001.fastq.gz    1470217
sample06_S6_R1_001.fastq.gz    1470217
sample07_S7_R1_001.fastq.gz    1470217
sample08_S8_R1_001.fastq.gz    1470217
sample09_S9_R1_001.fastq.gz    1470217
sample10_S10_R1_001.fastq.gz   1470217
```

***

### ONT data 
For ONT data we just direct it to all the FASTQ files since there is only one per sample ([assuming you have combined them](https://github.com/centre-pathogen-genomics/CPGIH_Utility/wiki/ONT-FASTQ-merge-and-rename)).  

Using the example from [[ONT isolate genomes]] we would do this:
```bash
seqkit stats -abT seq_ont_001/fastq_pass/*.fastq.gz
```
and output this:
```bash
file	format	type	num_seqs	sum_len	min_len	avg_len	max_len	Q1	Q2	Q3	sum_gap	N50	Q20(%)	Q30(%)
sample01.fastq.gz	FASTQ	DNA	29908	86434265	81	2890.0	37138	488.0	4700.0	4774.0	0	4771	79.38	65.41
sample02.fastq.gz	FASTQ	DNA	21801	71139018	85	3263.1	45044	679.0	4757.0	4778.0	0	4773	79.99	66.08
sample03.fastq.gz	FASTQ	DNA	25659	78084435	61	3043.2	34511	466.0	4725.0	4755.0	0	4750	79.57	65.52
sample04.fastq.gz	FASTQ	DNA	7170	27570070	85	3845.2	41766	526.0	5535.0	5558.0	0	5552	79.65	65.31
sample05.fastq.gz	FASTQ	DNA	19969	108463368	63	5431.6	48899	403.0	2210.0	11666.0	0	11681	81.78	68.67
sample06.fastq.gz	FASTQ	DNA	30102	133510213	73	4435.3	45353	355.0	925.5	11381.0	0	11419	81.38	68.29
sample07.fastq.gz	FASTQ	DNA	9252	21805990	75	2356.9	41672	311.0	669.5	1859.5	0	12422	79.48	65.91
```
Note the more interesting N50, Q1, Q2 and Q3 columns.