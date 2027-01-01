# Logs a message in a very visible way

Logs a message in a very visible way

## Usage

``` r
log_with_separator(
  ...,
  level = INFO,
  namespace = NA_character_,
  separator = "=",
  width = 80
)
```

## Arguments

- ...:

  R objects that can be converted to a character vector via the active
  message formatter function

- level:

  log level, see
  [`log_levels()`](https://daroczig.github.io/logger/reference/log_levels.md)
  for more details

- namespace:

  string referring to the `logger` environment / config to be used to
  override the target of the message record to be used instead of the
  default namespace, which is defined by the R package name from which
  the logger was called, and falls back to a common, global namespace.

- separator:

  character to be used as a separator

- width:

  max width of message – longer text will be wrapped into multiple lines

## See also

[`log_separator()`](https://daroczig.github.io/logger/reference/log_separator.md)

## Examples

``` r
log_with_separator("An important message")
#> INFO [2027-01-01 23:45:48] =====================================================
#> INFO [2027-01-01 23:45:48] = An important message                              =
#> INFO [2027-01-01 23:45:48] =====================================================
log_with_separator("Some critical KPI down!!!", separator = "$")
#> INFO [2027-01-01 23:45:48] $$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$
#> INFO [2027-01-01 23:45:48] $ Some critical KPI down!!!                         $
#> INFO [2027-01-01 23:45:48] $$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$
log_with_separator("This message is worth a {1e3} words")
#> INFO [2027-01-01 23:45:48] =====================================================
#> INFO [2027-01-01 23:45:48] = This message is worth a 1000 words                =
#> INFO [2027-01-01 23:45:48] =====================================================
log_with_separator(paste(
  "A very important message with a bunch of extra words that will",
  "eventually wrap into a multi-line message for our quite nice demo :wow:"
))
#> INFO [2027-01-01 23:45:48] =====================================================
#> INFO [2027-01-01 23:45:48] = A very important message with a bunch of extra    =
#> INFO [2027-01-01 23:45:48] = words that will eventually wrap into a            =
#> INFO [2027-01-01 23:45:48] = multi-line message for our quite nice demo :wow:  =
#> INFO [2027-01-01 23:45:48] =====================================================
log_with_separator(
  paste(
    "A very important message with a bunch of extra words that will",
    "eventually wrap into a multi-line message for our quite nice demo :wow:"
  ),
  width = 60
)
#> INFO [2027-01-01 23:45:48] =================================
#> INFO [2027-01-01 23:45:48] = A very important message      =
#> INFO [2027-01-01 23:45:48] = with a bunch of extra words   =
#> INFO [2027-01-01 23:45:48] = that will eventually wrap     =
#> INFO [2027-01-01 23:45:48] = into a multi-line message     =
#> INFO [2027-01-01 23:45:48] = for our quite nice demo       =
#> INFO [2027-01-01 23:45:48] = :wow:                         =
#> INFO [2027-01-01 23:45:48] =================================
log_with_separator("Boo!", level = FATAL)
#> FATAL [2027-01-01 23:45:48] ====================================================
#> FATAL [2027-01-01 23:45:48] = Boo!                                             =
#> FATAL [2027-01-01 23:45:48] ====================================================
log_layout(layout_blank)
log_with_separator("Boo!", level = FATAL)
#> ================================================================================
#> = Boo!                                                                         =
#> ================================================================================
logger <- layout_glue_generator(format = "{node}/{pid}/{namespace}/{fn} {time} {level}: {msg}")
log_layout(logger)
log_with_separator("Boo!", level = FATAL, width = 120)
#> ip-10-0-142-146/6517/global/eval 2027-01-01 23:45:48.724112 FATAL: =====================================================
#> ip-10-0-142-146/6517/global/log_with_separator 2027-01-01 23:45:48.724708 FATAL: = Boo!                                              =
#> ip-10-0-142-146/6517/global/eval 2027-01-01 23:45:48.725645 FATAL: =====================================================
```
