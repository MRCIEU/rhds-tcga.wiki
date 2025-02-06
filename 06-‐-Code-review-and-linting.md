Goal: https://github.com/MRCIEU/rhds-tcga/tree/t6

1. Perform code review
2. Create a branch for to make changes in response to the code review. Ideally create this branch from the relevant Github Issue page.
3. Make the changes, push the branch to GitHub
4. Use GitHub to make a Pull request to merge the branch to the `main` branch.
4. Lint your code to ensure consistent readability and styling. 
    - Install the `lintr` package
    - Run `lintr::use_lintr()`. This will create a `.lintr` file in the root directory, which you can add/commit to github.
    - Run `lintr::lint_dir()`. This will show a list of suggested changes.
5. Automatically update your code to consistent styling
    - Create a new branch for these changes
    - Install the `styler` package
    - Run `styler::style_dir("scripts")`
    - Run `styler::style_dir("docs")`
    - Check the changes to the files and commit them in the new branch. Push the branch to Github
    - In Github make a Pull request to merge the branch to the `main` branch.
