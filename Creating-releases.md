# Releasing peakPantheR

_Always make sure all the Bioconductor checks pass_

Commits to the default branch of the GitHub repository (`master`) trigger a new build which is added to the Bioconductor Git repository (and the nightly 'devel' builds). Release take place twice a year, in April and October approximately.

In order to propagate to the Bioconductor Git repository, the version number must have been bumped. Therefore all commits to master must increase the version number by 1 and `inst/NEWS` be updated with the relevant information. Version numbering follows the [Bioconductor guidelines](https://bioconductor.org/developers/how-to/version-numbering/) `x.y.z` with `z` incremented by the authors.

* mandatory pre-commit checks
* Problem with Roxygen2 and indentation
* Update NEWS
* going from `develop` to `master` (and bioconductor)

## Code checks
The following coding conventions and checks are mandated to submit to Bioconductor:
* The [Bioconductor coding style](https://bioconductor.org/developers/how-to/coding-style/) must be respected, most notably:
    * 4 spaces for indentation, no tabs
    * no lines longer than 80 characters
    * camelCaps variable names
    * functions must not be longer than 50 lines
* `R CMD check` must be successful (`devtools::check()` passing without Error, Warnings or Notes)
* `BiocCheck` must be successful (`BiocCheck(package_dir, nlines=Inf)` passing without Error, Warnings or Notes)

Continuous integration using [travis-ci](https://travis-ci.org/phenomecentre/peakPantheR) will ensure that R CMD check and BiocCheck pass.

## Roxygen2 and indentation
When regenerating the documentation (`devtools::document()`) part of the documentation is indented with 2 spaces instead of 4, resulting in an Error in BiocCheck. 

All changes to the `man/....Rd` that are not expected must be discarded from the commit. This currently impacts:
> man/peakPantheR_ROIStatistics.Rd\
man/peakPantheR.Rd\
man/getTargetFeatureStatistic.Rd\
man/findTargetFeatures.Rd\
man/annotationParamsDiagnostic-peakPantheRAnnotation-method.Rd\
man/annotationDiagnosticPlots-peakPantheRAnnotation-method.Rd\
man/resetAnnotation-peakPantheRAnnotation-method.Rd\
man/plotEICDetectedPeakwidth.Rd\
man/outputAnnotationResult-peakPantheRAnnotation-method.Rd\
man/outputAnnotationParamsCSV-peakPantheRAnnotation-method.Rd\
man/outputAnnotationDiagnostic-peakPantheRAnnotation-method.Rd\
man/sub-peakPantheRAnnotation-ANY-ANY-ANY-method.Rd\
man/saveSingleFileMultiEIC.Rd\
man/peakPantheR_singleFileSearch.Rd\
man/peakPantheR_plotPeakwidth.Rd\
man/peakPantheRAnnotation.Rd\

## Update NEWS
`inst/NEWS` must be updated with details of the latest version ([For more details see here](https://www.bioconductor.org/developers/package-guidelines/#news))

## From `develop` to `master` (and Bioconductor)
Make sure the develop branch satisfies to the pre-commit checks and:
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

***

# To be confirmed - the published package requires relative paths for the documentation
2. Change links in `README.Rmd` to relative paths from the package root folder:
    * 3 links to the Vignettes:
    > .../blob/_**master**_/inst/doc/getting-started.html _**->**_ ./inst/doc/getting-started.html\
    > .../blob/_**master**_/inst/doc/real-time-annotation.html _**->**_ ./inst/doc/real-time-annotation.html __**(x2)**__\
    > .../blob/_**master**_/inst/doc/parallel-annotation.html _**->**_ ./inst/doc/parallel-annotation.html __**(x2)**__
		
    Leave `Travis` and `codecov` links pointing to the master branch.\
    `README.md` must be regenerated using `knitr::knit('README.Rmd')`
