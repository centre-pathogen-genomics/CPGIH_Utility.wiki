### Conda
Conda is a tool for managing software and creating isolated environments, making it easy to install and run programs without conflicts. It works across different operating systems and supports languages like Python and R.

In bioinformatics, Conda is especially useful because it allows you to install complex tools without needing admin access. The Bioconda repository provides hundreds of bioinformatics programs, like Kraken2, SPAdes, and SAMtools, with simple installation commands. Conda helps keep software versions organized, making it easier to run and share reproducible analysis pipelines.  

Here we are going to install Miniconda - a minimalist version of anaconda with does not come with any pre-installed software packages (we will be downloading and installing these manually from Bioconda). For more information, see the miniconda homepage [here](https://www.anaconda.com/docs/getting-started/miniconda/main).  

There will be different installation steps depending on the operating system you are using (Windows, macOS, Linux). Here, we assume you are using either a Linux machine/server or running Linux through WSL2. The [miniconda documentation](https://www.anaconda.com/docs/getting-started/miniconda/install#quickstart-install-instructions) will provide alternate instructions for the other operating systems.

***

### Instructions
#### Step 0: Make an install directory
The best place to do this is usually your home directory
```bash
cd ~
mkdir ~/miniconda3/
```

#### Step 1: Download the miniconda installer
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh -O ~/miniconda3/miniconda.sh
```

#### Step 2: Run the installer script
```bash
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
```

#### Step 3: Remove installer
```bash
rm ~/miniconda3/miniconda.sh
```

#### Step 4: Refresh your shell
```bash
source ~/miniconda3/bin/activate
```

#### Step 5: Initialise conda - this will modify your PATH so that it knows where to find `conda` commands and will make it so conda is activated every time you open the terminal
```bash
conda init --all
``` 