# Append log messages to a file

Log messages are written to a file with basic log rotation: when max
number of lines or bytes is defined to be other than `Inf`, then the log
file is renamed with a `.1` suffix and a new log file is created. The
renaming happens recursively (eg `logfile.1` renamed to `logfile.2`)
until the specified `max_files`, then the oldest file
(`logfile.{max_files-1}`) is deleted.

## Usage

``` r
appender_file(
  file,
  append = TRUE,
  max_lines = Inf,
  max_bytes = Inf,
  max_files = 1L
)
```

## Arguments

- file:

  path

- append:

  boolean passed to `cat` defining if the file should be overwritten
  with the most recent log message instead of appending

- max_lines:

  numeric specifying the maximum number of lines allowed in a file
  before rotating

- max_bytes:

  numeric specifying the maximum number of bytes allowed in a file
  before rotating

- max_files:

  integer specifying the maximum number of files to be used in rotation

## Value

function taking `lines` argument

## See also

Other log_appenders:
[`appender_async()`](https://daroczig.github.io/logger/reference/appender_async.md),
[`appender_console()`](https://daroczig.github.io/logger/reference/appender_console.md),
[`appender_kinesis()`](https://daroczig.github.io/logger/reference/appender_kinesis.md),
[`appender_ntfy()`](https://daroczig.github.io/logger/reference/appender_ntfy.md),
[`appender_pushbullet()`](https://daroczig.github.io/logger/reference/appender_pushbullet.md),
[`appender_slack()`](https://daroczig.github.io/logger/reference/appender_slack.md),
[`appender_stdout()`](https://daroczig.github.io/logger/reference/appender_stdout.md),
[`appender_syslog()`](https://daroczig.github.io/logger/reference/appender_syslog.md),
[`appender_tee()`](https://daroczig.github.io/logger/reference/appender_tee.md),
[`appender_telegram()`](https://daroczig.github.io/logger/reference/appender_telegram.md)

## Examples

``` r
## ##########################################################################
## simple example logging to a file
t <- tempfile()
log_appender(appender_file(t))
for (i in 1:25) log_info(i)
readLines(t)
#>  [1] "INFO [2026-12-22 09:23:11] 1"  "INFO [2026-12-22 09:23:11] 2" 
#>  [3] "INFO [2026-12-22 09:23:11] 3"  "INFO [2026-12-22 09:23:11] 4" 
#>  [5] "INFO [2026-12-22 09:23:11] 5"  "INFO [2026-12-22 09:23:11] 6" 
#>  [7] "INFO [2026-12-22 09:23:11] 7"  "INFO [2026-12-22 09:23:11] 8" 
#>  [9] "INFO [2026-12-22 09:23:11] 9"  "INFO [2026-12-22 09:23:11] 10"
#> [11] "INFO [2026-12-22 09:23:11] 11" "INFO [2026-12-22 09:23:11] 12"
#> [13] "INFO [2026-12-22 09:23:11] 13" "INFO [2026-12-22 09:23:11] 14"
#> [15] "INFO [2026-12-22 09:23:11] 15" "INFO [2026-12-22 09:23:11] 16"
#> [17] "INFO [2026-12-22 09:23:11] 17" "INFO [2026-12-22 09:23:11] 18"
#> [19] "INFO [2026-12-22 09:23:11] 19" "INFO [2026-12-22 09:23:11] 20"
#> [21] "INFO [2026-12-22 09:23:11] 21" "INFO [2026-12-22 09:23:11] 22"
#> [23] "INFO [2026-12-22 09:23:11] 23" "INFO [2026-12-22 09:23:11] 24"
#> [25] "INFO [2026-12-22 09:23:11] 25"

## ##########################################################################
## more complex example of logging to file
## rotated after every 3rd line up to max 5 files

## create a folder storing the log files
t <- tempfile()
dir.create(t)
f <- file.path(t, "log")

## define the file logger with log rotation enabled
log_appender(appender_file(f, max_lines = 3, max_files = 5L))

## enable internal logging to see what's actually happening in the logrotate steps
log_threshold(TRACE, namespace = ".logger")
## log 25 messages
for (i in 1:25) log_info(i)
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 1' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 2' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 3' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] lines: 3, max_lines: 3, bytes: 87, max_bytes: Inf
#> TRACE [2026-12-22 09:23:11] lines >= max_lines || bytes >= max_bytes: TRUE
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log to /tmp/RtmpzXjyyX/file1a6e39499921/log.1
#> TRACE [2026-12-22 09:23:11] killing the main file: /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 4' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 5' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 6' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] lines: 3, max_lines: 3, bytes: 87, max_bytes: Inf
#> TRACE [2026-12-22 09:23:11] lines >= max_lines || bytes >= max_bytes: TRUE
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.1 to /tmp/RtmpzXjyyX/file1a6e39499921/log.2
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log to /tmp/RtmpzXjyyX/file1a6e39499921/log.1
#> TRACE [2026-12-22 09:23:11] killing the main file: /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 7' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 8' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 9' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] lines: 3, max_lines: 3, bytes: 87, max_bytes: Inf
#> TRACE [2026-12-22 09:23:11] lines >= max_lines || bytes >= max_bytes: TRUE
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.2 to /tmp/RtmpzXjyyX/file1a6e39499921/log.3
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.1 to /tmp/RtmpzXjyyX/file1a6e39499921/log.2
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log to /tmp/RtmpzXjyyX/file1a6e39499921/log.1
#> TRACE [2026-12-22 09:23:11] killing the main file: /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 10' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 11' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 12' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] lines: 3, max_lines: 3, bytes: 90, max_bytes: Inf
#> TRACE [2026-12-22 09:23:11] lines >= max_lines || bytes >= max_bytes: TRUE
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.3 to /tmp/RtmpzXjyyX/file1a6e39499921/log.4
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.2 to /tmp/RtmpzXjyyX/file1a6e39499921/log.3
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.1 to /tmp/RtmpzXjyyX/file1a6e39499921/log.2
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log to /tmp/RtmpzXjyyX/file1a6e39499921/log.1
#> TRACE [2026-12-22 09:23:11] killing the main file: /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 13' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 14' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 15' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] lines: 3, max_lines: 3, bytes: 90, max_bytes: Inf
#> TRACE [2026-12-22 09:23:11] lines >= max_lines || bytes >= max_bytes: TRUE
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.3 to /tmp/RtmpzXjyyX/file1a6e39499921/log.4
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.2 to /tmp/RtmpzXjyyX/file1a6e39499921/log.3
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.1 to /tmp/RtmpzXjyyX/file1a6e39499921/log.2
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log to /tmp/RtmpzXjyyX/file1a6e39499921/log.1
#> TRACE [2026-12-22 09:23:11] killing the main file: /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 16' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 17' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 18' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] lines: 3, max_lines: 3, bytes: 90, max_bytes: Inf
#> TRACE [2026-12-22 09:23:11] lines >= max_lines || bytes >= max_bytes: TRUE
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.3 to /tmp/RtmpzXjyyX/file1a6e39499921/log.4
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.2 to /tmp/RtmpzXjyyX/file1a6e39499921/log.3
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.1 to /tmp/RtmpzXjyyX/file1a6e39499921/log.2
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log to /tmp/RtmpzXjyyX/file1a6e39499921/log.1
#> TRACE [2026-12-22 09:23:11] killing the main file: /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 19' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 20' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 21' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] lines: 3, max_lines: 3, bytes: 90, max_bytes: Inf
#> TRACE [2026-12-22 09:23:11] lines >= max_lines || bytes >= max_bytes: TRUE
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.3 to /tmp/RtmpzXjyyX/file1a6e39499921/log.4
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.2 to /tmp/RtmpzXjyyX/file1a6e39499921/log.3
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.1 to /tmp/RtmpzXjyyX/file1a6e39499921/log.2
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log to /tmp/RtmpzXjyyX/file1a6e39499921/log.1
#> TRACE [2026-12-22 09:23:11] killing the main file: /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 22' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 23' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 24' to /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] lines: 3, max_lines: 3, bytes: 90, max_bytes: Inf
#> TRACE [2026-12-22 09:23:11] lines >= max_lines || bytes >= max_bytes: TRUE
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.3 to /tmp/RtmpzXjyyX/file1a6e39499921/log.4
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.2 to /tmp/RtmpzXjyyX/file1a6e39499921/log.3
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log.1 to /tmp/RtmpzXjyyX/file1a6e39499921/log.2
#> TRACE [2026-12-22 09:23:11] renaming /tmp/RtmpzXjyyX/file1a6e39499921/log to /tmp/RtmpzXjyyX/file1a6e39499921/log.1
#> TRACE [2026-12-22 09:23:11] killing the main file: /tmp/RtmpzXjyyX/file1a6e39499921/log
#> TRACE [2026-12-22 09:23:11] logging 'INFO [2026-12-22 09:23:11] 25' to /tmp/RtmpzXjyyX/file1a6e39499921/log

## see what was logged
lapply(list.files(t, full.names = TRUE), function(t) {
  cat("\n##", t, "\n")
  cat(readLines(t), sep = "\n")
})
#> 
#> ## /tmp/RtmpzXjyyX/file1a6e39499921/log 
#> INFO [2026-12-22 09:23:11] 25
#> 
#> ## /tmp/RtmpzXjyyX/file1a6e39499921/log.1 
#> INFO [2026-12-22 09:23:11] 22
#> INFO [2026-12-22 09:23:11] 23
#> INFO [2026-12-22 09:23:11] 24
#> 
#> ## /tmp/RtmpzXjyyX/file1a6e39499921/log.2 
#> INFO [2026-12-22 09:23:11] 19
#> INFO [2026-12-22 09:23:11] 20
#> INFO [2026-12-22 09:23:11] 21
#> 
#> ## /tmp/RtmpzXjyyX/file1a6e39499921/log.3 
#> INFO [2026-12-22 09:23:11] 16
#> INFO [2026-12-22 09:23:11] 17
#> INFO [2026-12-22 09:23:11] 18
#> 
#> ## /tmp/RtmpzXjyyX/file1a6e39499921/log.4 
#> INFO [2026-12-22 09:23:11] 13
#> INFO [2026-12-22 09:23:11] 14
#> INFO [2026-12-22 09:23:11] 15
#> [[1]]
#> NULL
#> 
#> [[2]]
#> NULL
#> 
#> [[3]]
#> NULL
#> 
#> [[4]]
#> NULL
#> 
#> [[5]]
#> NULL
#> 
```
