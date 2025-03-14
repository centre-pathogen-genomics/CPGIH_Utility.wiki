### KRAKEN2
The scripts for quality control of genomic and metagenomic data use Kraken2 to identify the microbial species present. For this you will need to install suitable databases.  
There are lot of Kraken2 databases to choose from [here](https://benlangmead.github.io/aws-indexes/k2) - generally those with a greater phylogenetic range (covering bacteria, archaea, fungi, protists etc.) will be larger and require more computing time and resources.  
For the majority of users interested in identifying "non-weird" microbial isolates and profiling human microbiome data, the Standard-8 or PlusPF-8 will probably suffice.   

First, make a new directory in your home directory to store the database
```bash
mkdir ~/kraken2_db
```
Then download the database to this directory - this will take a while
```bash
curl -o ~/kraken2_db/kraken2_db.tar.gz https://genome-idx.s3.amazonaws.com/kraken/k2_standard_08gb_20241228.tar.gz
```

Now extract the database
```bash
tar -xzf ~/kraken2_db/kraken2_db.tar.gz -C ~/kraken2_db 
```

Remove the original download to save space
```bash
rm ~/kraken2_db/kraken2_db.tar.gz 
```

Inspect the database to make sure everything is set up correctly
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

The final thing you will need to do is tell conda where to find this database.  
You can do this by setting the KRAKEN_DEFAULT_DB variable.  
Note that kraken2 doesn't like the '~' symbol in the path so we will fill that in using the HOME variable.  
```bash
conda env config vars set KRAKEN2_DEFAULT_DB=$HOME/kraken2_db
```

You should then see a message like this
```bash
To make your changes take effect please reactivate your environment
```

So now we deactivate and reactivate the environment to make the changes
```bash
conda deactivate
conda activate cpgih_utility
``` 

And confirm the changes have taken effect
```bash
conda env config vars list
```

You should get an output that looks something like this  
(note the path will be different based on your system and username)
```bash
KRAKEN2_DEFAULT_DB = /Users/cwwalsh/kraken2_db
```

This will now be set every time you load the conda environment so you will not need to repeat these steps. 

:construction: add instructions for emu database :construction: