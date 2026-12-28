# Changelog

## Version (development version)

### Bug Fixes

- Progressifying a
  [`foreach()`](https://rdrr.io/pkg/foreach/man/foreach.html) call
  wrapped in parentheses, e.g.
  `(foreach(x = xs)) %do% fcn(x) |> progressify()`, failed with an error
  on `length(iter_idxs) >= 1L is not TRUE`.

- Synced transpiler bug fixes from **futurize**:

  - Progressifying a namespace-qualified call to an S3 generic function,
    e.g. `partykit::varimp(forest) |> progressify()`, failed if the
    package was not attached via
    [`library()`](https://rdrr.io/r/base/library.html).

  - Printing a progressified call wrapped in `{ ... }` or `( ... )`, or
    containing a `NULL` argument, produced an error.

  - Progressifying an S3 or S4 generic call wrapped in `{ ... }`,
    [`local()`](https://rdrr.io/r/base/eval.html), or
    [`with()`](https://rdrr.io/r/base/with.html), where the first
    argument is defined inside that construct, failed to identify the
    method to dispatch to.

  - Progressifying a nested transpiler call wrapped in `{ ... }`,
    `( ... )`, etc. failed with `call_pos == 1L are not all TRUE`.

  - Progressifying a wrapped call with named arguments passed before the
    wrapped expression, e.g.
    `withCallingHandlers(warning = handler, lapply(xs, fcn)) |> progressify()`,
    failed to unwrap the expression.

  - If a package required for progressification was not available, the
    error message was misleading; now it names the missing package.

  - Progressifying a function of a package that is not installed,
    e.g. `pkg::fcn(xs) |> progressify()`, now gives an informative error
    message on
    `Please install 'pkg' in order to progressify pkg::fcn()`.

## Version 0.5.0

CRAN release: 2026-11-23

### New Features

- Add support for
  [`varimp()`](https://rdrr.io/pkg/partykit/man/varimp.html) of
  **partykit** for `cforest` objects,
  e.g. `vi <- partykit::varimp(forest) |> progressify()`.

- Add support for [`confint()`](https://rdrr.io/r/stats/confint.html) of
  **lme4** with `method = "boot"`,
  e.g. `ci <- confint(fit, method = "boot", nsim = 100) |> progressify()`.

- Add support for domain-specific CRAN package **tm**,
  e.g. `tdm <- tm::TermDocumentMatrix(corpus) |> progressify()`.
  Supported functions are
  [`tm_map()`](https://rdrr.io/pkg/tm/man/tm_map.html),
  [`TermDocumentMatrix()`](https://rdrr.io/pkg/tm/man/matrix.html),
  [`DocumentTermMatrix()`](https://rdrr.io/pkg/tm/man/matrix.html), and
  [`tm_index()`](https://rdrr.io/pkg/tm/man/tm_filter.html).

- Add support for domain-specific CRAN package **Sim.DiffProc**,
  e.g. `res <- Sim.DiffProc::MCM.sde(model, statistic, R = 100) |> progressify()`,
  which reports on progress for each of the `R` simulations.

- Add support for domain-specific CRAN package **car**,
  e.g. `res <- car::Boot(fit, R = 999) |> progressify()`.

### Documentation

- Document that
  [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  cannot yet be combined with
  [`futurize()`](https://futurize.futureverse.org/reference/futurize.html)
  for **partykit**, **sandwich**, and **tm** functions, because both set
  the same `applyfun` argument or
  [`tm_parLapply_engine()`](https://rdrr.io/pkg/tm/man/hpc.html) option.
  Removed a **partykit** example from the README that combined the two.

### Bug Fixes

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  for [`fwb()`](https://ngreifer.github.io/fwb/reference/fwb.html) of
  **fwb** (\>= 1.0.0) would signal one fewer progress update than the
  number of bootstrap replicates (`R`), unless called with
  `simple = FALSE` or `wtype = "multinom"`. This bug affected the
  default call, i.e. `fwb(data, statistic) |> progressify()`.

### Miscellaneous

- Now using `genericFunction` for S4 classes rather than
  `standardGeneric`, which will be removed in R (\>= 4.7.0).

## Version 0.4.0

CRAN release: 2026-10-17

### Significant Changes

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  on S3 and S4 generic function calls has been redesigned completely.
  For example, it now avoids evaluating the left-hand side (LHS) twice,
  e.g. `summary(fit) |> progressify()`.

### New Features

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  now unwraps
  [`withCallingHandlers()`](https://rdrr.io/r/base/conditions.html),
  e.g.
  `withCallingHandlers(lapply(xs, fcn), warning = ...) |> progressify()`.

- Much more informative error messages when trying to progressify an S3
  or S4 generic function call that dispatches to a method that is not
  supported, e.g. `summary(fit) |> progressify()`, and when trying to
  progressify a function that is not part of a package.

- Error messages produced by
  [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  now include the **progressify** version.

### Bug Fixes

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  on an S3 or S4 generic function call, where the first argument is not
  a variable, e.g. `summary(get_fit()) |> progressify()`, would evaluate
  that argument twice. Now it is evaluated only once.

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  on an expression that is not a function call,
  e.g. [`{ }`](https://rdrr.io/r/base/Paren.html) or `local({ })`, would
  produce an obscure error on “invalid type/length (symbol/1) in vector
  allocation”. Now it gives an informative error explaining that the
  expression is not a function call.

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  for [`mapply()`](https://rdrr.io/r/base/mapply.html),
  [`Map()`](https://rdrr.io/r/base/funprog.html),
  [`.mapply()`](https://rdrr.io/r/base/mapply.html),
  [`apply()`](https://rdrr.io/r/base/apply.html), and
  [`tapply()`](https://rdrr.io/r/base/tapply.html) would produce an
  error on `object '.progressr_progressor' not found`.

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  for
  [`future_mapply()`](https://future.apply.futureverse.org/reference/future_mapply.html),
  [`future_Map()`](https://future.apply.futureverse.org/reference/future_mapply.html),
  and
  [`future_.mapply()`](https://future.apply.futureverse.org/reference/future_mapply.html)
  of **future.apply** would produce an error on
  `length(idx_FUN) == 1L is not TRUE`.

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  for
  [`future_apply()`](https://future.apply.futureverse.org/reference/future_apply.html)
  and
  [`future_tapply()`](https://future.apply.futureverse.org/reference/future_lapply.html)
  of **future.apply** would produce an error on
  `object '.progressr_progressor' not found`.

- When used with parallel processing,
  [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  on [`apply()`](https://rdrr.io/r/base/apply.html) and
  [`tapply()`](https://rdrr.io/r/base/tapply.html), and the
  **future.apply** counterparts, would cause copies of the full input
  data to be exported to parallel workers.

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  for [`fwb()`](https://ngreifer.github.io/fwb/reference/fwb.html) of
  **fwb** would produce an error if
  [`fwb()`](https://ngreifer.github.io/fwb/reference/fwb.html) argument
  `R` was not specified.

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  for [`pmap()`](https://purrr.tidyverse.org/reference/pmap.html) and
  `pmap_*()` of **purrr**, the corresponding
  [`future_pmap()`](https://furrr.futureverse.org/reference/future_map2.html)
  and `future_pmap_*()` of **furrr**,
  [`pmap_vec()`](https://pkg.rossellhayes.com/crossmap/reference/map_vec.html)
  and
  [`future_pmap_vec()`](https://pkg.rossellhayes.com/crossmap/reference/future_map_vec.html)
  of **crossmap**, and [`.mapply()`](https://rdrr.io/r/base/mapply.html)
  and
  [`future_.mapply()`](https://future.apply.futureverse.org/reference/future_mapply.html)
  would produce an error on `subscript out of bounds` if there were zero
  elements to iterate over.

- [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  would evaluate the input argument twice, e.g. `X` of
  [`lapply()`](https://rdrr.io/r/base/lapply.html), `.x` of
  [`purrr::map()`](https://purrr.tidyverse.org/reference/map.html), `n`
  of [`replicate()`](https://rdrr.io/r/base/lapply.html), `data` of
  [`by()`](https://rdrr.io/r/base/by.html), `.l` of
  [`crossmap::xmap()`](https://pkg.rossellhayes.com/crossmap/reference/xmap.html),
  `X` of
  [`stats::dendrapply()`](https://rdrr.io/r/stats/dendrapply.html), and
  the first iteration argument of
  [`foreach()`](https://rdrr.io/pkg/foreach/man/foreach.html).

## Version 0.2.0

CRAN release: 2026-05-31

### Significant Changes

- Changed the package license to permissive Apache License (\>= 2).

### New Features

- Add support for domain-specific CRAN package **boot**,
  e.g. `res <- boot::boot(data, statistic, R = 100) |> progressify()`.

- Add support for **crossmap** `future_*()` variants,
  e.g. `y <- crossmap::future_xmap(xs, fcn) |> progressify()`.

- Add support for **furrr** 0.4.0 `*_vec()` variants:
  [`future_map_vec()`](https://pkg.rossellhayes.com/crossmap/reference/future_map_vec.html),
  [`future_map2_vec()`](https://pkg.rossellhayes.com/crossmap/reference/future_map_vec.html),
  [`future_pmap_vec()`](https://pkg.rossellhayes.com/crossmap/reference/future_map_vec.html),
  and
  [`future_imap_vec()`](https://pkg.rossellhayes.com/crossmap/reference/future_map_vec.html).

- Add support for domain-specific CRAN package **fwb**,
  e.g. `res <- fwb::fwb(data, statistic, R = 100) |> progressify()`.

- Add support for domain-specific CRAN package **lme4**,
  e.g. `res <- lme4::bootMer(fit, statistic, nsim = 100) |> progressify()`.

- Add support for
  [`purrr::imap_vec()`](https://purrr.tidyverse.org/reference/imap.html).

- Add support for domain-specific CRAN package **sandwich**,
  e.g. `v <- sandwich::vcovBS(fit) |> progressify()`.

- Add support for domain-specific CRAN package **SimDesign**,
  e.g. `res <- SimDesign::runSimulation(design, replications, generate, analyse, summarise) |> progressify()`.

## Version 0.1.0

CRAN release: 2026-04-07

This is a retake of the previous, proof-of-concept version. Starting
with this version, we are now borrowing from the **futurize** package,
which implements closely related “parallelization” transpilers.

### New Features

- Add support for map-reduce CRAN package **future.apply**,
  e.g. `y <- future.apply::future_lapply(xs, fcn) |> progressify()`.

- Add support for CRAN package **crossmap**,
  e.g. `y <- crossmap::xmap(xs, fcn) |> progressify()`.

- Add support for **purrr**,
  e.g. `y <- purrr::map(xs, fcn) |> progressify()`.

- Add support for map-reduce CRAN package **furrr**,
  e.g. `y <- furrr::future_map(xs, fcn) |> progressify()`.

- Add support for map-reduce CRAN package **foreach**,
  e.g. `y <- foreach(x = xs) %do% { fcn(x) } |> progressify()`.

- Add support for map-reduce CRAN package **doFuture**,
  e.g. `y <- foreach(x = xs) %dofuture% { fcn(x) } |> progressify()`.

- Add support for **plyr**,
  e.g. `y <- plyr::llply(xs, fcn) |> progressify()`.

- Add support for [`replicate()`](https://rdrr.io/r/base/lapply.html),
  e.g. `y <- replicate(n, rnorm(10)) |> progressify()`.

- Add support for base-R package **stats**,
  e.g. `d2 <- dendrapply(d, fcn) |> progressify()`.

- Add support for domain-specific CRAN package **partykit**,
  e.g. `y <- partykit::cforest(formula, data, ntree = 50L) |> progressify()`.

- Add
  [`progressify_supported_packages()`](https://progressify.futureverse.org/reference/progressify_supported_packages.md)
  and
  [`progressify_supported_functions()`](https://progressify.futureverse.org/reference/progressify_supported_packages.md)
  for programmatically querying which packages and functions are
  supported by
  [`progressify()`](https://progressify.futureverse.org/reference/progressify.md).

## Version 0.0.1

### New Features

- The
  [`progressify()`](https://progressify.futureverse.org/reference/progressify.md)
  function makes common map-reduce functions report on progress.
  Progress notifications are relayed, among other things.

- Add support for base R, e.g. `y <- lapply(xs, fcn) |> progressify()`.

- Add support for **purrr**, e.g. `y <- map(xs, fcn) |> progressify()`.

- Add support for **foreach**,
  e.g. `y <- foreach(x = xs) %do% { fcn(x) } |> progressify()`.

- Add support for **plyr**, e.g. `y <- llply(xs, fcn) |> progressify()`.
