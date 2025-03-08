Goal: https://github.com/MRCIEU/rhds-tcga/tree/t5

In this session we will:

1. Migrate the `scripts/analysis.r` file to a quarto document `scripts/analysis.qmd`
2. Render your files to `html` documents in a new folder `docs/`
3. Modify `README.md` to reflect these changes   
4. Push all changes and new files to GitHub
5. Enable your GitHub repository to serve the html documents in the `docs/` folder

Optional: Migrate the `scripts/clean-clinical.r` file to quarto document `scripts/clean-clinical.qmd`

## Adding HTML features to your analysis document

Try creating a chunk like this:

```r
#| label: tbl-summary

# Summary table
t1 <- tbl_summary(select(data, 
                         c(female, 
                           histology, 
                           age.at.diagnosis,
                           ethnicity,
                           race,
                           stage,
                           tumor.or.normal)), 
                  missing = "no",
                  label = list(
                    female = "Female",
                    histology = "Histology",
                    age.at.diagnosis = "Age at diagnosis",
                    ethnicity = "Ethnicity",
                    race = "Race",
                    stage = "Stage"), 
                  by = tumor.or.normal) |> 
  modify_caption("**Table 1: Cohort Characteristics**") |>
  bold_labels() |>
  as_gt() |>
  gt::cols_width(
    label ~ gt::px(250),    # Set first column to 250px
    everything() ~ gt::px(150))  # Set other columns to 150px

t1
```

