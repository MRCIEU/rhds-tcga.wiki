Goal: https://github.com/MRCIEU/rhds-tcga/tree/t4

In this session we will

* Get a new raw script for analyzing our data
* Begin working: integrate the new code into our existing workflow
* Refactor the raw script into seperate scripts
* Document our updates

# Get a new raw script for analyzing our data

Like you did in the `01-‐-Version-control` session, we'll again be downloading a script from the blackboard site and adding it to our project.

On Blackboard you should be able to download the `code2.zip` file (Day 2 / Practical: so hard you will work). As before, download the file to your local computer, copy it over to bluecrystal4, and unzip it into your scripts directory.

Reminder, to transfer the zip file once it's downloaded to your machine, open a new local VSCode window and in the Terminal panel use the command line:

```
sftp bc4
put code2.zip
```

Now back on bc4, unzip the file and and then copy the output file, `run-analysis.r` to your scripts directory 

```
unzip ~/code2.zip
cd scripts
cp ~/run-analysis.r .
```

# Begin working: integrate the new code into our existing workflow

Now is the time to start putting several of the tools you've been learning into practice for yourself.

For the rest of this session you'll work to integrate this new analysis script into your project setup and refactor the shared script into sensible separate scripts.

To help you direct your efforts, we'll give you a rough itemized to do list:

1. Add the script to the GitHub repository so that you can track your progress making updates to the file later (and view/revert to previous versions if necessary)

2. Check the software requirements of the new analysis script. Update your software /install any additional necessary packages

3. One package that will be required is a GitHub package called 'meffonym'. Add this package (using `renv::install("perishky/meffonym")`) as it doesn't get installed automatically, then run `renv::snapshot()` to add it to the lock file

# The grind: refactor the raw script into separate scripts

4. Have a look through the `run-analysis.r` script and try to get an impression of the separate tasks it's preforming. Are there sections of the script performing distinct operations that might be better implemented in separate scripts? Have a go at refactoring this initial single script by splitting it into multiple scripts, where each dedicated to a single sensible task. 

5. For your newly refactored set of scripts, make sure that absolute paths aren't being used, e.g. use `config.env` 

6. But does it work?? (Cross your fingers and toes) and verify that the separate scripts reproduce the analyses correctly

# Document our updates

7. Describe the scripts in `README.md` and explain how to reproduce the analyses 
8. Push all changes to GitHub
