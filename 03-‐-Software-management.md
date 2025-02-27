Goal: https://github.com/MRCIEU/rhds-tcga/tree/t3

1. Load the R module

```
module load languages/R/4.4.1
```

2. In R, install the `renv` R package
3. Initialise the `renv` environment using `renv::init(bioconductor="3.20")`
4. As instructed, restart R and then install the required packages using `renv::instalL()`.  *This will take about 5 minutes.*
5. Update `.gitignore` to avoid adding the very large library files
    (**Warning:** .gitignore currently doesn't list these unwanted library files)
6. Push all changes to GitHub including new files `renv.lock`, `.Rprofile` and `renv/*` 

## Conda approach (fast)

Conda alternative for installing R and Bioconductor (however, won't manage versioning of packages on github).

1. Create conda environment with R and Bioconductor

```
mamba create --name r r-essentials=4.4 r-base=4.4.2
mamba activate r
mamba install -c conda-forge r-biocmanager=1.30
```

2. Save the conda environment so that it be regenerated

```
mamba env export --from-history > mamba.yml
```

