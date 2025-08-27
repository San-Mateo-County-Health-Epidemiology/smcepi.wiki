## Before you contribute

Reach out to Beth to discuss your proposed addition. Once you both agree that your function(s) should be added to this package, follow the steps below. 

## When you contribute

1. In an R script write the function and fill out a Roxygen skeleton. Save the R script in the R folder.
2. Add tests for your function. You should test that your inputs and outputs work as expected and that checks in the function (ie `stopifnot()` statements) work correctly. Feel free to look at other tests for inspiration. Tests should be saved in tests > testthat folder. 
3. Write a short vignette for your function. The vignette should go over basic usage and include a reproducible example. Save your vignette in the vignettes folder.
4. Add your function the list of functions in `_pkgdown.yml` file. 
