Goal: https://github.com/MRCIEU/rhds-tcga/tree/t3

1. In R install the `renv` R package
2. Initialise the `renv` environment using `renv::init(bioconductor=TRUE)`
3. Install the required packages using `renv::restore()`
4. Add the GitHub package using `renv::install("perishky/meffonym")` as this doesn't get installed automatically. Then run `renv::snapshot()` to add it to the lock file.
5. Add `renv.lock`, `.Rprofile`, `renv/*` (including the `.gitignore` file to avoid it adding the very large library files!) to be staged, commit and push to github.