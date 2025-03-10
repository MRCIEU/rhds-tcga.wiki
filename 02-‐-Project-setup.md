Goal: https://github.com/MRCIEU/rhds-tcga/tree/t2

In this session we will

* Define required project paths 
* Specify local project paths
* Isolate scripts in dedicated directory
* Perform data download 

# Define required project paths

1. Create a `config-template.env` file that will be added to GitHub so that people can see the how to setup the `config.env`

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