### KRAKEN2
The scripts for quality control of genomic and metagenomic data use Kraken2 to identify the microbial species present. For this you will need to install suitable databases.  
There are lot of Kraken2 databases to choose from [here](https://benlangmead.github.io/aws-indexes/k2) - generally those with a greater phylogenetic range (covering bacteria, archaea, fungi, protists etc.) will be larger and require more computing time and resources.  
For the majority of users interested in identifying "non-weird" microbial isolates and profiling human microbiome data, the Standard-16 or PlusPF-16 will probably suffice.  

If you are running this on a computer with less than 16Gb of RAM then you will need to use a smaller database (eg. Standard-8).  
Note, the one we are installing here does not include sequences from protozoa or fungi - if you are interested in those then the PlusPF-16 might be better.     

#### Step 1: Make a new directory in your home directory to store the database
```bash
mkdir ~/kraken2_db
```
#### Step 2: Download the database to this directory - this will take a while
```bash
curl -o ~/kraken2_db/kraken2_db.tar.gz https://genome-idx.s3.amazonaws.com/kraken/k2_standard_16gb_20241228.tar.gz
```

If you are using a pre-loaded external hard drive, you can copy the file kraken2_db.tar.gz into this location instead. If your computer does not have enough RAM to run the 16GB database (as it must hold the database in memory to run it), you can use the 8GB version. To do so, download it/move it from the hard drive, put it in this location, and name it kraken2_db.tar.gz

#### Step 3: Extract the database
```bash
tar -xzf ~/kraken2_db/kraken2_db.tar.gz -C ~/kraken2_db 
```

#### Step 4: Remove the original download to save space
```bash
rm ~/kraken2_db/kraken2_db.tar.gz 
```

#### Step 5: Inspect the database to make sure everything is set up correctly
```bash
kraken2-inspect --db ~/kraken2_db | head
```

You should get an output that looks something like this
```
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

#### Step 6: Tell conda where to find the database.  
You can do this by setting the KRAKEN_DEFAULT_DB variable.  
Note that kraken2 doesn't like the '~' symbol in the path so we will fill that in using the HOME variable.  
```bash
conda env config vars set KRAKEN2_DEFAULT_DB=$HOME/kraken2_db
```

You should then see a message like this
```bash
To make your changes take effect please reactivate your environment
```

#### Step 7: Deactivate and reactivate the environment to make the changes
```bash
conda deactivate
conda activate cpgih_utility
``` 

#### Step 8: Confirm the changes have taken effect
```bash
conda env config vars list
```

You should get an output that looks something like this  
(note the path will be different based on your system and username)
```bash
KRAKEN2_DEFAULT_DB = /Users/cwwalsh/kraken2_db
```

This will now be set every time you load the conda environment so you will not need to repeat these steps.  


***

### Plassembler

This is used by the ont_genomesqc script to improve the assembly of plasmids. The database can be easily installed like so:

```bash
plassembler download -d $CONDA_PREFIX/plassembler_db -f
```

This will download the db into your conda environment directory, which is in your PATH, meaning the qc script will be able to find it.


***

### Emu
The scripts for microbiome profiling from ONT V1-V9 16S data uses Emu. For this you will need to install the database.  
There are a few prebuilt ones to choose from [here](https://osf.io/56uf7/files/osfstorage) - we will just use the default.  

More information on Emu can be found [here](https://github.com/treangenlab/emu?tab=readme-ov-file).  I have just copied the code for downloading and extracting the database.  

#### Step 1: Install osfclient.  
This is a python library that allows us to download the database from `osfclient`.  
Make sure the `cphih_utility` conda environment is active for this.

```bash
pip install osfclient
```

#### Step 2: Create a directory to store the database.  
Like with Kraken2 above, we will do this in the home (`~`) directory 
```bash
mkdir ~/emu_db
```

#### Step 3: Tell conda where to find this database using the EMU_DATABASE_DIR variable
```bash
export EMU_DATABASE_DIR=$HOME/emu_db/
```

#### Step 4: Navigate to this directory and download the database
```bash
cd ${EMU_DATABASE_DIR}
osf -p 56uf7 fetch osfstorage/emu-prebuilt/emu.tar
```

If using a pre-loaded external hard drive, you can copy emu.tar from the hard drive to this same location.

#### Step 5: Extract the archive and delete it to save space
```bash
tar -xvf emu.tar
rm emu.tar
```

The database directory should now contain two files:
- `species_taxid.fasta` is a multiFASTA file containing reference 16S sequencing an information about what species they represent
- `taxonomy.tsv` is a TSV file containing the taxonomic lineage of each species in the database

You can inspect either using the `less` command if you want to see what is going on under the hood.