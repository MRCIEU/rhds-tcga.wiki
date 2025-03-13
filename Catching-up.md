To get your github repo ready to run the Dynamic documents session we will

1. Clone an example github repo to a new location on bc4
2. Get relevant results files
3. Replace your github repo (on github) with the new version
4. Install the packages and setup a config file
5. Check that it runs

First get your github URL, e.g. this is how to find it:

![image](https://github.com/user-attachments/assets/6f250320-8ffe-410c-83b4-2e61d950168c)

Create a variable like this - copying in your github URL:

```
export MY_GITHUB_URL="YOUR GITHUB URL"
```

Then run this:

```
wget -O ~/rhds_reset.sh https://raw.githubusercontent.com/MRCIEU/rhds-tcga/refs/heads/raw/rhds_reset.sh
bash ~/rhds_reset.sh
```

This creates a new repo here:

```
~/rhds_template
```

You can delete your old one and rename this one to be `rhds` if you like e.g.

```
rm -rf /path/to/your/rhds
mv ~/rhds_template rhds
```
