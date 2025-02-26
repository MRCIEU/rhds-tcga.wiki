Goal: https://github.com/MRCIEU/rhds-tcga/tree/t3

1. In R, install the `renv` R package
2. Initialise the `renv` environment using `renv::init(bioconductor=TRUE)`
3. Install the required packages using `renv::restore()`
4. Update `.gitignore` to avoid adding the very large library files
    (**Warning:** .gitignore currently doesn't list these unwanted library files)
5. Push all changes to GitHub including new files `renv.lock`, `.Rprofile` and `renv/*` 

To make this faster, particularly in the case of Bioconductor packages, 
we could use the Posit Package Manager to host a mirror of the bioconductor packages we use:
* instructions https://www.appsilon.com/post/renv-bioconductor
* free public version of the manager https://posit.co/products/cloud/public-package-manager/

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

