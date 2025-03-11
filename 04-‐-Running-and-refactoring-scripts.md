Goal: https://github.com/MRCIEU/rhds-tcga/tree/t4

1. Download analysis script from blackboard - this has a whole load of analyses all in one long script
2. Add to GitHub
3. Update software requirements / install necessary packages
4. Add the GitHub package 'meffonym' (using `renv::install("perishky/meffonym")`) as this doesn't get installed automatically, then run `renv::snapshot()` to add it to the lock file
5. Refactor the script into sensible separate scripts
6. Make sure absolute paths aren't being used, e.g. use `config.env`
7. Verify that the separate scripts reproduce the analyses correctly
8. Describe the scripts in `README.md` and explain how to reproduce the analyses 
9. Push all changes to GitHub
