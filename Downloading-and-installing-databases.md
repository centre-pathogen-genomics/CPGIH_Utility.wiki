# Downloading and installing databases

## Contents
- [Before you start](#before-you-start)
- [Kraken2](#kraken2)
- [Plassembler](#plassembler)
- [Emu](#emu)

## Before you start

- Activate your environment first. Every command on this page needs it:
```bash
  conda activate cpgih_utility
```
- Check you have enough free disk space. The Kraken2 database needs space for both the download and the extracted files at the same time.
- Downloads can take a long time. Consider running them in [tmux](Basic-command-line-usage#running-long-jobs-with-tmux).

***

## Kraken2

The quality control scripts use Kraken2 to identify which microbes are present in your data. Kraken2 needs a reference database.

There are [many Kraken2 databases](https://benlangmead.github.io/aws-indexes/k2). Databases covering more organisms are larger and need more memory (RAM) and time to run.

We use **PlusPF-16**, which covers bacteria, archaea, viruses, fungi, protozoa and human. It suits most users identifying common bacterial isolates or profiling human microbiome samples.

**Which size do I need?** Kraken2 loads the whole database into memory.

| Your computer's RAM | Database |
|---|---|
| ~24 GB or more | PlusPF-16 |
| Less than ~24 GB | PlusPF-8 |

### Step 1: Choose your database and make a folder for it

Set `K2DB` to the name of the database you want. The name records where the database came from, its size and its build date (e.g. `k2_pluspf_16_GB_20260626` is PlusPF, 16 GB, built 26 June 2026). The QC scripts record this name in each run's output (`database_versions.txt`), so keep it as is.

Use **one** of these:

PlusPF-16:
```bash
K2DB=k2_pluspf_16_GB_20260626
```

PlusPF-8 (for computers with less RAM):
```bash
K2DB=k2_pluspf_08_GB_20260626
```

Then make the folder:
```bash
mkdir -p ~/kraken2_db/${K2DB}
```

`K2DB` only lasts for the current terminal session. If you close the terminal partway through, run the `K2DB=...` line again before continuing.

### Step 2: Download the database (this will take a while)

```bash
curl -L -o ~/kraken2_db/${K2DB}.tar.gz https://genome-idx.s3.amazonaws.com/kraken/${K2DB}.tar.gz
```

**Installing from a USB?** Copy the database file from the USB into `~/kraken2_db`. Don't rename it. Set `K2DB` to its name without `.tar.gz` (e.g. `k2_pluspf_16_GB_20260626`).

### Step 3: Extract the database

```bash
tar -xzf ~/kraken2_db/${K2DB}.tar.gz -C ~/kraken2_db/${K2DB}
```

### Step 4: Delete the download to save space

```bash
rm ~/kraken2_db/${K2DB}.tar.gz
```

### Step 5: Check the database works

```bash
kraken2-inspect --db ~/kraken2_db/${K2DB} | head
```

This may take a minute. You should see something like this (the numbers will differ):

```text
# Database options: nucleotide db, k = 35, l = 31
# Spaced mask = 11111111111111111111111111111111110011001100110011001100110011
# Toggle mask = 1110001101111110001010001100010000100111000110110101101000101101
# Total taxonomy nodes: 50914
# Table size: 1398394626
# Table capacity: 2000000000
# Min clear hash value = 16812150170552094720
100.00	1398394626	458617	R	1	root
 99.28	1388303726	356261	R1	131567	  cellular organisms
 91.48	1279314785	2721882	D	2	    Bacteria
```

### Step 6: Tell the environment where the database is

This saves the database location in your conda environment, so Kraken2 finds it automatically. Use `$HOME` rather than `~` here, because `~` is not always converted to the full path in this position.

```bash
conda env config vars set KRAKEN2_DEFAULT_DB=$HOME/kraken2_db/${K2DB}
```

You should see:

```text
To make your changes take effect please reactivate your environment
```

### Step 7: Reactivate the environment

```bash
conda deactivate
conda activate cpgih_utility
```

### Step 8: Check the setting was saved

```bash
conda env config vars list
```

You should see something like this (with your own username):

```text
KRAKEN2_DEFAULT_DB = /Users/<username>/kraken2_db/k2_pluspf_16_GB_20260626
```

This is now set every time you activate the environment, so you only need to do this once.

### Updating from an older setup

Older versions of this page put the database files straight into `~/kraken2_db`, so the QC output records the database only as `kraken2_db`. To move to the named layout without downloading again, set `K2DB` to the name of the database you downloaded, then run the commands below. If you don't know which version you have, download a new copy with Steps 1 to 8 instead.

```bash
mkdir -p ~/kraken2_db/${K2DB}
# move the old database files (everything directly inside ~/kraken2_db) into the new folder
find ~/kraken2_db -maxdepth 1 -type f -exec mv {} ~/kraken2_db/${K2DB}/ \;
conda env config vars set KRAKEN2_DEFAULT_DB=$HOME/kraken2_db/${K2DB}
conda deactivate
conda activate cpgih_utility
```

When a new database is released, repeat Steps 1 to 8 with the new name. The old database can stay in its own folder until you delete it.


***

## Plassembler

The `ont_genomesqc` script uses Plassembler to improve plasmid assembly. Download its database with:

```bash
# -d sets where to save the database; -f overwrites any existing copy
plassembler download -d $CONDA_PREFIX/plassembler_db -f
```

`$CONDA_PREFIX` is your conda environment's folder. The QC script looks for the database in this location, so don't move it.

Note: sometimes this download will fail with an error like the one below. This is caused by problems with Zenodo (the website that hosts the database, it gets weird during perios of high traffic, wait about an hour and try again)
```text
2026-09-10 16:11:10.282 | INFO     | plassembler:download:1187 - Checking database installation at /home/cwwalsh/miniforge3/envs/cpgih_utility/plassembler_db
2026-09-10 16:11:10.282 | INFO     | plassembler.utils.db:check_db_installation:36 - Removing the directory /home/cwwalsh/miniforge3/envs/cpgih_utility/plassembler_db as --force was specified
2026-09-10 16:11:10.295 | INFO     | plassembler.utils.db:check_db_installation:61 - Database directory is missing file /home/cwwalsh/miniforge3/envs/cpgih_utility/plassembler_db/plsdb_2023_11_03_v2.msh. Plassembler Database will be downloaded.
2026-09-10 16:11:10.295 | INFO     | plassembler.utils.db:get_database_zenodo:73 - Downloading Plassembler Database to the directory /home/cwwalsh/miniforge3/envs/cpgih_utility/plassembler_db
|████████████████████████████████████████| 92/92 [100%] in 0.0s (331.20k/s)
2026-09-10 16:11:41.320 | ERROR    | plassembler.utils.db:get_database_zenodo:106 - Error: corrupt database file! MD5 should be '3a24bacc05bb857dc044fc6662b58db7' but is 'dda6a9bf091d412cbdc2226ce3eb1059'
```

***

## Emu

The microbiome profiling scripts for full-length (V1–V9) 16S ONT data use Emu. Emu needs a reference database. We use the default prebuilt database. Others are available [here](https://osf.io/56uf7/files/osfstorage), and more information on Emu is [here](https://github.com/treangenlab/emu).

### Step 1: Install osfclient

osfclient downloads files from OSF, the website hosting the database.

```bash
pip install osfclient
```

### Step 2: Make a folder for the database

```bash
mkdir -p ~/emu_db
```

### Step 3: Tell the environment where the database is

```bash
conda env config vars set EMU_DATABASE_DIR=$HOME/emu_db

# reactivate so the change takes effect
conda deactivate
conda activate cpgih_utility
```

### Step 4: Download the database

```bash
cd $EMU_DATABASE_DIR
osf -p 56uf7 fetch osfstorage/emu-prebuilt/emu.tar
```

**Installing from a USB?** Copy `emu.tar` from the USB into `~/emu_db` instead.

### Step 5: Extract the database and delete the download

```bash
tar -xvf emu.tar
rm emu.tar
```

The folder should now contain two files:
- `species_taxid.fasta`: reference 16S sequences, labelled with the species they come from
- `taxonomy.tsv`: a table giving the full taxonomy (genus, family, etc.) of each species

To look inside either file, use `less`, e.g. `less taxonomy.tsv`. Press `q` to exit.