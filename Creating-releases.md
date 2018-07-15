# Releasing peakPantheR

* going from `develop` to `master`
* releasing to [CRAN](https://CRAN.R-project.org/package=peakPantheR) from `master` 

## Before release
Make sure the develop branch is up to date with the code to release, the version number is correct, and `devtools::check()` are passing.

## Going from `develop` to `master`
1. Generate all vignettes in `inst/doc` using `devtools::build_vignettes()`
2. In `develop`:
    
    Links in `README.Rmd` must be updated to point to the `master` version:
    * 3 links to the Vignettes: 
    > .../blob/_**develop**_/inst/doc/getting-started.html _**->**_ .../blob/_**master**_/inst/doc/getting-started.html \
    > .../blob/_**develop**_/inst/doc/real-time-annotation.html _**->**_ .../blob/_**master**_/inst/doc/real-time-annotation.html __**(x2)**__\
    > .../blob/_**develop**_/inst/doc/parallel-annotation.html _**->**_ .../blob/_**master**_/inst/doc/parallel-annotation.html __**(x2)**__
    * Travis build status link:
    > .../travis-ci.org/phenomecentre/peakPantheR.svg?branch=_**master**_)
    * Codecov link:
    > .../codecov.io/gh/phenomecentre/peakPantheR/branch/_**master**_/graph/badge.svg)](.../codecov.io/gh/phenomecentre/peakPantheR/branch/_**master**_)

    `README.md` must be regenerated using `knitr::knit('README.Rmd')`

3. Merge the `develop` branch in to `master`
4. Back in `develop`, update the version number in `DESCRIPTION` to the next minor version, reverse the links change described in `2.` back to `develop`.


## Going from `master` to CRAN
The build submitted to CRAN does not contain vignettes which will be automatically generated on the users machine. These changes are not commited to master in order to kkep a documentation accessible on Github.

1. Remove the `inst/doc` folder and its content (vignettes)
2. Change links in `README.Rmd` to relative paths from the package root folder:
    * 3 links to the Vignettes:
    > .../blob/_**master**_/inst/doc/getting-started.html _**->**_ ./inst/doc/getting-started.html\
    > .../blob/_**master**_/inst/doc/real-time-annotation.html _**->**_ ./inst/doc/real-time-annotation.html __**(x2)**__\
    > .../blob/_**master**_/inst/doc/parallel-annotation.html _**->**_ ./inst/doc/parallel-annotation.html __**(x2)**__
		
    Leave `Travis` and `codecov` links pointing to the master branch.\
    `README.md` must be regenerated using `knitr::knit('README.Rmd')`

3. Build the package using `devtools::build()` and submit it for testing on [win-builder](https://win-builder.r-project.org/upload.aspx) `R-oldrelease`, `R-release` and `R-devel`. An email will return the test report and potential errors, warnings and notes to address. On local machines (windows, OSX and linux) use the command `R CMD check --as-cran package.tar.gz` to run similar checks. Take note of the environments tested and potential `NOTE` (`ERROR` and `WARNING` will result in a failure) in [`cran-comments.md`](http://r-pkgs.had.co.nz/release.html#release-check).

4. Build the package one last time and [submit to CRAN](https://cran.r-project.org/submit.html), add the cran-comments in the __Optional comment__ section.

5. Commit to `master` changes made during the submission process (but not the changes to `README.Rmd`, and regenerate the vignettes), tag the latest commit with the same version number as the accepted CRAN version.

6. Merge changes from `master` back to `develop`; in develop update the version number in DESCRIPTION to the next minor version, and reverse the `README.Rmd` links from `master` to `develop`.

***

### Control for dependencies and R versions
Some suggested dependencies can be absent from the users machine, or the unstable `R-devel` version. In order to prevent unittests failing due to a missing dependency or unstable R version, some code can be deactivated as follow:

* to skip a unittest based on R version, add `skip_if(getRversion() >= "3.6")` at the start of the unittest files. It can be required in the following tests until all `MSnbase` dependencies work with `R-devel`:
    > test/testtthat/test_annotationDiagnosticMultiplot.R \
    > test/testtthat/test_extractSignalRawData.R \
    > test/testtthat/test_findTargetFeatures.R \
    > test/testtthat/test_getTargetFeatureStatistic.R \
    > test/testtthat/test_integrateFIR.R \
    > test/testtthat/test_peakPantheR_loadAnnotationParamsCSV.R \
    > test/testtthat/test_peakPantheR_parallelAnnotation.R \
    > test/testtthat/test_peakPantheR_singleFileSearch.R \
    > test/testtthat/test_peakPantheR_accessor-method.R \
    > test/testtthat/test_peakPantheR_annotationDiagnosticPlots-method.R \
    > test/testtthat/test_peakPantheR_annotationParamsDiagnostic-method.R \
    > test/testtthat/test_peakPantheR_extract-method.R \
    > test/testtthat/test_peakPantheR_outputAnnotationDiagnstic-method.R \
    > test/testtthat/test_peakPantheR_outputAnnotationParamsCSV-method.R \
    > test/testtthat/test_peakPantheR_outputAnnotationResult-method.R \
    > test/testtthat/test_peakPantheR_resetAnnotation-method.R \
    > test/testtthat/test_peakPantheR_validObject-method.R \

* The same problem can be averted in the 3 vignettes by adding the following:
    >` ```{r, echo = FALSE, include = FALSE} `\
    >` if (getRversion() >= "3.6") { `\
    >`   knitr::opts_chunk$set(eval = FALSE) `\
    >` }`\
    >` ``` `

* To prevent the issue in example code that is run during CRAN submission, the following must be added at the start of the examples in the Roxygen2 documentation:
    > ` #' @examples` \
    > ` #' if(requireNamespace("faahKO") & getRversion()<"3.6"){ `

  in the files:
    > R/class_peakPantheRAnnotation.R \
    > R/peakPantheR_parallelAnnotation.R \
    > R/peakPantheR_singleFileSearch.R


