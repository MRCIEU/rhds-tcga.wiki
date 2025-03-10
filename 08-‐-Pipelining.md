Goal: https://github.com/MRCIEU/rhds-tcga

## Running the pipeline *without* containers

### Create `config.env`

Ensure that you have `config.env` file in the base directory (created in an earlier practical session).

### Ensure mamba activated

### Create a mamba environment for the pipeline

```
mamba create --name "rhds-tcga" python=3.12.8
mamba activate rhds-tcga
```

### Install snakemake and dotenv

```
pip3 install snakemake==8.28.0
pip3 install dotenv==0.9.9
```

### Install pipeline dependencies

Load the R module

```
module load languages/R/4.4.1
```

> If the desired version of R was not installed,
> it could hhave been installed using mamba:

```
mamba install conda-forge::r-base=4.4.2
```

Start R and install R packages using the
renv lock file `renv.lock` (created in an earlier practical session).

```R
renv::restore()
```

### Create a `Snakefile`

Add a `Snakefile` to the base directory of the repository that will
run all analysis steps.

### Provide instructions for pipeline users

Add instructions for installing and
running the pipeline to the `README.md` file.

### Run the pipeline

```
snakemake --config CONFIGENV=config.env
```

## Running the pipeline *with* containers

Telling snakemake to use containers to execute rules
can be done in two steps:

1. For each rule to be executed in a container,
   add a `container:` attribute to the rule
   along with the name of the `.sif` image file.

2. Add directory mounting information to the command line
   when running snakemake:

```
source config.env

snakemake --config CONFIGENV=config.env \
    --use-apptainer \
    --apptainer-args "--cwd /pipeline -B scripts:/pipeline/scripts -B ${DATADIR} -B ${RESULTSDIR} -B ${DOCSDIR}"
```

## Running the pipeline *with* containers *using a script*


Running snakemake could be simplified by moving some of the command-line
information to `config.env`
and creating a `run-pipeline.sh` script, i.e.

1. Add the following to `config.env`.

```
SNAKEMAKE_ARGS=(--use-apptainer --apptainer-args "--cwd /pipeline -B scripts:/pipeline/scripts -B ${DATADIR} -B ${RESULTSDIR} -B ${DOCSDIR}")
```

2. Create `run-pipeline.sh`

```
#!/bin/bash

CONFIGENV=config.env

source $CONFIGENV

set -x
snakemake --config CONFIGENV=$CONFIGENV "${SNAKEMAKE_ARGS[@]}"
set +x
```

3. Run snakemake using `run-pipeline.sh`

```
bash run-pipeline.sh 
```
