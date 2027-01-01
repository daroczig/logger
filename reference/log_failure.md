# Logs the error message to console before failing

Logs the error message to console before failing

## Usage

``` r
log_failure(expression)
```

## Arguments

- expression:

  call

## Examples

``` r
log_failure("foobar")
#> [1] "foobar"
try(log_failure(foobar))
#> ERROR [2027-01-01 23:45:45] object 'foobar' not found
#> Error in eval(expr, envir) : object 'foobar' not found
```
