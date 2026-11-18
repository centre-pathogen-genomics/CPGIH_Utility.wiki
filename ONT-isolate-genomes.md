# ONT genome QC

## Contents
- [What this script does](#what-this-script-does)
- [Before you start](#before-you-start)
- [Step 1: Prepare your FASTQ files](#step-1-prepare-your-fastq-files)
- [Step 2: Create a names file](#step-2-create-a-names-file)
- [Step 3: Run the script](#step-3-run-the-script)
- [Worked example](#worked-example)
- [Output files](#output-files)
- [How the assembly works](#how-the-assembly-works)
- [Understanding the QC results](#understanding-the-qc-results)
- [Errors and troubleshooting](#errors-and-troubleshooting)

## What this script does

`ont_genomesqc.sh` checks the quality of Oxford Nanopore (ONT) whole genome sequencing data from bacterial isolates. For each sample it:

1. Calculates read statistics: number of reads, total bases, read length distribution
2. Identifies the species present using [Kraken2](https://github.com/DerrickWood/kraken2)
3. Predicts the genome size using [LRGE](https://github.com/mbhall88/lrge), and checks it against the typical genome size for the species Kraken2 found
4. Assembles the genome using [Autocycler](https://github.com/rrwick/Autocycler), with [Flye](https://github.com/mikolmogorov/Flye) as a fallback, and checks contigs for plasmid matches with [Plassembler](https://github.com/gbouras13/plassembler) (see [How the assembly works](#how-the-assembly-works))
5. Gives each sample PASS / FLAG / FAIL results for depth, species, assembly size and number of [contigs](https://en.wikipedia.org/wiki/Contig)

All results are combined into one spreadsheet, `summary.xlsx`.

## Before you start

- **Data type:** this script is set up for ONT **R10** chemistry data.
- **Computer:** the script uses 16 CPU threads, and needs enough memory (RAM) for your Kraken2 database. 
- **Software:** activate the conda environment:
```bash
  conda activate cpgih_utility
```
- **Kraken2 database:** must be downloaded and set up. See [[Downloading and installing databases]].
- **Plassembler database:** must be downloaded. See [[Downloading and installing databases]].
- **Run time:** assembly can take a long time for each sample. Use `nohup` or `tmux` so your job keeps running if you disconnect. See [[General tips]].

## Step 1: Prepare your FASTQ files

Your input FASTQ files must:
- all be in one folder
- have one file per sample (merge the files if needed)
- be named `<sample name>.fastq.gz`, e.g. `sample01.fastq.gz`

To merge and rename files from a sequencing run, see [[ONT FASTQ merge and rename]].

## Step 2: Create a names file

This is a plain text file listing the samples to process, one per line. The names must match the FASTQ file names without `.fastq.gz`. Don't leave blank lines.

```text
sample01
sample02
sample03
```

You can create it on the command line (see [Worked example](#worked-example)), or in a text editor such as Notepad (Windows) or TextEdit in plain text mode (Mac).

**Made the file in Word or Excel, or on Windows?** It may contain hidden formatting that causes "file does not exist" errors. Remove it with:
```bash
dos2unix names
```

## Step 3: Run the script

```bash
~/Tools/CPGIH_Utility/Scripts/ont_genomesqc.sh names /path/to/input_folder/ /path/to/output_folder/
```

The three inputs are, in order:

| Input | Meaning |
|---|---|
| `names` | Your names file |
| `/path/to/input_folder/` | Folder containing your FASTQ files |
| `/path/to/output_folder/` | Where results will be saved. **This folder must not already exist**; the script creates it |

## Worked example

You sequenced 5 bacterial isolates and [merged and renamed the FASTQ files](ONT-FASTQ-merge-and-rename). They are in `seq_ont_001/fastq_pass_merged/`. You want to check 3 of them.

**Check your input files:**
```bash
ls seq_ont_001/fastq_pass_merged/
```
```text
sample01.fastq.gz  sample02.fastq.gz  sample03.fastq.gz  sample04.fastq.gz  sample05.fastq.gz
```

**Create the names file:**
```bash
# write the three sample names into a file called 'names', one per line
printf "sample01\nsample02\nsample03\n" > names
```

**Run the script in the background:**
```bash
nohup ~/Tools/CPGIH_Utility/Scripts/ont_genomesqc.sh names seq_ont_001/fastq_pass_merged/ seq_ont_001_qc > log_seq_ont_001.txt 2>&1 &
```

**Check progress:**
```bash
tail -f log_seq_ont_001.txt
```

## Output files

When the script finishes, the output folder looks like this:

```text
seq_ont_001_qc/
├── summary.xlsx                          <- start here
├── summary.tsv
├── read_stats.tsv
├── assembly_stats.tsv
├── emptysamples.info
├── database_versions.txt                 <- Kraken2 and Plassembler databases used
├── ASSEMBLIES/
│   ├── sample01_assembly.fasta           <- final assembly
│   ├── sample01_plassembler_summary.tsv  <- plasmid summary (if produced)
│   ├── sample01/                         <- intermediate assembly files
│   └── ... (same for each sample)
└── KRAKEN/
    ├── top3species.tsv
    ├── sample01_report.tsv
    ├── sample01_report_species.tsv
    ├── sample01_report_top10species.tsv
    └── ... (same for each sample)
```

| File | Contents |
|---|---|
| `summary.xlsx` | All results and QC calls with plain-English column names. Open in Excel |
| `summary.tsv` | The same results in text format, with short column names, for use in scripts |
| `read_stats.tsv` | Read statistics for each sample |
| `assembly_stats.tsv` | Number of contigs, assembly length and [N50](https://en.wikipedia.org/wiki/N50,_L50,_and_related_statistics#N50) for each sample |
| `database_versions.txt` | Names of the Kraken2 and Plassembler databases used for this run |
| `emptysamples.info` | Samples skipped because their FASTQ file contained no reads |
| `ASSEMBLIES/<sample>_assembly.fasta` | The final genome assembly for each sample |
| `KRAKEN/top3species.tsv` | The 3 most abundant species in each sample |
| `KRAKEN/<sample>_report*.tsv` | Full Kraken2 results for each sample |

To view `summary.tsv` in the terminal:
```bash
csvtk pretty -t seq_ont_001_qc/summary.tsv | less -S
```
Use the arrow keys to scroll and press `q` to exit.

## How the assembly works

Each sample is assembled with Ryan Wick's [Fast Autocycler with Flye fallback](https://github.com/rrwick/Autocycler/tree/main/pipelines/Fast_Autocycler_with_Flye_fallback_by_Ryan_Wick) pipeline:

1. **Autocycler (first choice):** the reads are assembled many times using several different assemblers. Autocycler then combines these into a single consensus assembly. Different assemblers make different mistakes, so the consensus is usually more accurate and complete than any one assembly, and small plasmids are more likely to be recovered.
2. **Flye (fallback):** a single Flye assembly is also made. It is used if Autocycler can't produce a complete assembly of the expected size.
3. **Plasmid check:** each contig in the final assembly is compared against a database of known plasmids. Results are in `ASSEMBLIES/<sample>_plassembler_summary.tsv`. A match suggests, but does not prove, that a contig is a plasmid.

The column "final assembly tool used" in `summary.xlsx` shows which assembler was used for each sample. An Autocycler assembly is usually a complete genome. A Flye assembly is more likely to be fragmented or contain errors. Common reasons for falling back to Flye are low depth, contamination or a mixed culture. Details for each sample are in `ASSEMBLIES/<sample>/assembly.log`.

## Understanding the QC results

**Predicted genome size:** LRGE estimates the genome size from the reads. If this is more than 15% different from the typical size for the top species identified by Kraken2, the NCBI value is used instead. The typical genome size is pulled from the file `data/prok_species_genome_size_stats.tsv` included in the repository. It is the median of NCBI GenBank assemblies of that species excluding those flagged by NCBI as "atypical". It uses the size calculated from complete assemblies if available, otherwise the median is calculated from all assemblies. The column "predicted genome size tool used" shows which method was used. The possible values are: `lrge` (the genome size estimate was deemed accurate for the species and is used), `ncbi_median_complete`/`ncbi_median_all` (the estimated genome size was deemed inaccurate so the median value from the database was used instead), or `lrge_unverified` (the estimate was used because a matching species was not found in the database).  

**Mean depth:** total read bases ÷ predicted genome size. This is roughly how many times each position in the genome was sequenced.

**Species percentages:** calculated from reads that Kraken2 assigned to a species. Reads it could not classify are not included.

| QC check | PASS | FLAG | FAIL |
|---|---|---|---|
| Depth | 40x or more | 35–40x | Less than 35x |
| Species | Top species ≥ 80% | Top species < 80%, but top 3 species from the same genus add up to ≥ 80% | Top 3 same-genus species add up to < 80%, or no species found |
| Assembly | Assembly length within ±15% of predicted genome size | – | More than 15% difference |
| Contigs | 10 or fewer | 11–30 | More than 30, or no assembly |

A **FLAG** means check this sample more closely. A **FAIL** usually means re-sequencing, or checking for contamination or a mixed culture.

## Errors and troubleshooting

The script stops with an error if:
- the names file does not exist
- the input folder does not exist
- the output folder already exists (choose a new name, or delete the old folder)
- any FASTQ file listed in the names file does not exist
- the genome size table is missing from data/: re-clone or git pull, or set the variable `GSIZEDB` to its location.

**"File sample01 does not exist" but the file is there?** Your names file probably has hidden formatting or blank lines. Run `dos2unix names` and remove any empty lines.

**Samples with empty FASTQ files** are skipped automatically and listed in `emptysamples.info`.