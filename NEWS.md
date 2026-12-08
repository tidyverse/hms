<!-- NEWS.md is maintained by https://fledge.cynkra.com, contributors should not edit this file -->

# hms 1.1.4.9030

## Features

### ci

- Delete a PR's head branch once the PR is closed (https://github.com/cynkra/cynkratemplate/issues/169).

  From https://github.com/cynkra/cynkratemplate/commit/70dc358d85e0353c36d4b9c1eb74d76a9bb1622f.

  Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  Staged-in: https://github.com/krlmlr/hms/commit/a0ee2279017010353792500ddf081c56027b0546

### ci

- Build the source tarball once per check run, check that file, and upload it (https://github.com/cynkra/cynkratemplate/issues/162).

  From https://github.com/cynkra/cynkratemplate/commit/68604c08be50ce55d9323a04535c58e20ce48e2f.

  Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  Staged-in: https://github.com/krlmlr/hms/commit/247df549457009da1a6e8be1423701f99de49b0d

### ci

- Render the README by default, with `false` to opt out (https://github.com/cynkra/cynkratemplate/issues/153).

  From https://github.com/cynkra/cynkratemplate/commit/c2f5a4897aefe3c549aa0339dd8f2e6eb264c164.

  Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  Staged-in: https://github.com/krlmlr/hms/commit/46fd250cb717940f81466cc07fe277c1fccfb2c0

## Chore

- Tidy DESCRIPTION with usethis::use_tidy_description().

  Claude-Session: https://claude.ai/code/session_01Hr1rd66LQMzkECnwuMqg3X

  Staged-in: https://github.com/krlmlr/hms/pull/18

## Continuous integration

- Accept snapshots even when the package masks base functions (https://github.com/cynkra/cynkratemplate/issues/174).

  From https://github.com/cynkra/cynkratemplate/commit/20697980d741596fe7d02d1baf9563dc96f85130.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  Staged-in: https://github.com/krlmlr/hms/commit/dca3d8b1696ae98c1910e96cce335a1fe0a4fed9

- Remove reverse dependencies recursively before checking (https://github.com/cynkra/cynkratemplate/issues/173).

  From https://github.com/cynkra/cynkratemplate/commit/a97b3a52619ab1f64149ec33eb4b11ec282526e5.

  Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  Staged-in: https://github.com/krlmlr/hms/commit/16697ae0c5411fd2d30744334b1f3f92511d6876

- Move the common actions to their latest major versions (https://github.com/cynkra/cynkratemplate/issues/171).

  From https://github.com/cynkra/cynkratemplate/commit/57432b7ee34e2950bae656e165b26b96236a200d.

  Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  Staged-in: https://github.com/krlmlr/hms/commit/a6005890c8670c1cf2567cea6a1355523e914ad2

- Call the shared tarball actions at `@main` (https://github.com/cynkra/cynkratemplate/issues/167).

  From https://github.com/cynkra/cynkratemplate/commit/c476eb732f3b9d2dc386cacff76aecd055c6ecef.

  Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  Staged-in: https://github.com/krlmlr/hms/commit/5397ea5b8b61772f763af5e5ee9d53e76efc519e

- Skip checks for documentation-only pull requests (https://github.com/cynkra/cynkratemplate/issues/101).

  From https://github.com/cynkra/cynkratemplate/commit/f9a6eea8eda08c44621cd2df1ebd90f5a69cd1c8.

  Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  Staged-in: https://github.com/krlmlr/hms/commit/9619022e1216252c5e38b9cc7f41a645729e2b35

- Check pull requests against release branches (https://github.com/cynkra/cynkratemplate/issues/163).

  From https://github.com/cynkra/cynkratemplate/commit/f158c527768fd1218518def0d550c926d924eff4.

  Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
  Claude-Session: https://claude.ai/code/session_01Hr1rd3asJu3Hf5g1358trq
  Staged-in: https://github.com/krlmlr/hms/commit/4ff11a53980eb5609bcec19d34720a55826e0558


# hms 1.1.4.9029

## Chore

- Auto-update from GitHub Actions (#244).


# hms 1.1.4.9028

## Chore

- Auto-update from GitHub Actions (#241).


# hms 1.1.4.9027

## Chore

- Auto-update from GitHub Actions (#239).


# hms 1.1.4.9026

## Chore

- Auto-update from GitHub Actions (#237).

## Continuous integration

- Run coverage checks after pkgdown push.

## Uncategorized

- Feat(ci): Render `README.md` and `index.md` in CI (cynkra/cynkratemplate#118).


# hms 1.1.4.9025

## Documentation

- Adopt the shared README rendering configuration (@krlmlr, #230).

## fledge

- Bump version to 1.1.3.9011 (#149).

- Bump version to 1.1.3.9011 (#145).

- Bump version to 1.1.3.9011 (#146).

- Bump version to 1.1.3.9011 (#144).

- Bump version to 1.1.3.9011 (#150).

- Bump version to 1.1.3.9011 (#141).

- Bump version to 1.1.3.9011 (#139).


# hms 1.1.4.9024

## Chore

- Remove Copilot setup steps.

## Uncategorized

- Refactor(ci): Serve the actions from this repository instead of copying them (cynkra/cynkratemplate#121).

- Fix(ci): Keep the raw name expression out of the running job's step list (cynkra/cynkratemplate#119).

- Fix(fledge): Push the bump to the default branch wherever that is allowed (cynkra/cynkratemplate#117).


# hms 1.1.4.9023

## Features

### ci

- Align the `revdep2`, `revdep4` and `revdepx` subsystems with `rigraph`.

## Continuous integration

- Survive an archived CRAN package, cache revdep compiles (@krlmlr, #227).

## Uncategorized

- Ci: Fail the roxygenize step on roxygen2 warnings (#111).


# hms 1.1.4.9022

## Bug fixes

### ci

- Backport kit fixes from `rigraph`, `duckdb-r` and `dm`.


# hms 1.1.4.9021

## Continuous integration

- Wrap the commit status update into an action.

- Route ccache through one-word compiler wrappers on Unix.

- Name every step and restore the log entry `setup-pandoc` swallows.


# hms 1.1.4.9020

## Chore

- Use rlang instead of ellipsis (#106).

## Continuous integration

- Add sharded `revdep2` workflow.


# hms 1.1.4.9019

## Chore

- Auto-update from GitHub Actions (#222).

## Continuous integration

- Remove unused pr-commands workflow.

## Uncategorized

- Ci: Pass workflow context through the environment, not into script text (#102).

- Ci: Add a Windows arm64 (`windows-11-arm`) check on R-release (#99).


# hms 1.1.4.9018

- Ci: Run all smoke-test checks even when one fails (#97).


# hms 1.1.4.9017

## Continuous integration

- Lock down `format-suggest` egress (audit → block).


# hms 1.1.4.9016

## Bug fixes

### ci

- Emit empty package matrix when there are no (rev)deps.


# hms 1.1.4.9015

## Continuous integration

- Run on Ubuntu 26.04.

- Align workflows with template.


# hms 1.1.4.9014

## Chore

- Auto-update from GitHub Actions (#216).


# hms 1.1.4.9013

## Continuous integration

- Update ccache-action reference.

- Bump action version.


# hms 1.1.4.9012

- Ci: Unify fledge.yaml across cynkratemplate and fledge (#86).


# hms 1.1.4.9011

## Chore

- Add ccache to `.gitignore` and `.Rbuildignore`.

## Continuous integration

- Create snapshot update PR against correct branch.

- Add reference to `/apply-patch` workflow in commit message.

- Clarify rationale for not deploying on schedule.

- Only run fledge on pushes to main.

- Tweak fledge workflow and ccache action.


# hms 1.1.4.9010

## Continuous integration

- Cosmetics.

- Bump action versions.

- Install clang-format-21.

- Align fledge workflow.

- Harmonize.


# hms 1.1.4.9009

## Chore

- Auto-update from GitHub Actions (#206).


# hms 1.1.4.9008

## Documentation

- Update Plausible analytics snippet (@jeroenjanssens, #204).

- Add "Supported By Posit" badge to website (@jeroenjanssens, #187).


# hms 1.1.4.9007

## Chore

- Auto-update from GitHub Actions (#202).


# hms 1.1.4.9006

## Continuous integration

- Fix comment (#200).

- Tweaks (#199).

- Test all R versions on branches that start with cran- (#198).


# hms 1.1.4.9005

## Continuous integration

- Install binaries from r-universe for dev workflow (#196).


# hms 1.1.4.9004

## Continuous integration

- Fix reviewdog and add commenting workflow (#194).


# hms 1.1.4.9003

## Continuous integration

- Sync (#192).


# hms 1.1.4.9002

## Continuous integration

- Sync (#190).


# hms 1.1.4.9001

- Merge tag 'v1.1.4'.

- Sub-second value parsing accurately (@eitsupi, #127, #128).

- `is.hms()` and `as.hms()` now warn even when called indirectly (@moodymudskipper, #121, #163).

- Implement `ceiling_hms()` and `floor_hms()` (@moodymudskipper, #118, #160).

- Parsing now holds the date part fixed, removing unlikely errors during clock wraparound.

- Spring cleaning (@schochastics, #174, #175).

- Use rlang instead of ellipsis (#106).


# hms 1.1.4.9000

## fledge

- CRAN release v1.1.4 (#185).


# hms 1.1.4

## Features

- Sub-second value parsing accurately (@eitsupi, #127, #128).

- `is.hms()` and `as.hms()` now warn even when called indirectly (@moodymudskipper, #121, #163).

- Implement `ceiling_hms()` and `floor_hms()` (@moodymudskipper, #118, #160).

## Bug fixes

- Parsing now holds the date part fixed, removing unlikely errors during clock wraparound.

## Chore

- Spring cleaning (@schochastics, #174, #175).

- Use rlang instead of ellipsis (#106).


# hms 1.1.3

## Bug fixes

- Fix method consistency, checked by R-devel.

## Internal

- Use rlang instead of ellipsis (#106).


# hms 1.1.2

- Re-rendered documentation for compatibility with R-devel.


# hms 1.1.1

- Avoid blanket import for lifecycle package for compatibility with upcoming rlang.
- Establish compatibility with development version of testthat (#101, @lionel-).


# hms 1.1.0

## Breaking changes

- `"hms"` objects no longer have a common type with `character` and `numeric`. Combining such values previously threw a warning, now throws an error (#94).
- `vec_cast()` and `as_hms()` throw error instead of a warning if input can't be parsed (#68).

## Features

- New `unique.hms()` method (#98, @joethorley).
- `as_hms()` is a generic again (#81).

## Internal

- Avoid `LazyData` in `DESCRIPTION`.
- Bump required versions of ellipsis and vctrs to avoid warning during package load.
- Using lifecycle package (#94).


# hms 1.0.0

## Life cycle

- hms is now marked as "stable".

## Breaking changes

- `"hms"` objects no longer have a common type with `character` and `numeric`. Combining such values previously threw a warning, now throws an error (#94).
- `vec_cast()` and `as_hms()` now throw error instead of a warning if input can't be parsed (#68).

## Features

- `as_hms()` is a generic again (#81).
- `round_hms()` and `trunc_hms()` gain `digits` argument (#78, @hglanz).

## Bug fixes

- `as_hms()` and `vec_cast()` now correctly treat objects of class `"difftime"` with `integer` mode (#84).

## Internal

- Using lifecycle package (#94).
- hms has been re-licensed as MIT (#86).


# hms 0.5.3

- Use `vec_default_ptype2()`, remove `vec_ptype2.hms.unspecified()` (#80, @romainfrancois).
- `vec_ptype2.hms.default()` forwards to `vec_default_ptype2()` for compatibility with vctrs 0.2.1.
- Remove `as.data.frame.hms()`, handeld by vctrs.


# hms 0.5.2.9000

- Internal changes only.


# hms 0.5.2

- Work around parsing error that occurs on DST changeover dates (https://bugs.r-project.org/bugzilla/show_bug.cgi?id=16764).


# hms 0.5.1

- Lossy casts from `character` vectors to `hms` now also trigger a warning if the cast succeeds in the first element of the vector but fails for other elements.


# hms 0.5.0

## Breaking changes

- Now based on vctrs >= 0.2.0 (#61). This adds support for `vec_cast()` and `vec_ptype2()`. Some operations (such as subset assignment) are now stricter. The `new_hms()` constructor permits safe construction of `hms` objects from a numeric vector.

- The new `is_hms()` deprecates the existing `is.hms()`. `as.hms()` is deprecated in favor of `vec_cast()` or the new `as_hms()` (which is just a thin wrapper around `vec_cast()`).

## Printing

- Always show seconds in a pillar if they are different from zero (#54).

- Values with nonzero hours, seconds and split-seconds are now displayed correctly in tibbles (#56), even with a very small distance to the full second (#64).

## Internal

- Don't test colored output on CRAN.
- Correct reference link on r4ds (#58, @evanhaldane).


# hms 0.4.2

- Adapted tests to pillar 1.2.1.


# hms 0.4.1

- Preserve `NA` when converting to `character` (#51, @jeroen).
- Adapted tests to pillar 1.1.0.


# hms 0.4.0

## Breaking changes

- `as.hms.POSIXt()` now defaults to the current time zone, the previous default was `"UTC"` and can be restored by calling `pkgconfig::set_config("hms::default_tz", "UTC")`.

## New features

- Pillar support, will display `hms` columns in tibbles in color on terminals
  that support it (#43).
- New `round_hms()` and `trunc_hms()` for rounding or truncating to a given multiple of seconds (#31).
- New `parse_hms()` and `parse_hm()` to parse strings in "HH:MM:SS" and "HH:MM" formats (#30).
- `as.hms.POSIXt()` gains `tz` argument, default `"UTC"` (#28).
- `as.hms.character()` and `parse_hms()` accept fractional seconds (#33).

## Bug fixes

- `hms()` now works correctly if all four components (days, hours, minutes, seconds) are passed (#49).
- `hms()` creates a zero-length object of class `hms` that prints as `"hms()"`.
- `hms(integer())` and `as.hms(integer())` both work and are identical to `hms()`.
- Values with durations of over 10000 hours are now printed correctly (#48).
- `c()` now returns a hms (#41, @qgeissmann).

## Documentation and error messages

- Fix and enhance examples in `?hms`.
- Documentation is in Markdown format now.
- Improved error message if calling `hms()` with a character argument (#29).


# hms 0.3

- Fix `lubridate` test for compatibility with 1.6.0 (#23, @vspinu).
- NA values are formatted as `NA` (#22).


# hms 0.2

Minor fixes and improvements.

- Subsetting keeps `hms` class (#16).
- `format.hms()` right-justifies the output by padding with spaces from the left, `as.character.hms()` remains unchanged.
- Times larger than 24 hours or with split seconds are now formatted correctly (#12, #13).
- Sub-second part is printed with up to six digits, for even smaller values trailing zeros are shown (#17).


# hms 0.1

First CRAN release.

- Values are stored as a numeric vector that contains the number of seconds
  since midnight.
    - Inherits from `difftime` class.
    - Updating units is a no-op, anything different from `"secs"` issues a warning.
- Supports construction from time values, coercion to and from various data
  types, and formatting.
    - Conversion from numeric treats input as seconds.
    - Negative times are formatted with a leading `-`.
- Can be used as a regular column in a data frame.
- Full test coverage.
    - Test for arithmetic with `Date`, `POSIXt` and `hms` classes.
    - Test basic compatibility with `lubridate` package (#5).
- Interface:
    - `hms()` (with rigorous argument checks)
    - `as.hms()` for `character`, `numeric`, `POSIXct` and `POSIXlt`
    - `as.xxx.hms()` for `character`, `numeric` (implicitly), `POSIXct` and
      `POSIXlt`
    - `is.hms()`
    - `as.data.frame.hms()` (forwards to `as.data.frame.difftime()`)
    - `format.hms()`
    - `print.hms()` (returns unchanged input invisibly)
