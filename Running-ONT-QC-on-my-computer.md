
## Contents
- [Which option do I need?](#which-option-do-i-need)
- [Before you start](#before-you-start)
- [Preparing your files](#preparing-your-files)
- [Option 1: Read QC only](#option-1-read-qc-only)
- [Option 2: Assembly QC (after option 1)](#option-2-assembly-qc-after-option-1)
- [Option 3: Full QC](#option-3-full-qc)
- [Output files](#output-files)
- [Understanding the QC results](#understanding-the-qc-results)
- [Errors and troubleshooting](#errors-and-troubleshooting)

## Which option do I need?

There are three ways to run ONT isolate QC:

| Option | Command | What it does | Needs |
|---|---|---|---|
| 1. Read QC only | `ont_seq_short` | Merges and renames FASTQ files, then calculates read statistics | Renaming file |
| 2. Assembly QC | `ont_seq_assembly` | Assembles the merged files from option 1 and runs assembly QC. **Only works after option 1** | Names file |
| 3. Full QC | `ont_seq` | Options 1 and 2 in one step | Renaming file and names file |

**Which to choose:**
- **Option 3** if you want everything in one go.
- **Option 1, then option 2** if you want to check read numbers and depth first, and only assemble the samples worth assembling. Assembly can take hours per sample.

## Before you start

- Open a terminal and activate the conda environment:
```bash
  conda activate cpgih_utility
```
- Runs that include assembly (options 2 and 3) can take several hours. Keep the terminal open, and make sure the computer doesn't go to sleep.

## Preparing your files

### Run folder

Put your run folder on the **Desktop**, named after your run (e.g. `O2026-071`). For options 1 and 3, it must contain a `fastq_pass` folder with one folder per barcode:

```text
Desktop/
└── O2026-071/
    └── fastq_pass/
        ├── barcode25/
        │   ├── ....fastq.gz
        │   └── ....fastq.gz
        ├── barcode26/
        └── barcode27/
```

This is the folder structure MinKNOW creates, so you normally only need to copy it to the Desktop.

### Renaming file (options 1 and 3)

Open `Desktop/share_file_templates/renaming.tsv`. **Replace everything in it** with your samples: one per line, with the barcode, a **tab**, then the sample name.

```text
barcode25	Sample01
barcode26	Sample02
barcode27	Sample03
```

- The separator **must be a tab**, not spaces.
- Sample names must not contain spaces.
- Only barcodes listed here are processed.
- Every barcode listed must have a folder in `fastq_pass` containing at least one FASTQ file.

If you use Excel, save as **Text (Tab delimited)**.

### Names file (options 2 and 3)

Open `Desktop/share_file_templates/names`. **Replace everything in it** with the samples you want to assemble, one per line. Don't leave blank lines.

```text
Sample01
Sample02
Sample03
```

These must exactly match sample names in `renaming.tsv`. You can list fewer samples here if you only want to assemble some of them.

## Option 1: Read QC only

**You need:** run folder with `fastq_pass`, and the renaming file.

```bash
ont_seq_short O2026-071
```

This creates `fastq_pass_merged/`, containing one FASTQ file per sample (e.g. `Sample01.fastq.gz`) and a `read_stats` file. See [Output files](#output-files).

## Option 2: Assembly QC (after option 1)

**You need:** option 1 output, and the names file.

**Don't rename, move or edit anything** in `fastq_pass_merged/` after running option 1.

```bash
ont_seq_assembly O2026-071
```

## Option 3: Full QC

**You need:** run folder with `fastq_pass`, the renaming file and the names file.

```bash
ont_seq O2026-071
```

For all options, replace `O2026-071` with your run folder name. Progress messages will print to the screen, and the run is finished when the command line returns.

## Output files

Results are saved inside your run folder:

```text
Desktop/O2026-071/
├── fastq_pass/                 <- original reads
├── fastq_pass_merged/          <- options 1 and 3
│   ├── Sample01.fastq.gz       <- one FASTQ file per sample
│   ├── ...
│   └── read_stats              <- read statistics (option 1 only)
└── qc/                         <- options 2 and 3
    ├── summary.xlsx            <- start here
    ├── ASSEMBLIES/             <- genome assembly for each sample
    ├── KRAKEN/                 <- species identification results
    └── ...
```

**Note:** if a barcode has only one FASTQ file, that file is *moved* out of `fastq_pass` into `fastq_pass_merged`, not copied.

For a full description of every file in `qc/`, see [[ONT-isolate-genomes#output-files]].

## Understanding the QC results

### Read QC (option 1)

`fastq_pass_merged/read_stats` is a tab-separated table, with one row per sample. Open it in Excel, or in the terminal with:

```bash
csvtk pretty -t Desktop/O2026-071/fastq_pass_merged/read_stats | less -S
```

Use the arrow keys to scroll and press `q` to exit.

Key columns:

| Column | Meaning |
|---|---|
| `num_seqs` | Number of reads |
| `sum_len` | Total bases sequenced |
| `avg_len` | Average read length |
| `N50` | Half of all bases are in reads this long or longer. Higher is better for assembly |
| `AvgQual` | Average read quality score |

**Is there enough data to assemble?** Divide `sum_len` by the expected genome size of your species. You want at least 40 (i.e. 40x depth). For example, 200,000,000 bases ÷ 5,000,000 bp genome = 40x.

### Assembly QC (options 2 and 3)

Open `qc/summary.xlsx`. Each sample gets PASS / FLAG / FAIL for four checks:

| QC check | PASS | FLAG | FAIL |
|---|---|---|---|
| Depth | 40x or more | 35–40x | Less than 35x |
| Species | Top species ≥ 80% | Top species < 80%, but top 3 species from the same genus add up to ≥ 80% | Top 3 same-genus species add up to < 80%, or no species found |
| Assembly | Assembly length within ±15% of predicted genome size | – | More than 15% difference |
| Contigs | 10 or fewer | 11–30 | More than 30, or no assembly |

A **FLAG** means check this sample more closely. A **FAIL** usually means re-sequencing, or checking for contamination or a mixed culture.

For how these are calculated and how the assembly works, see [[ONT-isolate-genomes#understanding-the-qc-results]].

## Errors and troubleshooting

| Message | What to do |
|---|---|
| `Must pass a run name` | Add your run folder name after the command |
| `Directory ... does not exist` | Check your run folder is on the Desktop and the name is spelt exactly right |
| `Input Directory Does Not Exist` | Options 1 and 3: check your run folder contains `fastq_pass`. Option 2: run option 1 first |
| `Output Directory Already Exists` | This step has been run before. Rename or delete the old `fastq_pass_merged` or `qc` folder first |
| `File Sample01 does not exist` | A name in `names` doesn't match a file in `fastq_pass_merged`, or has a typo or extra spaces |
| `command not found` | Activate the conda environment first (see [[Installation-and-Setup]]) |

**Check for errors near the start of the output.** If the merge step fails, the scripts currently keep going, so an early error can be followed by many more messages.

**Running something a second time:** delete or rename the output folder for that step first (`fastq_pass_merged` for option 1, `qc` for option 2, both for option 3). Barcodes that had only one FASTQ file will need their file moved back into `fastq_pass/barcodeXX/` before re-running option 1 or 3.