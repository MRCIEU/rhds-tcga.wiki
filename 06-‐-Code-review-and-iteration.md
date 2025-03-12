Goal: https://github.com/MRCIEU/rhds-tcga/tree/t6

This session is split into three parts, the final one optional:

1. Review the code written by another course participant and use Github Issues to suggest changes. 
2. Respond to each Github Issue by creating and then merging a branch
3. (Optional) Use linting to improve the readability and style of your coding (optional)

## 1. Code review

We shall now pair-up. You will each perform a code review of the other person's `rhds` repository. You may consider the following:

- Does the code run?
- Does the code do what it is supposed to do?
- Is the code as efficient as possible?
- Is the code well documented?
- Does the code contain sensitive information?

Use Github Issues to raise any points to be fixed / improved / discussed. 

In the next session we will learn how to integrate the Github Issues into our workflow of iteratively improving the project.

## 2. Iterating

1. Create a branch to make changes in response to the code review, ideally creating this branch from the relevant Github Issue page
2. Make the changes, push the branch to GitHub
3. Use GitHub to make a Pull request to merge the branch to the `main` branch

This pull request may seem a bit odd given that the repository belongs to you and only you!
This would make sense if the repository had multiple contributors. 
In this case, the pull request would be evaluated by 
one or more of these contributors and either approved and accepted or further iterated.

## (Optional) 3. Use linting to improve the readability and style of your coding

One important aspect of code review is to ensure readability. There now exist many pre-defined style guides for different programming languages. Linters are pieces of software that detect when your code deviates from the style guide. The `styler` package in R will actually edit your code to make it adhere to the style guide you select.

Create a branch called `linting`, run `styler` on the code below, check that it hasn't caused any issues, and then commit the changes and make a pull request to merge it into the main branch.

1. Lint your code to ensure consistent readability and styling: 
    - Install the `lintr` package
    - Run `lintr::use_lintr()`. This will create a `.lintr` file in the root directory, which you can add/commit to github.
    - Run `lintr::lint_dir()`. This will show a list of suggested changes.
2. Automatically update your code to consistent styling
    - Create a new branch for these changes
    - Install the `styler` package
    - Run `styler::style_dir("scripts")`
    - Run `styler::style_dir("docs")`
    - Check the changes to the files and commit them in the new branch. Push the branch to Github
    - In Github make a Pull request to merge the branch to the `main` branch.
