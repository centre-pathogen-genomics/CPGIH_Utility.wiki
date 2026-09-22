# Installing Conda

## Contents
- [What is conda?](#what-is-conda)
- [Step 1: Download the installer](#step-1-download-the-installer)
- [Step 2: Run the installer](#step-2-run-the-installer)
- [Step 3: Set up conda](#step-3-set-up-conda)
- [Step 4: Set up Bioconda](#step-4-set-up-bioconda)
- [Step 5: Check it worked](#step-5-check-it-worked)
- [Apple Silicon Macs (M1/M2/M3/M4)](#apple-silicon-macs-m1m2m3m4)

## What is conda?

Conda installs software into isolated "environments", so different programs don't conflict with each other. You don't need admin access to use it.

[Bioconda](https://bioconda.github.io/) is a collection of over 10,000 bioinformatics tools, such as Kraken2, SPAdes and SAMtools, that can be installed with conda.

We use **Miniconda**, a minimal version of conda that comes without extra software. We install the tools we need from Bioconda instead. More information: [Miniconda homepage](https://www.anaconda.com/docs/getting-started/miniconda/main).

These instructions work on **Mac**, **Linux** and **Windows (through WSL)**. Windows users: complete [[Installation-and-setup]] Step 1 first, then run everything below in the **Ubuntu** window.

## Step 1: Download the installer

```bash
# create a folder for conda in your home folder
mkdir -p ~/miniconda3

# work out which installer your computer needs (Mac or Linux, Intel or ARM)
OS=$(uname); [ "$OS" = "Darwin" ] && OS=MacOSX

# download the installer
curl -L "https://repo.anaconda.com/miniconda/Miniconda3-latest-${OS}-$(uname -m).sh" -o ~/miniconda3/miniconda.sh
```

**Installing from a USB?** Copy `miniconda.sh` from the USB into `~/miniconda3` instead of running the two commands after `mkdir`.

## Step 2: Run the installer

```bash
# install conda into the miniconda3 folder
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3

# delete the installer - it's no longer needed
rm ~/miniconda3/miniconda.sh
```

## Step 3: Set up conda

```bash
# turn on conda for this terminal window
source ~/miniconda3/bin/activate

# make conda turn on automatically in every new terminal window
conda init --all
```

**Close the terminal and open a new one.** You should now see `(base)` at the start of your command line.

## Step 4: Set up Bioconda

Run this once. It tells conda where to find bioinformatics software.

```bash
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict

# stop using Anaconda's default channel (not needed, and may require a paid licence for large organisations)
conda config --remove channels defaults
```

## Step 5: Check it worked

```bash
conda --version
```

If this prints a version number, conda is installed. You can now go back to [[Installation-and-setup]] and create an environment.

**Important:** don't install tools into `(base)`. Always create a separate environment for your tools, as shown on the [[Installation-and-setup]] page. Installing into `base` can break conda.

## Apple Silicon Macs (M1/M2/M3/M4)

Some Bioconda tools aren't yet available for Apple Silicon. If you get a `PackagesNotFoundError`, create your environment in Intel mode instead. Your Mac will run those tools through Rosetta, Apple's translation software.

```bash
# install Rosetta (only needed once)
softwareupdate --install-rosetta --agree-to-license

# create the environment in Intel mode
CONDA_SUBDIR=osx-64 conda create -n cpgih_utility -y
conda activate cpgih_utility

# make this environment always use Intel mode
conda config --env --set subdir osx-64
```

Then continue with the install commands on the [[Installation-and-setup]] page.