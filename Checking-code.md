Unit tests for this project are at best weird.  Rays checking code is:

```r
remotes::install_github('RaymondBalise/rUM@dev')
# remotes::install_github('RaymondBalise/rUM')
```
 
# rUM tests library(rUM) 

# make_project 
Make sure the qmd and rmd render/knit  

```r
rUM::make_project('~/Desktop/rum_quarto', type = 'Q', example = FALSE) 
rUM::make_project('~/Desktop/rum_quarto_ex', type = 'Q', example = TRUE) 
rUM::make_project('~/Desktop/rum_rmd', type = 'R', example = FALSE) 
rUM::make_project('~/Desktop/rum_rmd_ex', type = 'R', example = TRUE) 
```


# make_package
Follow instructions below then render vignette and check package with 

```r
rstudioapi::restartSession()
rUM::make_package('~/Desktop/rumqpkg', type = 'Q', example = FALSE)
usethis::use_mit_license()
Sys.setenv("_R_CHECK_FUTURE_FILE_TIMESTAMPS_" = "FALSE")
Sys.setenv("_R_CHECK_TIMINGS_" = "0")
devtools::check()
install(build_vignettes = T)

rstudioapi::restartSession()
rUM::make_package('~/Desktop/rumqpkgex', type = 'Q', example = TRUE)
usethis::use_mit_license()
Sys.setenv("_R_CHECK_FUTURE_FILE_TIMESTAMPS_" = "FALSE")
Sys.setenv("_R_CHECK_TIMINGS_" = "0")
devtools::check()
install(build_vignettes = T)

rstudioapi::restartSession()
rUM::make_package('~/Desktop/rumrmdpkg', type = 'R', example = FALSE)
usethis::use_mit_license()
Sys.setenv("_R_CHECK_FUTURE_FILE_TIMESTAMPS_" = "FALSE")
Sys.setenv("_R_CHECK_TIMINGS_" = "0")
devtools::check()
install(build_vignettes = T)

rstudioapi::restartSession()
rUM::make_package('~/Desktop/rumrmdpkgex', type = 'R', example = TRUE)
usethis::use_mit_license()
Sys.setenv("_R_CHECK_FUTURE_FILE_TIMESTAMPS_" = "FALSE")
Sys.setenv("_R_CHECK_TIMINGS_" = "0")
devtools::check()
install(build_vignettes = T)
```


# write_slides into a package

```r
setwd("~/Desktop/rumqpkg") # point into a package
rUM::write_slides('test_slides', template = 'none')  # should throw the warning
rUM::write_slides('test_slides', path = 'inst', template = 'none')
```

# find & show_slides

```r
install(build_vignettes = TRUE)
rUM::find_slides("rumqpkg")
rUM::find_slides("rumqpkg") |> rUM::show_slides()
```

# write_slides

```r
rUM::write_slides('testSlides', path='~/Desktop/', template = 'none')
rUM::write_slides('test_slides_um', path='~/Desktop/', new_folder = 'slides_um', template = 'miami')
rUM::write_slides('test_slides_rmed', path='~/Desktop/', new_folder = 'slides_rmed', template = 'rmed2025')
```

# write_quarto

```r
rUM::write_quarto('~/Desktop/test_quarto') # should throw error
rUM::write_quarto('test_quarto', path = '~/Desktop/')
```