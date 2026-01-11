Goal: https://github.com/MRCIEU/rhds-tcga/tree/t3

## Using `renv` for package management

`renv` is a good solution if all your dependencies for your project are R packages. It can also handle R packages installed directly from GitHub.

### Initial setup

1. Open a bc4 remote VSCode window. It should automatically load R because we added it to our `~/.bashrc` file, however if R is not available run this command or add it to `~/.bashrc`

```
module load languages/R/4.4.1
```

2. In R, install the `renv` R package using `install.packages("renv")`
3. Initialise the `renv` environment using `renv::init(bioconductor="3.20")` 
   (*Here we've optionally specified the most recent bioconductor version in case we later want to install bioconductor packages*)
4. As instructed, restart R and then install the required packages using `renv::install()` 
   (*This will take about 5 minutes*)
5. Record these package versions in your lockfile using `renv::snapshot()`
6. Note that it creates `.Rprofile` and `renv.lock` files and a `renv/` directory. The `renv/` directory contains a lot of very large library files, so we don't want to accidentally add these to our github repository. Handily, renv automatically creates a `renv/.gitignore` file, so we should add that to our github repository alonside the other relevant files e.g.

    ```
    git add renv.lock .Rprofile renv/.gitignore renv/*
    git commit -m "added renv configuration"
    git push
    ```

### Documenting the use of `renv`

Importantly, now update your `README.md` to explain how the environment should be created by others e.g. you could add this to your README.md:

```
## Setup

To install the relevant packages use renv.

1. Install renv using `install.packages("renv")`
2. Install the relevant packages using `renv::restore()`
```

Commit and push your changes to github.

### Adding more packages over the course of the project

If you ever require additional packages for this project, install them, and then repeat steps 5-7 above to make sure that those requirements are recorded.
<i>Note that the new packages will need to appear in your code for renv to notice the additions</i>, e.g. by having `library(new_package)` in one of your files.


## Conda/Mamba approach (fast)

Conda and Mamba are fast alternatives for installing R packages. 
However, it is important realize that it can only handle packages on CRAN or Bioconductor, 
packages distributed only on GitHub cannot be managed.

### Installing conda/mamba

Conda and Mamba are *package managers*. We will focus on Mamba because it is a faster implementation than Conda. A package manager is a tool for installing packages. Mamba can be installed via a *distribution*, which is a bundle including the package manager, some core packages, and a pre-configured set of channels from which to obtain new packages.

We will use the [miniforge](https://github.com/conda-forge/miniforge) distribution to install mamba. To install:

```
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh -p ${WORK}/opt/miniforge3
```

- Suggest installing it in this location: `/mnt/storage/scratch/<YOUR BC4 USERNAME>/opt/miniforge3`
- Suggest choosing `no` when it asks if you want conda to be activated on startup

After it's installed, we can write a script to manually activate mamba. e.g. create a new script `code ~/initMamba.sh` and add the following to it:

```
#!/bin/bash

eval "$(/mnt/storage/scratch/${USER}/opt/miniforge3/bin/conda shell.bash hook)" 
. "/mnt/storage/scratch/${USER}/opt/miniforge3/etc/profile.d/mamba.sh"

```

Now you should be able to initialise mamba with

```
source ~/initMamba.sh
```

You will now see that `(base)` appears at the start of your command prompt, indicating that you are in the base conda environment. Check that mamba works with:

```
mamba --version
```

### Create conda environment with R and Bioconductor

```
mamba create --name rhds r-essentials=4.4 r-base=4.4.1
mamba activate rhds
mamba install -c conda-forge r-biocmanager=1.30
```

You can install more packages as you go, it's very fast compared to using `install.packages()` in R because these are all pre-compiled binaries. (e.g. the bioconductor package would take about 1hr to install conventionally)

```
mamba install -c conda-forge r-base r-here r-readxl r-ggplot2 r-ggrepel
mamba install -c bioconda bioconductor-illuminaHumanMethylation450kanno.ilmn12.hg19 
```

### Save the conda environment so that it can be regenerated

```
mamba env export --from-history | grep -v "^prefix:" > environment.yml
```

This `mamba_environment.yml` file would now be added to your git repository e.g.

```
git add mamba_environment.yml
git commit -m "Added conda environment"
git push
```

This means that if someone else wants to recreate the same environment they would run:

```
git clone <github URL>
cd rhds
mamba env create -f mamba_environment.yml
mamba activate rhds
```

Make sure to include this information in your documentation!


