# recountWorkflow 1.38.2

SIGNIFICANT USER-VISIBLE CHANGES

* Added Nicholas J. Eagles (@Nick-Eagles) as a contributor (`ctb`). Nick
helps maintain `recountWorkflow`.

# recountWorkflow 1.38.1

MINOR IMPROVEMENTS

* Updated the GitHub Actions workflow with `biocthis::use_bioc_github_action()`
from `biocthis` version 1.25.24, keeping the lines specific to `recountWorkflow`.
* Added the R-universe GitHub Actions workflow with
`biocthis::use_bioc_runiverse_action()`. It runs the same build, check, and
`BiocCheck` steps that R-universe runs for Bioconductor packages. The `README`
now has two R-universe badges: one for the Bioconductor R-universe checks at
<https://bioc.r-universe.dev/recountWorkflow> and one for the results of this workflow.
* The `URL` field of `DESCRIPTION` and `_pkgdown.yml` now include the URL of
the documentation website, as `pkgdown::check_pkgdown()` requires. `BugReports`
and the links to the Bioconductor support site now use the
`https://support.bioconductor.org/tag/recountWorkflow` format.
* The GitHub Actions workflow of the `RELEASE_3_24` branch checks the package
with Bioconductor 3.24.
* These changes were backported from `recountWorkflow` versions 1.39.1 and
1.39.2 in Bioconductor devel.

BUG FIXES

* Added `DT` to Suggests and load it before `regionReport::DESeq2Report()` in
the vignette. `DT` is only a Suggests of `regionReport`, so it is not always
installed, and the vignette failed to build on Bioconductor's R-universe
without it.

# recountWorkflow 1.29.2

SIGNIFICANT USER-VISIBLE CHANGES

* Implement a workaround to https://github.com/lawremi/rtracklayer/issues/83
which currently is limiting the ability to remotely access BigWig files using
`rtracklayer::import()`. This affects the functions
`recount::expressed_regions()`, `recount::coverage_matrix()`, and
`derfinder::getRegionCoverage()` used in `recountWorkflow`.

# recountWorkflow 1.11.2

SIGNIFICANT USER-VISIBLE CHANGES

* Documentation website is now available at
http://LieberInstitute.github.io/recountWorkflow/. It gets updated with every
commit on the master branch (bioc-devel) using GitHub Actions and pkgdown.
* Added a `NEWS.md` file to track changes to the package.

# recountWorkflow 1.11.2


BUG FIXES

* Fix the spelling of RIN to rin now that all SRA columns are in lower case.
* Fix the DESCRIPTION file (had a missing comma).


# recountWorkflow 1.11.1


NEW FEATURES

* Piggyback on GenomicState now that this package produces all the pieces
        needed for making the ER plots.
* Potentially everything works on Windows now that rtracklayer::import.bw()
        seems to work there. But I haven't tested it.

BUG FIXES

* Update SRARunTable.txt reading code since they changed the format on
        delivered by SRA. Adjust variables accordingly.

# recountWorkflow 1.7.2
------------------------

BUG FIXES

* Fix the call to bumphunter::annotateTranscripts().
* See https://gist.github.com/lcolladotor/196dabeb1ac628c35656bfa94b5d9577 for more details.


# recountWorkflow 1.7.1
------------------------

BUG FIXES

* Fix the ftp url for the Gencode v25 gtf file.


# recountWorkflow 1.3.1
------------------------

SIGNIFICANT USER-VISIBLE CHANGES

* Use BiocManager
    
# recountWorkflow 0.99.0


NEW FEATURES

* Created the workflow.
