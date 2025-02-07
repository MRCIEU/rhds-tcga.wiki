Goal: https://github.com/MRCIEU/rhds-tcga/tree/t2

1. Split up the large R script into multiple smaller scripts that each perform a distinct task in the pipeline
2. Create a `config-template.env` file that will be added to GitHub so that people can see the how to setup the `config.env`
3. Create a `config.env` file by copying `config-template.env`
4. Add `config.env` to the `.gitignore` file to avoid accidentally adding it to github.
5. Set the paths in the `config.env`
6. Add instructions in the `README.md` on how to setup the `config.env` file
7. Move scripts to a `scripts/` folder inside the github repository
8. Update `scripts/download-data.sh` to use the appropriate data directory in `config.env`
9. Update `scripts/download-pan-cancer-clinical.r` to use the appropriate data directory in `config.env`
10. Use these scripts to download the data to the data directory.