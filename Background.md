A **high-frequency check** is a check of some element of the data collection process, completed on a regular basis as new data comes in. At IPA/J-PAL, high-frequency checks are typically implemented in Stata, after the data flow1 is complete. High-frequency checks can provide information about any of the following elements of data collection: 
  - The quality of the data 
  - Enumerator performance 
  - The DDC survey program (are there programming errors?) 
  - The data flow (are there systemic flaws?) 

Given how much information they can provide about the quality of the data collection, high-frequency checks are one of the major benefits of DDC. It’s hard to overstate how important these
checks are. High-frequency checks are different from DDC logic checks,2 which are programmed into the DDC survey program and not in Stata. Typically, high-frequency checks are checks that can’t be
implemented in a DDC program. For instance, while DDC logic checks are restrictions on a field or the relationship between fields within a survey, high-frequency checks often check trends across surveys. 

### Daily logic checks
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

### Enumerator checks (dashboard)
 1. Check the percentage of “don’t know” and “refusal” values for each variable by enumerator
 2. Check the percentage giving each answer for key filter questions by enumerator
 3. Check the percentage of survey refusals by enumerator
 4. Check the number of surveys per day by enumerator
 5. Check average interview duration by enumerator
 6. Check the duration of consent by enumerator
 7. Check the duration of other (anthropometrics, games, etc)

### Research checks (dashboard)
 1. Survey progress towards recruitment goals.
 2. Summary of key research variables.
 3. Two way summaries of survey variables by demographic/geographic characteristics.
 4. Refusal/not found rates by treatment status.
 5. Maps/GIS


# Research
