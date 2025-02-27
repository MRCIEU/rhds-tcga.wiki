Goal: https://github.com/MRCIEU/rhds-tcga/tree/t3

1. Load the R module

```
module load languages/R/4.4.1
```

2. In R, install the `renv` R package
3. Initialise the `renv` environment using `renv::init(bioconductor="3.20")` 
   (*Here we've optionally specified the most recent bioconductor version in case we later want to install bioconductor packages*)
4. As instructed, restart R and then install the required packages using `renv::install()` 
   (*This will take about 5 minutes*)
5. Record these package versions in your lockfile using `renv::snapshot()`
6. Update `.gitignore` to avoid adding the very large library files
    (**Warning:** .gitignore currently doesn't list these unwanted library files)
7. Push all changes to GitHub including new files `renv.lock`, `.Rprofile` and `renv/*` 

If you ever need to install an additional packages, install them, and then repeat steps 5-7 above.

<mark><u>Actually tried this by installing the `khroma` and `phreeqc` packages, however renv refused to update the lock file when I called snapshot() saying that "The lockfile is already up to date".</u></mark>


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

