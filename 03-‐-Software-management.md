Goal: https://github.com/MRCIEU/rhds-tcga/tree/t3

1. In R, install the `renv` R package
2. Initialise the `renv` environment using `renv::init(bioconductor=TRUE)`
3. Install the required packages using `renv::restore()`
4. Update `.gitignore` to avoid adding the very large library files
    (**Warning:** .gitignore currently doesn't list these unwanted library files)
5. Push all changes to GitHub including new files `renv.lock`, `.Rprofile` and `renv/*` 

Everything can be installed like this using mamba:

1. `mamba create --name r r-essentials r-base`
2. `mamba install -c bioconda -c conda-forge bioconductor-IlluminaHumanMethylation450kanno.ilmn12.hg19`
