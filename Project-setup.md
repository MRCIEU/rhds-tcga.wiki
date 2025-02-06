Goal: https://github.com/MRCIEU/rhds-tcga/tree/t2

1. Create a `config-template.env` file that will be added to GitHub so that people can see the how to setup the `config.env`
2. Create a `config.env` file by copying `config-template.env`
3. Add `config.env` to the `.gitignore` file to avoid accidentally adding it to github.
4. Set the paths in the `config.env`
5. Add instructions in the `README.md` on how to setup the `config.env` file
6. Move scripts to a `scripts/` folder inside the github repository
7. Update `scripts/download-data.sh` to use the appropriate data directory in `config.env`
8. Update `scripts/download-pan-cancer-clinical.r` to use the appropriate data directory in `config.env`
9. Use these scripts to download the data to the data directory.