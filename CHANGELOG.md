# Changelog

Notable changes to Himinbjorg, newest first. The agent and the VS Code
extension share one version. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Changed
- The repository moved to the
  [Essential-Engineers](https://github.com/Essential-Engineers/Himinbjorg)
  organisation.

### Added
- Roadmap, changelog, code of conduct, citation file, issue and pull
  request templates, and package metadata for PyPI.

## [0.6.6] - 2026-11-21

### Changed
- New screenshots of the CLI and VS Code on real click bugs.

## [0.6.5] - 2026-11-21

### Added
- Choose any model a provider serves, and configure keys and models from
  VS Code.
- The model can recall an elided tool output whole.
- An edit task that has changed nothing by half its turns is told to make
  the change.
- An investigate helper, a todo checklist and a per-provider prune mode,
  all off by default.

### Changed
- The context is kept whole on cloud models by default.

### Measured
- A 9-repetition lever ablation on a local 7B model; the midway nudge on
  click; the scout step (not better, kept off).

## [0.6.4] - 2026-11-21

### Added
- Two multi-file click features in the real-repository benchmark, and a
  cost cap.

### Changed
- A benchmark checkout gets only the history up to the task's commit.
- Context and output limits sized for cloud models.

### Fixed
- Findings of an independent code review; tool calls written as text;
  tools receive only the arguments they declare.

## [0.6.3] - 2026-11-21

### Added
- Approvals in the VS Code panel, which opens on a welcome screen.

### Fixed
- Answers cut by the output limit are finished; a missing tool argument is
  named.

## [0.6.2] - 2026-11-20

### Added
- Markdown rendering (tables, italics, rules) in the terminal and the
  panel.

### Fixed
- "Review my uncommitted changes": read-only git, no empty answers.

## [0.6.1] - 2026-11-20

### Added
- Benchmark of real click bugs with Claude Haiku, graded by the
  maintainers' tests.

### Fixed
- grep uses extended regex and reports an invalid pattern.

## [0.6.0] - 2026-11-20

### Added
- First-run setup, and a gateway run for an installed himin.
- Redesigned VS Code panel that can set up and start the gateway.

## [0.5.0] - 2026-11-20

### Added
- Saved sessions and an on-disk undo journal; `--resume`.
- `himin doctor`.
- Install with pipx; cloud-only mode.
- SWE-bench Verified subset and an opencode comparison.
- Landlock sandbox, output redaction, sandboxed git tool.
- CI on Python 3.11 to 3.14, tag-driven releases, Dependabot.

## [0.1.0] - 2026-11-15

### Added
- First release: the token-efficient coding agent on Bifrost, the editor
  server and the VS Code extension.

[Unreleased]: https://github.com/Essential-Engineers/Himinbjorg/compare/v0.6.6...HEAD
[0.6.6]: https://github.com/Essential-Engineers/Himinbjorg/compare/v0.6.5...v0.6.6
[0.6.5]: https://github.com/Essential-Engineers/Himinbjorg/compare/v0.6.4...v0.6.5
[0.6.4]: https://github.com/Essential-Engineers/Himinbjorg/compare/v0.6.3...v0.6.4
[0.6.3]: https://github.com/Essential-Engineers/Himinbjorg/compare/v0.6.2...v0.6.3
[0.6.2]: https://github.com/Essential-Engineers/Himinbjorg/compare/v0.6.1...v0.6.2
[0.6.1]: https://github.com/Essential-Engineers/Himinbjorg/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/Essential-Engineers/Himinbjorg/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/Essential-Engineers/Himinbjorg/compare/v0.1.0...v0.5.0
[0.1.0]: https://github.com/Essential-Engineers/Himinbjorg/releases/tag/v0.1.0
