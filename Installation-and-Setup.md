## Contents
- [Which steps do I need?](#which-steps-do-i-need)
- [Step 1: Windows users only – install WSL](#step-1-windows-users-only--install-wsl)
- [Step 2: Download the tools](#step-2-download-the-tools)
- [Step 3a: CPG server users – use an existing environment](#step-3a-cpg-server-users--use-an-existing-environment)
- [Step 3b: Everyone else – create a conda environment](#step-3b-everyone-else--create-a-conda-environment)
- [Step 4: Check it worked](#step-4-check-it-worked)

## Which steps do I need?

| Your computer | Steps |
|---|---|
| Windows | 1, 2, 3b, 4 |
| Mac or Linux | 2, 3b, 4 |
| CPG server | 2, 3a, 4 |

Text in grey boxes is a command. Copy it into your terminal and press Enter. Lines starting with `#` are comments explaining the command and are not run.

## Step 1: Windows users only – install WSL

WSL lets Windows run the same commands as Mac and Linux. [More information](https://learn.microsoft.com/en-us/windows/wsl/install).

1. Open the Start menu, search **PowerShell**, right-click it and choose **Run as administrator**.
2. Run:
```powershell
   wsl --install
```
3. Restart your computer when asked.
4. Open **Ubuntu** from the Start menu and create a username and password when prompted.

**Important:** all remaining commands on this page must be run in the **Ubuntu** window, not PowerShell. When installing conda, choose the **Linux** version.

## Step 2: Download the tools

This copies the code from this website onto your computer. We put it in a folder called `Tools` in your home folder (`~` is shorthand for your home folder).

```bash
# create the Tools folder (does nothing if it already exists)
mkdir -p ~/Tools

# download ("clone") the code into it
git clone https://github.com/centre-pathogen-genomics/CPGIH_Utility.git ~/Tools/CPGIH_Utility
```

**Installing from a USB?** Copy the `CPGIH_Utility` folder from the USB into `~/Tools` instead of running `git clone`.

The rest of this wiki assumes the code is in `~/Tools/CPGIH_Utility`. If you put it somewhere else, change that path in any commands you copy.

## Step 3a: CPG server users – use an existing environment

The software is already installed. Activate it with:

```bash
conda activate /home/cwwalsh/miniconda3/envs/cpgih_utility
```

Then go to [Step 4](#step-4-check-it-worked).

## Step 3b: Everyone else – create a conda environment

Conda installs all the required software in one self-contained "environment". If you don't have conda yet, follow [[Installing Conda]] first, then come back.

```bash
# create an empty environment called cpgih_utility
conda create -n cpgih_utility -y

# switch into it (you need to do this every time you open a new terminal)
conda activate cpgih_utility

# install the software - this can take 10+ minutes
conda install -c conda-forge -c bioconda kraken2 bracken shovill seqkit csvtk flye hostile emu rasusa lrge python=3.12.3 autocycler metamdbg miniasm minimap2 minipolish myloasm parallel plassembler=1.8.5 racon raven gawk -y

# download two extra assembly scripts into the environment
# ($CONDA_PREFIX is the folder where the environment lives)
curl -L -o $CONDA_PREFIX/bin/autocycler_and_flye.py https://raw.githubusercontent.com/rrwick/Autocycler/refs/heads/main/pipelines/Fast_Autocycler_with_Flye_fallback_by_Ryan_Wick/autocycler_and_flye.py

curl -L -o $CONDA_PREFIX/bin/autocycler_trim_single.py https://raw.githubusercontent.com/rrwick/Autocycler/refs/heads/main/pipelines/Single_assembly_trimming_by_Ryan_Wick/autocycler_trim_single.py

# allow the script to be run
chmod +x $CONDA_PREFIX/bin/autocycler_and_flye.py
chmod +x $CONDA_PREFIX/bin/autocycler_trim_single.py 
```

Some tools also need reference databases: [Kraken2](https://benlangmead.github.io/aws-indexes/k2), and [emu](https://github.com/treangenlab/emu) if you use it. See [[Downloading and installing databases]].

## Step 4: Check it worked

```bash
kraken2 --version
flye --version
```

If each command prints a version number, you're set up. If you get `command not found`, check that you ran `conda activate` first.