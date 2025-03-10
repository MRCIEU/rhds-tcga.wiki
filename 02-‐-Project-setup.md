Goal: https://github.com/MRCIEU/rhds-tcga/tree/t2

In this session we will

* Describe the download task 
* Define required project paths 
* Specify local project paths
* Isolate scripts in dedicated directory
* Perform data download 

# Describe the download task 

So far our project has two main scripts, `download-data.sh` and `download-pan-cancer-clinical.r`, each of which functions to download specific remote data resources to a local machine.

## `download-data.sh`

The `download-data.sh` files downloads publicly available data from The Cancer Genome Atlas (TCGA) project from individuals with head and Neck squamous cell carcinoma (HNSC).

   Available TCGA data collection on HNSC is well summarized here:
   https://gdac.broadinstitute.org/runs/stddata__2016_01_28/samples_report/HNSC.html


Specifically, we're accessing clinical, DNA methyaltion, and protein abundance files selected from a list of available files available on the GDAC website:
http://gdac.broadinstitute.org/runs/stddata__2016_01_28/data/HNSC/20160128

The files that we'll be downloading have been listed in `files.csv` in this directory.

## `download-pan-cancer-clinical.r`

Additional clinical outcome data for TCGA has been cleaned up as part of the
PanCancer Atlas project
(https://gdc.cancer.gov/about-data/publications/pancanatlas), as described in:

> Liu J, Lichtenberg T, Hoadley KA, et al. An Integrated TCGA Pan-Cancer
> Clinical Data Resource to Drive High-Quality Survival Outcome
> Analytics. Cell. 2018;173(2):400-416.e11. doi:10.1016/j.cell.2018.02.052

The study authors caution against using overall survival as an outcome in this dataset
because the follow-up isn't long enough. They recommend using progression-free interval (PFI) or
disease-free interval (DFI).

PFI and DFI are available in Supplementary Table 1
(https://api.gdc.cancer.gov/data/1b5f413e-a8d1-4d10-92eb-7c4ae739ed81).

`download-pan-cancer-clinical.r` downloads Supplementary Table 1.  

# Define required project paths

To keep the data we download seperate from our scripts, we'll make a dedicated `data` directory. While we're at it, let's also plan to make a seperate `results` directory for any outputs we generate. 

Let's start by identifying these project-specific folders in a `config` template file that will tell users which directories need to be specific in order run the project. We'll refer to this as the `config-template.env` file:

```
code config-template.env
```

Since we know we'll need dedicated directories for data and results, we'll define these here but leave pseudo-paths as placeholders so that users will know that they need to replace these paths when working on their specific local environment:

```
datadir=/PATH/TO/DATA/DIR
resultsdir=/PATH/TO/RESULTS/DIR
```

# Specify local project paths

2. Create a `config.env` file by copying `config-template.env`
3. Add `config.env` to the `.gitignore` file to avoid accidentally adding it to github
4. Set the paths in the `config.env`
5. Add instructions in the `README.md` on how to setup the `config.env` file

# Isolate scripts in dedicated directory

6. Create a `scripts/` folder inside the github repository and move all scripts and `files.csv` to that folder
8. Update `scripts/download-data.sh` to retrieve the data directory from `config.env`

   <mark>Command fails with: scripts/download-data.sh: line 39: example/data/md5sums.txt: No such file or directory</mark>

9. Update `scripts/download-pan-cancer-clincal.r` to retrieve the data directory from `config.env`

# Perform data download

10. Use these scripts to download the data to the data directory
11. Correct any errors
12. Push all changes to the GitHub repository