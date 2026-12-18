# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.0] - 2026-12-18

### Added

- The attribute `key` of a `yaml-value` region, which gives the text of the key holding the value.
  A consumer that separates the values by their key no longer parses the source again.

### Changed

- The case `display-math-blank-lines-around` holds a neutral formula instead of a symbol from
  the notation of a consumer. The formula keeps its length, so the regions of the case and the
  syntax stay the same.

## [0.1.0] - 2026-11-11

### Changed

- The packaged Obsidian syntax follows the reading observed in Obsidian 1.15.0, and every
  Markdown case records that observation. Six readings change:
  - a wikilink runs to its first closing, its destination possibly holding brackets;
  - an escaped alias separator still separates the alias of a wikilink;
  - a narrower run closes a code span when no run of the opening width follows;
  - a link prevails over a code span crossing its text;
  - a code span inside the text of a link holds its brackets;
  - a blank line keeps display mathematics open, and an unclosed display delimiter opening a
    line opens a formula running to the end of its container.
- The command `merismos observe` names the folder of the vault by the option `--output-dir`,
  which replaces the second positional argument. It replaces an existing checklist, which may
  hold ticked cases, only with the new option `--force`, and otherwise exits 2 without writing.

### Added

- The syntax keys `code_span_shorter_closing`, `code_span_over_links`,
  `math.display_unclosed_runs_to_end` and `links.wikilink.escaped_separator`, which keep the
  CommonMark readings available.
- Fourteen Markdown cases.
