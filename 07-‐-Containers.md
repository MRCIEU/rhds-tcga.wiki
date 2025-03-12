Goal: https://github.com/MRCIEU/rhds-tcga/tree/t7

In this session, we will:

1. Define a container image for running scripts
2. Create the container image according the definition
3. Provide instructions for running scripts within containers
4. Regenerate outputs by following these instructions

## 1. Define a container image 

Create an image definition file `rhds-tcga-r.def` and add it to your respository, e.g.

```
Bootstrap: docker
From: rocker/r-ver:4.4.1

%files
    renv.lock /pipeline/renv.lock

%post    
    # install curl 
    apt-get update && \
    apt-get install -y libcurl4-openssl-dev curl

    # install quarto
    QUARTO_VERSION=1.6.42
    QUARTO_URL=https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_VERSION}/quarto-${QUARTO_VERSION}-linux-amd64.deb
    curl -o quarto-linux-amd64.deb -L ${QUARTO_URL} && \
    DEBIAN_FRONTEND=noninteractive apt-get install -f -y ./quarto-linux-amd64.deb && \
    rm quarto-linux-amd64.deb

    # install renv
    cd /pipeline
    R -e "install.packages('renv', repos = c(CRAN = 'https://cloud.r-project.org'))"
    export RENV_PATHS_ROOT=${RENV_CACHE:-"renv-cache"}
    R --quiet -e 'renv::init()'
    R --quiet -e 'renv::restore()'

    touch /pipeline/.here ## for the here R package
    
%environment
    export LC_ALL=C

%runscript
    echo "Arguments received: $*"
    cd /pipeline
    exec "$@"
    
%help
    Runs R scripts in the rhds-tcga analysis.
```

This definition file creates an apptainer image with:

* R v4.4.1 pre-installed (in the original docker image 'rocker/r-ver:4.4.1')
* your `renv.lock` file mapped to `/pipeline/renv.lock` in the container
* renv installed along with all R packages in `renv.lock`
* the 'runscript' option defined to run user-specified commands (see how it is used below)

## 2. Create the container image

In the same directory as your `renv.lock` file, load apptainer and create the container image 

```
module load apptainer/1.3.6
apptainer build rhds-tcga-r.sif rhds-tcga-r.def
```

If apptainer wasn't already installed, it could be installed using mamba/conda, e.g. 
`mamba install conda-forge::apptainer=1.3.6`.

> **Note**: the build may fail on systems with stringent security. 
> This appears to be the case for bc4 and bluepebble.
> Consequently, we built the container on another server 
> and have made it available for download:

```
wget https://zenodo.org/records/15011337/files/rhds-tcga-r.sif?download=1 -O rhds-tcga-r.sif
```

## 3. Provide instructions for running scripts within containers

Revise `README.md` to include instructions for running scripts using the container,
   e.g. run the following to predict proteins within the container.

```
source config.env
mkdir -p ${datadir} ${resultsdir} ${docsdir}
apptainer run \
    --fakeroot \
    -B scripts:/pipeline/scripts \
    -B config.env:/pipeline/config.env \
    -B ${datadir} -B ${resultsdir} -B ${docsdir} \
    rhds-tcga-r.sif \
    quarto render scripts/analysis.qmd
```

> **Note:** on some systems `--fakeroot` may generate an
> error. The error message would say something like
> "FATAL:   --fakeroot used without sandbox image or user namespaces".
> This can be resolved by omitting the `--fakeroot` option.

## 4. Regenerate outputs by following these instructions

Once outputs have been regenerated successfully, 
*don't forget to push the new file `rhds-tcga-r.def` and `README.md` to GitHub.*
