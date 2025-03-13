Goal: https://github.com/MRCIEU/rhds-tcga/tree/t8

In this session, we will create a snakemake pipeline.
Although the pipeline could be run without containers,
to simplify things we will focus on running it within containers.

## Create `config.env`

Ensure that you have `config.env` file in the base directory
(created in an earlier practical session).

## Ensure that mamba activated

## Create a mamba environment for the pipeline

We will need Python installed to install and run snakemake.

```
mamba create --name "rhds-tcga" python=3.12.8
mamba activate rhds-tcga
```

## Install snakemake and dotenv

```
pip3 install snakemake==8.28.0
pip3 install dotenv==0.9.9
```

## Create a `Snakefile`

Add a `Snakefile` to the base directory of the repository that will
run all analysis steps as described in the lecture. 

You may choose to put all the rules in a single Snakefile 
and split up the rules into seperate files that are 
included in the Snakefile.

## Provide instructions for pipeline users

Add instructions for installing and
running the pipeline to the `README.md` file.

## Specify the container image for each rule

For each rule to be executed in a container,
add a `container:` attribute to the rule
along with the name of the `.sif` image file.

## Run snakemake with apptainer

```
source config.env
mkdir -p ${docsdir} ${resultsdir} ${datadir}
snakemake \
    --use-apptainer \
    --apptainer-args "--fakeroot -B ${datadir} -B ${resultsdir} -B ${docsdir} -B $(pwd)"
```

## Run snakemake with apptainer *using a script*

Running snakemake could be simplified by moving some of the command-line
information to `config.env`
and creating a `run-pipeline.sh` script, i.e.

Add the following to `config.env`.

```
SNAKEMAKE_ARGS=(--use-apptainer --apptainer-args "--fakeroot -B ${datadir} -B ${resultsdir} -B ${docsdir} -B $(pwd)")
```

## Create `run-pipeline.sh`

```
#!/bin/bash

source config.env

mkdir -p ${datadir} ${resultsdir} ${docsdir}

set -x ## print all commands as they are executed
snakemake "${SNAKEMAKE_ARGS[@]}"
set +x
```

## Run snakemake using `run-pipeline.sh`

```
bash run-pipeline.sh 
```
