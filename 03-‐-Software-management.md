Goal: https://github.com/MRCIEU/rhds-tcga/tree/t3

## Basic (slow) renv

1. In R, install the `renv` R package
2. Initialise the `renv` environment using `renv::init(bioconductor=TRUE)`
3. Install the required packages using `renv::restore()`
4. Update `.gitignore` to avoid adding the very large library files
    (**Warning:** .gitignore currently doesn't list these unwanted library files)
5. Push all changes to GitHub including new files `renv.lock`, `.Rprofile` and `renv/*` 

## Conda approach (fast)

Conda alternative for installing R and Bioconductor (however, won't manage versioning of packages on github).

1. Create conda environment with R and Bioconductor

```
mamba create --name r r-essentials=4.4 r-base=4.4.2
mamba activate r
mamba install -c conda-forge r-biocmanager=1.30
mamba install -c bioconda -c conda-forge bioconductor-IlluminaHumanMethylation450kanno.ilmn12.hg19=0.6.1
```

2. Save the conda environment so that it be regenerated

```
mamba env export --from-history > mamba.yml
```

## renv with 

To make renv faster, particularly in the case of Bioconductor packages, 
we could use the Posit Package Manager:
* instructions https://www.appsilon.com/post/renv-bioconductor
* free public version of the manager https://posit.co/products/cloud/public-package-manager/

Use https://posit.co/products/cloud/public-package-manager/ to 
create .Rprofile using the website "SETUP". 
You'll need to have target operating system,
e.g. in linux, `cat /etc/os-release`, and a bioconductor package you'd like to install.

```
# Configure BioCManager to use Posit Package Manager:
options(BioC_mirror = "https://packagemanager.posit.co/bioconductor/2025-02-26")
options(BIOCONDUCTOR_CONFIG_FILE = "https://packagemanager.posit.co/bioconductor/2025-02-26/config.yaml")

# Set the Bioconductor version to prevent defaulting to a newer version:
Sys.setenv("R_BIOC_VERSION" = "3.21")

# Configure a CRAN snapshot compatible with Bioconductor 3.21:
options(repos = c(CRAN = "https://packagemanager.posit.co/cran/__linux__/rhel9/2025-02-26"))
```

Put this .Rprofile in your working directory and start R.

```
module load languages/R/4.4.1
R
```

Verify that your new profile.

```
BiocManager::repositories()
```

Initialize your renv environment.

```
install.packages("renv")
renv::init(bioconductor = "3.20")
```

Restart R.

```
renv::restore()
```

Install R packages as needed.

```
BiocManager::install('IlluminaHumanMethylation450kanno.ilmn12.hg19')
```




