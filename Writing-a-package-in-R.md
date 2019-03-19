# Package skeleton

In RStudio, install the `devtools` package using `install.packages("devtools")`, then import it using `library(devtools)`. This package has recently gone through some changes so many guides on the internet are outdated (or at least deprecated).

Call `usethis::create_package(folder_address)` where `folder_address` is the address of your package project, including the name of your package as the last folder (for instance, `C:/My_R_libs/helloWorld`). This will construct a suitable file structure for you, and open a new window of RStudio with working directory set to the root of your project. R code goes in the "R" folder, and documentation goes in the "man" folder. The "DESCRIPTION" file contains some metadata and can be edited to be more accurate. The "NAMESPACE" file details which of our functions will be exposed to users of our package. `devtools` will handle the "NAMESPACE" file and "man" folder.

# Writing the code

The scripts in the "R" folder should each contain a single function, and the filename should be "[name of function].R". These files can see one another, so you can use a function defined in one file in any of the other files without explicitly importing them. For instance, you can have the script

    hello_world <- function(name)
    {
      print(paste0("Hello, ", name, ". Nice to meet you!"))
    }

and save that in the file "R/hello_world.R".

# Documentation

The `devtools` package lets you document each function in the function script itself, and it will construct the documentation files for you. With documentation our example now looks as follows:

    #' Prints a short message
    #'
    #' Takes an input name and wraps it in a small message that it prints
    #'
    #' @param str The input string
    #' @examples hello_world("Chad")
    #' @export
    
    hello_world <- function(name)
    {
      print(paste0("Hello, ", name, ". Nice to meet you!"))
    }

The documentation is contained in all lines beginning with `#'`. At the top is a brief summary followed by a description of what the function does. Then comes a few tags. 

 - `@param` describes an input parameter to the function (functions with several input parameters will need one `@param` line for each)
 - `@return` describes the output of the function
 - `@examples` lets you give an example of how to run the function
 - `@export` tells `devtools` to put this function in the "NAMESPACE" file

This new RStudio window that `usethis::create_package` gave us runs an entirely new R session, so we need to `library(devtools)` again. Once you have, you can run `devtools::document()` to have `devtools` look through all your documentation and make the necessary changes to the contents of the "man" folder and "NAMESPACE" file.

# Building the package

Finally, run `devtools::build(binary = TRUE)` to compile the package. It will be put in a .zip file right next to your package root folder. The folder in that .zip file can now be copied into wherever R puts its libraries and be imported as you would import any other package.

# Going further

[R packages book](http://r-pkgs.had.co.nz/)

[R extension manual](https://cran.r-project.org/doc/manuals/R-exts.html#The-DESCRIPTION-file)