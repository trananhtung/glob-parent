# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-06-22

### Added

- Initial release.
- `glob_parent` / `glob_parent_with_options` — extract the non-magic parent of a
  glob.
- `is_glob` and `is_extglob` — the bundled glob-detection helpers.
- Faithful to the `glob-parent` npm package (and its `is-glob`/`is-extglob`
  dependencies): wildcards, brace sets, bracket classes, extglobs, escapes,
  enclosures spanning separators, and the Windows backslash flip. Zero dependencies;
  `#![no_std]`.

[0.1.0]: https://github.com/trananhtung/glob-parent/releases/tag/v0.1.0
