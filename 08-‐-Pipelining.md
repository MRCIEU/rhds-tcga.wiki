Goal: https://github.com/MRCIEU/rhds-tcga

1. Create a `Snakefile` in the base directory of the repository that will run all steps in the analysis
2. Add instructions for running the pipeline to the `README.md` file
3. Push the `Snakefile` file and all changes to GitHub

**Note:** This pipeline does not use docker


```
module load languages/R/4.4.1
module load languages/python/3.12.3
pip3 install dotenv
...
```