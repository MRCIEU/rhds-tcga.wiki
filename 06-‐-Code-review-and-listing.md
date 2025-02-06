Goal: https://github.com/MRCIEU/rhds-tcga/tree/t6

1. Perform code review
2. Make changes
3. Commit code
4. Lint your code to ensure consistent readability and styling. 
    - Install the `lintr` package
    - Run `lintr::use_lintr()`. This will create a `.lintr` file in the root directory, which you can add/commit to github.
    - Run `lintr::lint_dir()`. This will show a list of suggested changes.
5. Automatically update your code to consistent styling
    - Install the `styler` package
    - Run `styler::style_dir("scripts")
    - Run `styler::style_dir("docs")
    - Check the changes to the files and commit them
