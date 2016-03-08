This exercise is intended to familiarize you with the `high-frequency-check` templates. All files (except for installations) are located [here](https://github.com/PovertyAction/high-frequency-checks/tree/master/exercise) in the `exercise` folder in the root directory.

# Installation
In order to complete the exercise you will need to have Stata 13.0 or higher. You will also need to have the `ipacheck.pkg` package installed (for help see the [installation](Home#installation) page) and both `readreplace` and `cfout`.

# Background
High frequency checks 

 1. Check that all interviews were completed
 2. Check that there are no duplicate observations
 3. Check that all surveys have consent
 4. Check that certain critical variables have no missing values
 5. Check that follow up record ids match original
 6. Check skip patterns and constraints
 7. Check that no variable has all missing values
 8. Check hard/soft constraints
 9. Check specify other vars for items that can be included
 10. Check that date values fall within survey range
 11. Check that there are no outliers for unconstrained vars

# The Data 
We will be working with the `survey_data.dta` data set. This data is adapted from a baseline survey in Zambia. The data were collected using SurveyCTO and imported to Stata using `odkmeta`. All PII have been removed and the gps points have been anonymized. Open the data set in Stata and take a moment to familiarize yourself with the variables. 

# Instructions

### Section 1: Template Overview

1. Open Stata and navigate to the **high-frequency-checks** folder. You can use the `cd` command, e.g.

    ```Stata
    cd "C:/your/directory/path/here/high-frequency-checks"
    ```

2. Now that we're in the proper directory. Let's take a look at the files in the template. You can either use the file browser or simply type `ls` in the command window. Note the following files:
    - **`hfc_inputs.xlsx`** - this is the input Excel file; inside you'll find a convenient form for configuring the HFC commands.
    - **`hfc_replacements.xlsx`** - the is the replacement Excel file; it is a running list of edits/corrections based on HFC outputs; these replacements can be automatically added to your workflow using `readreplace`.
    - **`hfc_outputs.xlsx`** - this is the output Excel file; all check violations will be listed here after running `master_check.do`.
    - **`hfc_enumerators.xlsx`** - this is the enumerator dashboard file; it contains summary survey statistics by enumerator and can be useful for field management/incentives.
    - **`master_check.do`** - this is the master do-file; it reads the inputs, makes any replacements, runs the HFC checks, outputs violations and produces the dashboard.

3. Open the `master_check.do` file:
    ```Stata
    doedit master_check.do
    ```

### Section 2: Configure the Inputs

1. Open the `hfc_inputs.xlsx` file in Excel. 
2. Open the `1. incomplete` sheet...
3. Open the `2. duplicates` sheet...
4. Open the `3. consent` sheet...
5. Open the `4. no miss` sheet...
6. Open the `5. follow up` sheet...
7. Open the `6. skip` sheet...
8. Open the `7. all miss` sheet...
9. Open the `8. constraints` sheet...
10. Open the `9. specify` sheet...
11. Open the `10. dates` sheet...
12. Open the `11. outliers` sheet...
13. Open the `enumdb` sheet...
14. Open the `researchdb` sheet...

### Section 3: Run the HFCs

### Section 4: Review the Output

### Section 5: Make Replacements

### Section 6: Re-run the HFCs

# Discussion