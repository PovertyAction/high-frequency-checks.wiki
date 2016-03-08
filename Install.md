The **high-frequency-check** templates rely on a series of user-written Stata commands. For convenience, these commands have been wrapped up in a single Stata package located in the `ado` folder. To install, open Stata and enter one of the following:

```Stata
/* option #1 - command line install */
net install ipacheck, all replace from("C:/directory/to/ado/")

/* option #2 - GUI */
net from "C:/directory/to/ado/"
```
