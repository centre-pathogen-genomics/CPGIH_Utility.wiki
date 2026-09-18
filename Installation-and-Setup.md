If you are using a Windows computer, you must install WSL to use these commands. This can be done in Powershell
FOR WINDOWS COMPUTERS ONLY:
```bash
# install wsl (ON WINDOWS ONLY) so that you can use the same commands as mac/linux machines
wsl --install
wsl.exe -d Ubuntu
```

FOR ALL COMPUTERS:
Then for all computers, the first thing you need to do is copy this repository to your local machine/server (put the codes on your computer).  
You can do this to any directory/folder, but for the purposes of this documentation we will do it in a new directory called `Tools/` in your home directory (`~`).  

```bash
# create directory/folder to store repository locally
mkdir ~/Tools/

# clone repository to newly created directory
git clone https://github.com/centre-pathogen-genomics/CPGIH_Utility.git ~/Tools/CPGIH_Utility
```
If trying to install from a pre-loaded USB, you can copy the CPGIH_Utility directory from the hard drive into the Tools directory you just created.

You now have the files needed to run this code downloaded onto your computer - make sure you know where it is downloaded to! We will assume that it is in this folder for the rest of the code, however if it is somewhere else, you will have to change the code to direct it to where your repository is located.

If you are using the CPG servers is it easiest to just load my conda env - it should set all the paths correctly.  

```bash
conda activate /home/cwwalsh/miniconda3/envs/cpgih_utility
```

Alternatively you can make your own conda environment.  

See this page for more information on [[Installing Conda]]
Once Conda is installed, you can come back here and create a conda environment as below.

Following these steps should give you one that does everything - you will need to install your own databases for [Kraken2](https://benlangmead.github.io/aws-indexes/k2) and [emu](https://github.com/treangenlab/emu) (for a guide see [[Downloading and installing databases]]) or modify the scripts to use existing ones.  

```bash
# create a conda environment into which you will install the software
conda create -n cpgih_utility -y

# activate the conda environment
conda activate cpgih_utility

# install the required software 
conda install -c bioconda -c conda-forge kraken2 shovill seqkit csvtk flye emu rasusa lrge python=3.12.3 autocycler metamdbg miniasm minimap2 minipolish myloasm parallel plassembler=1.8.5 racon raven -y

# download autocycler_and_flye.py script 
wget https://raw.githubusercontent.com/rrwick/Autocycler/refs/heads/main/pipelines/Fast_Autocycler_with_Flye_fallback_by_Ryan_Wick/autocycler_and_flye.py -O $CONDA_PREFIX/bin/autocycler_and_flye.py

# give yourself permission to run the autocycler script
chmod +x $CONDA_PREFIX/bin/autocycler_and_flye.py
```

A potential sticking point when running the script for QC of ONT and Illumina isolates data is generating the kraken2 top3 species report.  
This uses GNU awk (`gawk`) which is not standard on some flavours of Linux. If your OS does not have this available then you can install it using 

```bash
sudo apt install gawk
```

I think it can also be installed through conda (`conda install gawk`) but I have not tried it 