Goal: https://github.com/MRCIEU/rhds-tcga/tree/t3

1. In R install the `renv` R package
2. Initialise the `renv` environment using `renv::init(bioconductor=TRUE)`
3. Install the required packages using `renv::restore()`
4. Add `renv.lock`, `.Rprofile`, `renv/*` (including the `.gitignore` file to avoid it adding the very large library files!) to be staged, commit and push to github.