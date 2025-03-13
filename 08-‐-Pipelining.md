Goal: https://github.com/MRCIEU/rhds-tcga/tree/t8

In this session, we will create a snakemake pipeline.
Although the pipeline could be run without containers,
to simplify things we will focus on running it within containers.

## Create `config.env`

Ensure that you have `config.env` file in the base directory 
formatted like this:

```
datadir="PATH/TO/DATA"
resultsdir="PATH/TO/RESULTS"
docsdir="PATH/TO/DOCS"

snakemake_args=(--use-apptainer --apptainer-args "--fakeroot -B ${datadir} -B ${resultsdir} -B ${docsdir} -B $(pwd)")
```

## Load modules required for snakemake and apptainer

```
module load languages/python/3.12.3
module load apptainer/1.3.6
```

If they hadn't been available, they could have been installed
using conda/mamba:

```
mamba create --name "rhds-tcga" python=3.12.8
mamba activate rhds-tcga
mamba install conda-forge::apptainer=1.3.6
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

## Specify the container image for each rule

For each rule to be executed in a container,
add a `container:` attribute to the rule
along with the name of the `.sif` image file.

You can use the same image file as in the previous session on containers.

Alternatively, it can be recreated:

```
apptainer build rhds-tcga-r.sif rhds-tcga-r.def
```

Alternatively, it can also be downloaded:

```
wget https://zenodo.org/records/15017363/files/rhds-tcga-r.sif?download=1 -O rhds-tcga-r.sif
```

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
snakemake "${snakemake_args[@]}"
set +x
```

## Run snakemake using `run-pipeline.sh`

```
bash run-pipeline.sh 
```

## Provide instructions for pipeline users

Add instructions for installing and
running the pipeline to the `readme.md` file.
