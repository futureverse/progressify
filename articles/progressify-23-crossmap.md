# Progress updates for 'crossmap' functions

The **progressify** package allows you to easily add progress reporting
to sequential and parallel map-reduce code by piping to the
[`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
function. Easy!

## TL;DR

\
[`library`](https://rdrr.io/r/base/library.html)`(`[`progressify`](https://progressify.futureverse.org)`)`\
[`handlers`](https://progressr.futureverse.org/reference/handlers.html)`(``global ``=`` ``TRUE``)`\
[`library`](https://rdrr.io/r/base/library.html)`(`[`crossmap`](https://pkg.rossellhayes.com/crossmap/)`)`\
\
`slow_fcn`` ``<-`` ``function``(``x``, ``y``)`` ``{`\
`  `[`Sys.sleep`](https://rdrr.io/r/base/Sys.sleep.html)`(``0.1``)``  ``# emulate work`\
`  ``x`` ``*`` ``y`\
`}`\
\
`xs`` ``<-`` `[`list`](https://rdrr.io/r/base/list.html)`(``1``:``5``, ``1``:``5``)`\
`ys`` ``<-`` `[`xmap`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html)`(``xs``, ``slow_fcn``)`` ``|>`` `[`progressify`](https://progressify.futureverse.org/reference/progressify.md)`(``)`

## Introduction

This vignette demonstrates how to use this approach to add progress
reporting to **[crossmap](https://cran.r-project.org/package=crossmap)**
functions such as
[`xmap()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html).

The **crossmap** package extends **purrr** with functions that apply a
function to every combination of elements in a list of inputs. For
example,
[`xmap()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html)
computes the cross product of its inputs:

\
[`library`](https://rdrr.io/r/base/library.html)`(`[`crossmap`](https://pkg.rossellhayes.com/crossmap/)`)`\
`xs`` ``<-`` `[`list`](https://rdrr.io/r/base/list.html)`(``1``:``5``, ``1``:``5``)`\
`ys`` ``<-`` `[`xmap`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html)`(``xs``, ``slow_fcn``)`

Here
[`xmap()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html)
provides no feedback on how far it has progressed, but we can easily add
progress reporting by using:

\
[`library`](https://rdrr.io/r/base/library.html)`(`[`crossmap`](https://pkg.rossellhayes.com/crossmap/)`)`\
\
[`library`](https://rdrr.io/r/base/library.html)`(`[`progressify`](https://progressify.futureverse.org)`)`\
[`handlers`](https://progressr.futureverse.org/reference/handlers.html)`(``global ``=`` ``TRUE``)`\
\
`xs`` ``<-`` `[`list`](https://rdrr.io/r/base/list.html)`(``1``:``5``, ``1``:``5``)`\
`ys`` ``<-`` `[`xmap`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html)`(``xs``, ``slow_fcn``)`` ``|>`` `[`progressify`](https://progressify.futureverse.org/reference/progressify.md)`(``)`

Using the default progress handler, the progress reporting will appear
as:

```plain
  |=====                    |  20%
```

## Supported Functions

The
[`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
function supports the following **crossmap** functions:

- [`xmap()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html)
  and variants
  ([`xmap_chr()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html),
  [`xmap_dbl()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html),
  [`xmap_int()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html),
  [`xmap_lgl()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html),
  [`xmap_vec()`](https://pkg.rossellhayes.com/crossmap/reference/map_vec.html),
  [`xmap_dfc()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html),
  [`xmap_dfr()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html),
  [`xmap_mat()`](https://pkg.rossellhayes.com/crossmap/reference/xmap_mat.html),
  [`xmap_arr()`](https://pkg.rossellhayes.com/crossmap/reference/xmap_mat.html))
- [`xwalk()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html)
- [`map_vec()`](https://pkg.rossellhayes.com/crossmap/reference/map_vec.html),
  [`map2_vec()`](https://pkg.rossellhayes.com/crossmap/reference/map_vec.html),
  [`pmap_vec()`](https://pkg.rossellhayes.com/crossmap/reference/map_vec.html),
  [`imap_vec()`](https://pkg.rossellhayes.com/crossmap/reference/map_vec.html)
- [`future_xmap()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap.html)
  and variants
  ([`future_xmap_chr()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap.html),
  [`future_xmap_dbl()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap.html),
  [`future_xmap_int()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap.html),
  [`future_xmap_lgl()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap.html),
  [`future_xmap_vec()`](https://pkg.rossellhayes.com/crossmap/reference/future_map_vec.html),
  [`future_xmap_dfc()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap.html),
  [`future_xmap_dfr()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap.html),
  [`future_xmap_mat()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap_mat.html),
  [`future_xmap_arr()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap_mat.html),
  [`future_xmap_raw()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap.html))
- [`future_xwalk()`](https://pkg.rossellhayes.com/crossmap/reference/future_xmap.html)
- [`future_map_vec()`](https://pkg.rossellhayes.com/crossmap/reference/future_map_vec.html),
  [`future_map2_vec()`](https://pkg.rossellhayes.com/crossmap/reference/future_map_vec.html),
  [`future_pmap_vec()`](https://pkg.rossellhayes.com/crossmap/reference/future_map_vec.html),
  [`future_imap_vec()`](https://pkg.rossellhayes.com/crossmap/reference/future_map_vec.html)
