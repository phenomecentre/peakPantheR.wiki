# Releasing peakPantheR

_Always make sure all the Bioconductor checks pass_

Commits to the default branch of the GitHub repository (`devel`) trigger a new build which is added to the Bioconductor Git repository (and the nightly builds). Release take place twice a year, in April and October approximately. (see [update for default branch naming from master to devel](https://blog.bioconductor.org/posts/2023-03-01-transition-to-devel/))

In order to propagate to the Bioconductor Git repository, the version number must have been bumped. Therefore all commits to `devel` must increase the version number by 1 and `inst/NEWS` be updated with the relevant information. Version numbering follows the [Bioconductor guidelines](https://bioconductor.org/developers/how-to/version-numbering/) `x.y.z` with `z` incremented by the authors.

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
1. In `develop`:

    Links in `README.md` must be updated to point to the `master` version:
    * Travis build status link:
    > .../travis-ci.org/phenomecentre/peakPantheR.svg?branch=_**master**_)
    * Codecov link:
    > .../codecov.io/gh/phenomecentre/peakPantheR/branch/_**master**_/graph/badge.svg)](.../codecov.io/gh/phenomecentre/peakPantheR/branch/_**master**_)

2. Update the [peakPantheR.github.io](https://github.com/phenomecentre/peakPantheR.github.io) page to reflect the current version using `pkgdown::build_site()`. If necessary, modify links pointing to the github.io page in `README.md`
3. Merge the `develop` branch in to `master`
4. Back in `develop`, update the version number in `DESCRIPTION` to the next minor version `x.y.z+1`, reverse the links change described in `1.` back to `develop`. (optional)

## From `master` to Bioconductor `upstream\master`
Once certain that `origin\devel` passes continuous integration, push `origin\devel` to `upstream\devel` ([github to Bioc](https://bioconductor.org/developers/how-to/git/push-to-github-bioc/)); an increased version number is required to trigger tests on the Bioconductor side. The upstream branch to select [depends on the goal to achieve](https://bioconductor.org/developers/how-to/git/bug-fix-in-release-and-devel/):
- for a fix to the current released version, work on the `RELEASE_X-Y` branch
- for changes on the future version, work on the `devel` branch

## Changes after Bioconductor releases
After a release of a new Bioconductor version in April and October, pull changes from `upstream\devel` and merge them in `devel` and the feature branches. Increment version numbers accordingly