# Progress updates for 'furrr' functions

The **progressify** package allows you to easily add progress reporting
to sequential and parallel map-reduce code by piping to the
[`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
function. Easy!

## TL;DR

\
[`library`](https://rdrr.io/r/base/library.html)`(`[`progressify`](https://progressify.futureverse.org)`)`\
[`handlers`](https://progressr.futureverse.org/reference/handlers.html)`(``global ``=`` ``TRUE``)`\
[`library`](https://rdrr.io/r/base/library.html)`(`[`furrr`](https://github.com/futureverse/furrr)`)`\
[`plan`](https://future.futureverse.org/reference/plan.html)`(``multisession``)`\
\
`slow_fcn`` ``<-`` ``function``(``x``)`` ``{`\
`  `[`Sys.sleep`](https://rdrr.io/r/base/Sys.sleep.html)`(``0.1``)``  ``# emulate work`\
`  ``x``^``2`\
`}`\
\
`xs`` ``<-`` ``1``:``100`\
`ys`` ``<-`` ``xs`` ``|>`` `[`future_map`](https://furrr.futureverse.org/reference/future_map.html)`(``slow_fcn``)`` ``|>`` `[`progressify`](https://progressify.futureverse.org/reference/progressify.md)`(``)`

## Introduction

This vignette demonstrates how to use this approach to add progress
reporting to **[furrr](https://cran.r-project.org/package=furrr)**
functions such as
[`future_map()`](https://furrr.futureverse.org/reference/future_map.html),
[`future_map_dbl()`](https://furrr.futureverse.org/reference/future_map.html),
and
[`future_walk()`](https://furrr.futureverse.org/reference/future_map.html).

The **furrr**
[`future_map()`](https://furrr.futureverse.org/reference/future_map.html)
function is commonly used to apply a function to the elements of a
vector or a list in parallel. For example,

\
[`library`](https://rdrr.io/r/base/library.html)`(`[`furrr`](https://github.com/futureverse/furrr)`)`\
[`plan`](https://future.futureverse.org/reference/plan.html)`(``multisession``)`\
\
`xs`` ``<-`` ``1``:``100`\
`ys`` ``<-`` ``xs`` ``|>`` `[`future_map`](https://furrr.futureverse.org/reference/future_map.html)`(``slow_fcn``)`

Here
[`future_map()`](https://furrr.futureverse.org/reference/future_map.html)
provides no feedback on how far it has progressed, but we can easily add
progress reporting by using:

\
[`library`](https://rdrr.io/r/base/library.html)`(`[`furrr`](https://github.com/futureverse/furrr)`)`\
[`plan`](https://future.futureverse.org/reference/plan.html)`(``multisession``)`\
\
[`library`](https://rdrr.io/r/base/library.html)`(`[`progressify`](https://progressify.futureverse.org)`)`\
[`handlers`](https://progressr.futureverse.org/reference/handlers.html)`(``global ``=`` ``TRUE``)`\
\
`xs`` ``<-`` ``1``:``100`\
`ys`` ``<-`` ``xs`` ``|>`` `[`future_map`](https://furrr.futureverse.org/reference/future_map.html)`(``slow_fcn``)`` ``|>`` `[`progressify`](https://progressify.futureverse.org/reference/progressify.md)`(``)`

Using the default progress handler, the progress reporting will appear
as:

```plain
  |=====                    |  20%
```

## Supported Functions

The
[`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
function supports the following **furrr** functions:

- [`future_map()`](https://furrr.futureverse.org/reference/future_map.html),
  [`future_map_chr()`](https://furrr.futureverse.org/reference/future_map.html),
  [`future_map_dbl()`](https://furrr.futureverse.org/reference/future_map.html),
  [`future_map_int()`](https://furrr.futureverse.org/reference/future_map.html),
  [`future_map_lgl()`](https://furrr.futureverse.org/reference/future_map.html),
  `future_map_raw()`,
  [`future_map_vec()`](https://furrr.futureverse.org/reference/future_map.html),
  [`future_map_dfr()`](https://furrr.futureverse.org/reference/future_map.html),
  [`future_map_dfc()`](https://furrr.futureverse.org/reference/future_map.html),
  [`future_map_at()`](https://furrr.futureverse.org/reference/future_map_if.html),
  [`future_map_if()`](https://furrr.futureverse.org/reference/future_map_if.html),
  [`future_walk()`](https://furrr.futureverse.org/reference/future_map.html)
- [`future_map2()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_map2_chr()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_map2_dbl()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_map2_int()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_map2_lgl()`](https://furrr.futureverse.org/reference/future_map2.html),
  `future_map2_raw()`,
  [`future_map2_vec()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_map2_dfr()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_map2_dfc()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_walk2()`](https://furrr.futureverse.org/reference/future_map2.html)
- [`future_pmap()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_pmap_chr()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_pmap_dbl()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_pmap_int()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_pmap_lgl()`](https://furrr.futureverse.org/reference/future_map2.html),
  `future_pmap_raw()`,
  [`future_pmap_vec()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_pmap_dfr()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_pmap_dfc()`](https://furrr.futureverse.org/reference/future_map2.html),
  [`future_pwalk()`](https://furrr.futureverse.org/reference/future_map2.html)
- [`future_imap()`](https://furrr.futureverse.org/reference/future_imap.html),
  [`future_imap_chr()`](https://furrr.futureverse.org/reference/future_imap.html),
  [`future_imap_dbl()`](https://furrr.futureverse.org/reference/future_imap.html),
  [`future_imap_int()`](https://furrr.futureverse.org/reference/future_imap.html),
  [`future_imap_lgl()`](https://furrr.futureverse.org/reference/future_imap.html),
  `future_imap_raw()`,
  [`future_imap_vec()`](https://furrr.futureverse.org/reference/future_imap.html),
  [`future_imap_dfr()`](https://furrr.futureverse.org/reference/future_imap.html),
  [`future_imap_dfc()`](https://furrr.futureverse.org/reference/future_imap.html),
  [`future_iwalk()`](https://furrr.futureverse.org/reference/future_imap.html)
- [`future_modify()`](https://furrr.futureverse.org/reference/future_modify.html),
  [`future_modify_at()`](https://furrr.futureverse.org/reference/future_modify.html),
  [`future_modify_if()`](https://furrr.futureverse.org/reference/future_modify.html)
