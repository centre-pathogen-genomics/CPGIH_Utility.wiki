### FOR WINDOWS COMPUTERS ONLY
If you are using a Windows computer, you must install [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) to use these commands. This can be done in Powershell

```bash
# install wsl (WINDOWS ONLY) so that you can use the same commands as mac/linux machines
wsl --install
wsl.exe -d Ubuntu
```

### FOR ALL COMPUTERS
Then for all computers, the first thing you need to do is clone this repository to your local machine/server (copy the code and script from this website to the computer where they will be run).  

You can copy these to any directory (folder), but for the purposes of this documentation we will do it in a new directory called `Tools/` in your home directory (`~`).  

```bash
# create directory/folder to store repository locally
mkdir ~/Tools/

# clone repository to newly created directory
git clone https://github.com/centre-pathogen-genomics/CPGIH_Utility.git ~/Tools/CPGIH_Utility
```

If trying to install from a pre-loaded USB, you can copy the CPGIH_Utility directory from the hard drive into the Tools directory you just created.

You now have the files needed to run this code downloaded onto your computer - make sure you know where it is downloaded to! We will assume that it is in this folder for the rest of the code, however if it is somewhere else, you will have to change the code to direct it to where your repository is located.

### FOR CPG SERVERS

If you are using the CPG servers is it easiest to just load Calum or Taylor's conda environments. This will set all the paths correctly. 

```bash
conda activate /home/cwwalsh/miniconda3/envs/cpgih_utility
```

Alternatively you can make your own conda environment, see below.

### SETTING UP CONDA 

Follow this link for more information on [[Installing Conda]]
Once conda is installed, you can come back here and create an environment as below.

Following these steps should give you a single environment that does everything - you will need to install your own databases for [Kraken2](https://benlangmead.github.io/aws-indexes/k2) (and [emu](https://github.com/treangenlab/emu) if needed) or modify the scripts to use existing ones.  A guide to downloading databases is provided at [[Downloading and installing databases]]).

### CREATING A CONDA ENVIRONMENT

```bash
# create a conda environment into which you will install the software
conda create -n cpgih_utility -y

# activate the conda environment
conda activate cpgih_utility

# install the required software - this might take a while
conda install -c bioconda -c conda-forge kraken2 shovill seqkit csvtk flye emu rasusa lrge python=3.12.3 autocycler metamdbg miniasm minimap2 minipolish myloasm parallel plassembler=1.8.5 racon raven gawk -y

# download the autocycler_and_flye.py script for assembling ONT isolate data
wget https://raw.githubusercontent.com/rrwick/Autocycler/refs/heads/main/pipelines/Fast_Autocycler_with_Flye_fallback_by_Ryan_Wick/autocycler_and_flye.py -O $CONDA_PREFIX/bin/autocycler_and_flye.py

# give yourself permission to run the autocycler_and_flye.py script
chmod +x $CONDA_PREFIX/bin/autocycler_and_flye.py
```
