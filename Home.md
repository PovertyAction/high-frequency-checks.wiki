[<div align="center" name="logo" style="position:absolute;top:0;right:0;margin:20px 20px 0 0"><img src="https://github.com/PovertyAction/high-frequency-checks/blob/master/images/IPA-Africa-CMYK.png" height="150" style="background-color:transparent" ></div>](https://www.poverty-action.org/)

Welcome to the **Data Management System (DMS)** wiki! These Stata templates are designed and maintained by the **Global Research & Data Support (GRDS)** team at [Innovations for Poverty Action (IPA)](https://www.poverty-action.org/). They are designed for population-based survey research and randomized impact evaluations and are intended as Data Quality Assurance tools during data collection. 

## Resources 
- [[Background]] 
- [[Exercise]] 
- [[FAQs]] 
- [[Release Notes]] 

----
Jump to: [Software Requirements](#software-requirements) - [Installation](#installation) - [Getting Started](#getting-started) - [Contributing](#contributing)

## Software Requirements

The current version of **Data Management System (DMS)** templates (version 4.0) is only available for Stata 17.0 or later. Therefore, the user *must have **Stata 17.0 or later*** installed on their machine prior to running the **DMS** templates. IPA employees with older versions of Stata *should contact IT* for access to a newer version.

## Installation

The **DMS** templates rely on a series of user-written Stata commands. These commands have been compiled in a single Stata package (`ipacheck`) for convenience. To install, open Stata and enter the following code:

```Stata
* install ipacheck
net install ipacheck, from("https://raw.githubusercontent.com/PovertyAction/high-frequency-checks/master") replace
ipacheck update

* after initial installation, ipacheck can be updated at any time via
ipacheck update
```

## Getting Started

- [ado](https://github.com/PovertyAction/high-frequency-checks/tree/master/ado) - this folder contains Stata commands source code
- [data](https://github.com/PovertyAction/high-frequency-checks/tree/master/data) - this folder contains sample datasets
- [do](https://github.com/PovertyAction/high-frequency-checks/tree/master/do) - this folder contains Stata do-file samples
- [excel](https://github.com/PovertyAction/high-frequency-checks/tree/master/excel) - this folder contains `excel` forms and examples
- [images](https://github.com/PovertyAction/high-frequency-checks/tree/master/images) - this folder image files used in wiki
- [mlib](https://github.com/PovertyAction/high-frequency-checks/tree/master/mlib) - this folder contains stata do-file for creating mata library
- [sthlp](https://github.com/PovertyAction/high-frequency-checks/tree/master/sthlp) - this folder contains `stata help` files

## Contributing
If you'd like to contribute to developing the **high-frequency-checks** repository, contact researchsupport@poverty-action.org to obtain the proper privileges. 

To clone the repository to your local directory, open a terminal window and enter the following: 
```
git clone https://github.com/PovertyAction/high-frequency-checks.git
```
**Note:** you must have the [git](https://git-scm.com/downloads) version control system software installed on your machine.

To begin development you must first checkout your own branch of the repository. A branch is a separate instance of the code source that you can edit without affecting the master. To learn more about branching see [here](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell). To checkout a branch type the following in the terminal from the **DMS** directory.

```
git checkout -b yourbranchname
```

It helps to use an expressive branch name so people will understand what changes you are working on. For instance, if the purpose of the development is to fix issue #5 you might name your branch `fix5`.
