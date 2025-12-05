If things go wrong and you want to get to a clean repository state on your computer and on GitHub, there is a reset script here: https://gist.github.com/explodecomputer/aac46b07170a10a4559c73f5a2266d85

1. First create an empty github repository (or you can overwrite your existing one).
2. Obtain the SSH address for your github repo (e.g. git@github.com:<USERNAME>/<REPONAME>.git)
3. Download the script

```bash
curl -sL https://gist.githubusercontent.com/explodecomputer/aac46b07170a10a4559c73f5a2266d85/raw/e4029fe2d098776d68876a2c2e8c012626259ac4/reset_rhds.sh > reset_rhds.sh
```

4. Run `reset_rhds.sh git@github.com:<USERNAME>/<REPONAME>.git` (obviously use your actual repository URL)


This script does the following:



This will

1. Create the data directories in the $WORK directory
2. Download the data (it will overwrite the existing raw downloaded data)
3. Create a new code directory at `~/rhds_template` (it will replace this directory if it exists)
4. Download the code and renv.lock files
5. Push to your github repo (it will overwrite anything there at the moment)
6. Create a config file
7. Install R packages through renv


