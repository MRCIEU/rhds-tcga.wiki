Goal: https://github.com/MRCIEU/rhds-tcga/tree/t5

In this session we will:

1. Migrate the `scripts/analysis.r` file to a quarto document `scripts/analysis.qmd`
2. Render your file to a `html` document in a new folder `docs/`
3. Modify `README.md` to reflect these changes   
4. Push all changes and new files to GitHub
5. Enable your GitHub repository to serve the html documents in the `docs/` folder

Optional: Migrate the `scripts/clean-clinical.r` file to quarto document `scripts/clean-clinical.qmd`

## Using Quarto with VS Code on BC4
**Working in a VS Code window connected to the BC4 remote server:**

**1. Install the Quarto VS Code extension:**
- Navigate to the "Extensions" bar on the left, search for "Quarto" and click install

**2. Install the Quarto command line client with your user space on BC4**\
We are using the instructions here: <https://docs.posit.co/resources/install-quarto.html> (but without need for `sudo` permissions)
- Using the terminal, navigate to a local directory you are happy to install software into, e.g. `/user/home/<username>/Software`
- Run the following (substituting your username):
```
export QUARTO_VERSION="1.6.42"
export SOFTWARE_DIR="/user/home/<username>/Software"

mkdir -p ${SOFTWARE_DIR}/quarto/${QUARTO_VERSION}

curl -o quarto.tar.gz -L \
    "https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_VERSION}/quarto-${QUARTO_VERSION}-linux-amd64.tar.gz"

tar -zxvf quarto.tar.gz \
    -C "${SOFTWARE_DIR}/quarto/${QUARTO_VERSION}" \
    --strip-components=1

rm quarto.tar.gz

# Check the install
${SOFTWARE_DIR}/quarto/"${QUARTO_VERSION}"/bin/quarto check

# Create symlink to somewhere your PATH can access
ln -s ${SOFTWARE_DIR}/quarto/${QUARTO_VERSION}/bin/quarto ${SOFTWARE_DIR}/local/bin/quarto
```

## Creating a new `.qmd` file

**Working from within your git repository on BC4:**

1. Open `scripts/analysis.r` from the file explorer panel on the left
2. Create a new .qmd document by navigating to the toolbar File > New File > Quarto Document (you can use the split editor button on the top right to view these two files side by side)
3. Add some document options to the YAML header, e.g.:
```
---
title: "Analysis of predicted protein levels in tumour samples"
author: <your name>
date: "`r format(Sys.time(), '%d %B %Y')`"
format: 
  html:
    toc: true
    toc-location: left
---
```
4. Migrate the library loading and file path setting steps into a "setup" chunk with option `include: false`:\
_Remember a chunk is defined by typing \```{r} [your code here] \```_
```r
#| label: setup
#| include: false

library(gtsummary)
library(gt)
library(cowplot)
library(ggrepel)
library(dplyr)
library(ggplot2)
library(here)
library(meffonym) 

# Read environment file
readRenviron(here("config.env"))

datadir <- Sys.getenv("datadir")
resultsdir <- Sys.getenv("resultsdir")
```





## Adding HTML features to your analysis document

Try creating a chunk like this:

```r
#| label: tbl-summary

# Summary table
t1 <- tbl_summary(select(data, 
                         c(female, 
                           histology, 
                           age.at.diagnosis,
                           ethnicity,
                           race,
                           stage,
                           tumor.or.normal)), 
                  missing = "no",
                  label = list(
                    female = "Female",
                    histology = "Histology",
                    age.at.diagnosis = "Age at diagnosis",
                    ethnicity = "Ethnicity",
                    race = "Race",
                    stage = "Stage"), 
                  by = tumor.or.normal) |> 
  modify_caption("**Table 1: Cohort Characteristics**") |>
  bold_labels() |>
  as_gt() |>
  gt::cols_width(
    label ~ gt::px(250),    # Set first column to 250px
    everything() ~ gt::px(150))  # Set other columns to 150px

t1
```

