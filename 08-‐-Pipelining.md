Goal: https://github.com/MRCIEU/rhds-tcga/tree/t8

In this session, we will create a snakemake pipeline:

1. to run *without* containers

2. to run *with* containers

3. to run *with* containers and executed *using a script*

## 1. A pipeline *without* containers

### Create `config.env`

Ensure that you have `config.env` file in the base directory (created in an earlier practical session).

### Ensure that mamba activated

### Create a mamba environment for the pipeline

We will need Python installed to install and run snakemake.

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
mamba install conda-forge::r-base=4.4.1
```

Start R and install R packages using the
renv lock file `renv.lock` (created in an earlier practical session).

```R
renv::restore()
```

### Create a `Snakefile`

Add a `Snakefile` to the base directory of the repository that will
run all analysis steps as described in the lecture. 

You may choose to put all the rules in a single Snakefile 
and split up the rules into seperate files that are 
included in the Snakefile.

### Provide instructions for pipeline users

Add instructions for installing and
running the pipeline to the `README.md` file.

### Run the pipeline

```
snakemake
```

## 2. A pipeline *with* containers

Telling snakemake to use containers to execute rules
can be done in two steps:

### 1. Specify the container image for each rule

For each rule to be executed in a container,
add a `container:` attribute to the rule
along with the name of the `.sif` image file.

> If for some reason you no longer have the container image 
> created in the previous session, 
> it can be downloaded:

```
wget https://zenodo.org/records/15011337/files/rhds-tcga-r.sif?download=1
```

### 2. Tell snakemake to use apptainer and provide directory mounting info

```
source config.env
mkdir -p ${docsdir} ${resultsdir} ${datadir}
snakemake \
    --use-apptainer \
    --apptainer-args "--fakeroot --cwd /pipeline -B scripts:/pipeline/scripts -B config.env:/pipeline/config.env -B ${datadir} -B ${resultsdir} -B ${docsdir}"
```

## 3. A pipeline *with* containers executed *using a script*

Running snakemake could be simplified by moving some of the command-line
information to `config.env`
and creating a `run-pipeline.sh` script, i.e.

### Add the following to `config.env`.

```
SNAKEMAKE_ARGS=(--use-apptainer --apptainer-args "--fakeroot --cwd /pipeline  -B scripts:/pipeline/scripts -B config.env:/pipeline/config.env  -B ${datadir} -B ${resultsdir} -B ${docsdir}")
```

### Create `run-pipeline.sh`

```
#!/bin/bash

source config.env

mkdir -p ${datadir} ${resultsdir} ${docsdir}

set -x ## print all commands as they are executed
snakemake "${SNAKEMAKE_ARGS[@]}"
set +x
```

### Run snakemake using `run-pipeline.sh`

```
bash run-pipeline.sh 
```
