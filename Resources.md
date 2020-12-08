# Renaming Text Audit Variable Names

The ipachecktextaudit command combines all text audit .csv files from your SurveyCTO media output and creates summary statistics on question and group durations. However, this command adds a prefix to all variable names while it is creating its output. This can cause a problem if your variable names are 30 characters or more, since Stata only allows variable names up to 32 characters. Even if you change the variable name in your dataset, every text audit .csv file still contains the old variable name, and ipachecktextaudit won't run. 

One way to solve this problem is to replace all instances of a long variable name with a short variable name in all text audit .csv files. You can use the code snippet below to do so:

```
loc surveydta ""                                 //replace with name of survey dataset
loc ta_variable                                  //replace with name of text audit variable
loc ta_location ""                               //location of media files (don't include media/ if already in text audit variable name)
loc oldvars longvariablename1 longvariablename2  //replace with old variable names
loc newvars newname1 newname2                    //replace with new variable names: these should match the order of old variables

use "`surveydta'", clear

loc ta_filenames 

* Create local list of all filenames from text audit variable
forval i = 1/`=_N'{
	loc ta_filenames `ta_filenames' `=`ta_variable'[`i']'
}

* Loop through all files
forval i = 1/`:word count `ta_filenames'' {
	
	loc tafile `:word `i' of `ta_filenames'' //stores filename
	import delim "`ta_location'/`tafile'", clear //import text audit file
	
	* Loop through all variables that need to be renamed and replace variable name
	forval j = 1/`:word count `oldvars'' {
		replace fieldname = subinstr(fieldname, "`: word `j' of `oldvars''", "`: word `j' of `newvars''", 1)
		dis "replaced `: word `j' of `oldvars'' with `: word `j' of `newvars'' in `tafile'"

	}
	export delim "`ta_location'/`tafile'", replace
}

use "`surveydta'", clear 
```
