# <img src='https://raw.githubusercontent.com/cefet-rj-dal/heimdall/master/inst/logo.png' align='centre' height='150' width='182'/> Heimdall - Drift Adaptable Models

<!-- badges: start -->
![GitHub Repo stars](https://img.shields.io/github/stars/cefet-rj-dal/heimdall?logo=Github)
![GitHub Repo stars](https://cranlogs.r-pkg.org/badges/heimdall)
<!-- badges: end -->

By analyzing streaming datasets, it is possible to observe significant changes in the data distribution or models' accuracy during their prediction (concept drift). The goal of Heimdall is to measure when concept drift occurs. The package makes available several state-of-the-art methods. It also tackles how to adapt models in a nonstationary context. 

## Installation

The latest version of Heimdall at CRAN is available at:
<https://CRAN.R-project.org/package=heimdall>

You can install the stable version of Heimdall from CRAN with:

``` r
install.packages("heimdall")
```

You can install the development version of Heimdall from GitHub [https://github.com/cefet-rj-dal/heimdall](https://github.com/cefet-rj-dal/heimdall) with:

``` r
# install.packages("devtools")
library(devtools)
devtools::install_github("cefet-rj-dal/heimdall", force=TRUE, upgrade="never")
```

## Examples

Examples of Heimdall.

General: https://nbviewer.org/github/cefet-rj-dal/heimdall/tree/master/examples/

## Bugs and new features request
<https://github.com/cefet-rj-dal/heimdall/issues>
