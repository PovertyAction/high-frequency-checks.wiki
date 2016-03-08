This exercise is intended to familiarize you with the `high-frequency-check` templates. All files (except for installations) are located [here](https://github.com/PovertyAction/high-frequency-checks/tree/master/exercise) in the `exercise` folder in the root directory.

# Installation
In order to complete the exercise you will need to have Stata 13.0 or higher. You will also need to have the `ipacheck.pkg` package installed (for help see the [installation](Home#installation) page) and both `readreplace` and `cfout`.

# The Data 
We will be working with the `survey_data.dta` data set. This data is adapted from a baseline survey in Zambia. The data were collected using SurveyCTO and imported to Stata using `odkmeta`. All PII have been removed and the gps points have been anonymized. Open the data set in Stata and take a moment to familiarize yourself with the variables. 

# Instructions

### Section 1: Template Overview

1. Open Stata and navigate to the **high-frequency-checks** folder. You can use the `cd` command, e.g.

    ```Stata
    cd "C:/your/directory/path/here/high-frequency-checks"
    ```

2. Now that we're in the proper directory. Let's take a look at the files in the template. You can either use the file browser or simply type `ls` in the command window. Note the following files:
    - `hfc_inputs.xlsx` - this is the input file 
    - `hfc_replacements.xlsx`
    - `hfc_outputs.xlsx`
    - `hfc_enumerators.xlsx`
    - `master_check.do`

