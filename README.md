# regexcite

<!-- badges: start -->
<!-- badges: end -->

The goal of regexcite is to make working with regular expressions a bit easier.

## Installation

You can install the development version of regexcite from [GitHub](https://github.com/) with:

``` r
# install.packages("devtools")
devtools::install_github("tystevenson/regexcite")
```

## Example

This is a basic example:

``` r
library(regexcite)

str_split_one("a,b,c", ",")
#> [1] "a" "b" "c"
```
