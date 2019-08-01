## Overview
This page will cover the steps for editing and installing the package on your personal computer. Please see the wiki about using github if you have any questions about uploading changes to github. Also, please refer to any of the R guides ([such as Hadley Wickham's](https://cran.r-project.org/web/packages/roxygen2/vignettes/roxygen2.html)) if you want more details about initiating packages of your own. Even if you never intend to publish a package on CRAN, making a personal package can still be a pretty useful for storing your favorite personal functions.

## What you will need
* R
* The roxygen2 package
* The devtools package

## How to install the package
To install, one must run both of the following lines:

    Sys.setenv(R_REMOTES_NO_ERRORS_FROM_WARNINGS = TRUE)
    devtools::install_github("BrianAronson/docshop")

Usually, the Sys.setenv function is not necessary, but due to this package's many dependencies, when installing the package, R will likely throw warnings that some of the functions were developed for different versions of R, and these warnings will be converted to errors that prevent installation.


## How to edit a function
First, clone the package onto your desktop. You can either do this with gitbash, gitgui, or the green "Clone or download" button on the top right of the webinterface. Afterwards, go into the "R" directory of the docshop package and find the function that you want to edit. The text at the top of the package is just documentation. The meat of the function is in the "function" section of the page. Most of these functions are woefully under-documented. For reference on how to document a function, use s3write_fst.R as an example. Maybe even copy, paste, and edit from there. A basic description of the most important parts of the syntax for our purposes:
* The first line is the title of the function. This should be descriptive.
* @description includes a more detailed description of the function. A quick tip is to not introduce functions with statements like "this function does..." We already know this is a function.
* @param describes each parameter that is editable in the function statement. Be careful not to misspell a parameter's name, because this will prevent you from successfully installing the package.
* @examples illustrates an example of the function.

## What to do when done editing the R file
### Oxygenize
The R file contains a lot of useful information, but the package will not work if there is not a matching .Rd file in the docshop/man folder (with details about the function's documentation) and a mention of the functions in docshop/NAMESPACE. Luckily these can be created/updated with one simple function: 

    roxygen2::roxygenize()

The only input needed for this function is the package working directory. So if I saved docshop to my desktop, the syntax would be:

    roxygen2::roxygenize("C:/Users/briarons/Desktop/docshop")

### Install the edited package
Before pushing the file to github, check that you can successfully install the package following the edits you made. This needs to be done with the devtools function. Setting a package path within the devtools function is often a pain, so I usually combine it with the setwd function. For example:

    setwd("C:/Users/briarons/Desktop/docshop")
    devtools::install("docshop")

### Push to github
Please create a new branch with a pull request when updating the package. This is easy to forget to do, so no worries if you make a mistake.

## Testing the new package
For testing branched versions of the package, try using the githubinstall package. For example, gh_install_packages("docshop", ref = "brianedits")