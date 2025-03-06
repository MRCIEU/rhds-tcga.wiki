Goal: https://github.com/MRCIEU/rhds-tcga/tree/t1

In this session we will

- Setup SSH authentication for our GitHub accounts
- Create a new GitHub repository
- Clone the repository in our scratch space on bluecrystal4
- Add files to the repository
- Modify files in the repository
- Create a .gitignore file to avoid accidentally including data in our repository
- Add a LICENSE to our repository

## Setting up SSH authentication

Make sure you have your **public** key available e.g. `<keyname>.pub`. It will look a bit like this: 

```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC7VkNqI32eopUYDWZVx/mux20LK9KTluJyVUxxDZWHq4H7qVs1t16Ds2uRyK+SY1uDvhSg7dZEAHuT+z4NjyLJBZGelgOieYwO2htShtKBXicjh54YtAjA+kV2tWechdIsD5S3lus9GwN/yxEbNKD1meRotjZctLkGOUItYWrEMigfyO5tYi77RglNZRf8l9fm08ELNFRQt6CmJA3mFdAkCbtRztWVctSHwKEUVepLgFlkTtHnuD4Y/E9nSQCGvcGV/t7AhMRoSuiBlmFiLMyf7dh+vRf+S5vyJ9zbEqkuVtGMk9uofaMz3s79POKF67wYOSk1iwLrxE58ncCa/D8p g.hemani@uq.edu.au
```

In the 'Settings' section of your GitHub account, go to 'SSH and GPG keys', and add your public key.

To test that you are able to authenticate from bluecrystal4, type this command:

```
ssh -T git@github.com
```

This performs a 'test' ssh login to github using your ssh keys. Note that in the previous session we should have set up agent forwarding so that your **private** key (which acts a bit like a password) is being used in the background to authenticate any ssh activities.

If the command works you will see something like:

```
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

## Creating a github repository for your project

1. On https://github.com/ click 'New'
2. Give it a name e.g `rhds`
3. Give it a Description
 e.g. "Example project from the Reproducible Health Data Science course"
4. Make it `Public`
5. There are some options for how to initialize it but we’ll come back to those later, for now leave blank and click "Create repository"


## Cloning the repository on bluecrystal4

We are going to clone the repository on bluecrystal4. This is where we'll be developing and running our code. It's likely that you will eventually have many projects, each with its own github repository. One idea for how to organise this is to create a folder in your scratch space to host project repositories e.g.

```
mkdir -p `/mnt/storage/scratch/<bc4 username>/repo`
```

For convenience, you may wish to make a symbolic link in your home directory to this folder e.g.

```
ln -s /mnt/storage/scratch/<bc4 username>/repo repo
```

Now let's setup the new repository in the `repo` directory:

```
mkdir repo/rhds
cd repo/rhds
```

Now, let's get the code suggested by GitHub to turn our new directory into a git directory that is tracked by GitHub:

```
echo "# rhds" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:<github username>/rhds.git
git push -u origin main
```

Line by line:

- `echo "# rhds" >> README.md` - this is creating a new `README.md` file. It will be the first file that is tracked in the repository
- `git init` - This creates a `.git/` directory in the `repo/rhds` directory. This is what defines it as a git project. Avoid doing anything to the `.git/` directory directly! It is managed by `git` commands
- `git add README.md` - this **stages** the untracked `README.md` file
- `git commit -m "first commit"` - this creates the first commit / snapshot / timepoint in the project's timeline
- `git branch -M main` - this names the branch that we're in to be called the `main` branch. This only needs to be done at initialisation.
- `git remote add origin git@github.com:<github username>/rhds.git` - Here we tell the git repository where its online GitHub synchronisation location is
- `git push -u origin main` - Now we push the commit that we just created to GitHub. Next time you push a commit you won't need to specify the branch, i.e. just `git push` will do.






1. Create a github repository for your project
2. Add your scripts to the github repository
3. Add a `README.md` to explain about the repo and how to run the analysis
4. Add a `.gitignore` to avoid accidentally adding `*tar.gz` or `*xlsx` files