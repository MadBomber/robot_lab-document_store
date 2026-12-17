## [Unreleased]

### Changed

- Requires `robot_lab` 0.6.3 or newer (adds the `RobotLab::Delegate` tool and binds each tool in a robot's `local_tools` to that robot on every run).

### Fixed

- **Lazy fastembed model initialisation is now thread-safe.** Concurrent first calls to `store` load the model exactly once; a dedicated mutex guards only the initialisation and is never held while embedding.
- **Search scores are clamped to `0.0..1.0`** on both the dense and fallback paths. Previously a floating-point overshoot (e.g. `1.0000000000000002`) or a negative dense cosine could escape the documented range.
- Code comments no longer describe the fallback embedder as TF-IDF — it is plain L2-normalised term frequency with no IDF weighting (algorithm unchanged).
- Documentation corrected against the code: fastembed is a runtime dependency (not optional), the model download is ~130 MB (not ~23 MB), fastembed link, example scores, stemmer table, Ractor sharing (unsupported), chunking snippet, and copyright year (2026) in README and `mkdocs.yml`.

## [0.6.1] - 2026-11-19

### Changed

- **Minimum Ruby raised to 4.0.9.** `required_ruby_version` is now `>= 4.0.9` (was `>= 3.2.0`), and a `.ruby-version` file pins development to 4.0.9.
- **Requires `robot_lab ~> 0.6`** (was `~> 0.3.0`). Verified against robot_lab 0.6.1 and ruby_llm 2.2.3; no code changes were needed.

## [0.2.8] - 2026-09-09

Released in lockstep with `robot_lab` core v0.2.8: this gem now resolves the released core gem from RubyGems instead of the local sibling checkout (local-path development remains available via `BUNDLE_GEMFILE=Gemfile.local`). Also in this release: `cosine_similarity` split during the reek pass (remaining sites annotated), and gem lifecycle tasks moved to asgard.

### Added
- `.loki` Asgard task file: `test`, `rubocop`, `rubocop_fix`, `flog`, `flay`, `quality`, `build`, `install`, `release`, and `console` tasks via the Asgard task runner
- `flay_check` Rake task: structural code duplication gate (mass threshold 50); integrated into the `quality` Rake task
- `flay` and `minitest-reporters` gems added to development dependencies
- `test_output.txt`, `flay_output.txt`, `flog_output.txt`, and `rubocop_output.txt` added to `.gitignore`

### Changed
- `test/test_helper.rb`: test output redirected to `test_output.txt` via `$stdout` reassignment; `TerminalSummaryReporter` prints a single PASS/FAIL summary line to the terminal
- `Rakefile`: `rubocop` and `rubocop_fix` tasks removed (now owned by Asgard); `flay_check` integrated into the `quality` gate

## [0.2.1] - 2026-05-19

### Added
- Full test suite covering fastembed path, TF-IDF fallback path, and cosine edge cases (27 tests, 44 assertions)
- SimpleCov branch coverage with thresholds (line: 95%, branch: 75%)
- `quality` Rake task: runs tests + coverage, RuboCop, and Flog in sequence
- Complete RBS type signatures in `sig/robot_lab/document_store.rbs`
- Example script `examples/01_basic_usage.rb` with companion Markdown documents

### Changed
- Development dependencies moved from gemspec to Gemfile (per `Gemspec/DevelopmentDependencies` cop)
- Example renamed from `26_document_store.rb` to `01_basic_usage.rb`
- Version synchronized with robot_lab core 0.2.1

### Fixed
- Model name in README and docs corrected to `BAAI/bge-small-en-v1.5` (was incorrectly listed as `bge-base`)
- `register_extension` call guarded with `defined?(RobotLab) && RobotLab.respond_to?(:register_extension)` so the file loads safely without robot_lab core
- Instance variable `@fastembed_model` renamed from `@model` to eliminate shadowing risk
- `FASTEMBED_AVAILABLE` constant moved into `DocumentStore` class (was at module level)
- `STOP_WORDS` constant moved before `private` keyword (was defined after it)
- `sparse_cosine` parameter names corrected to `vec_a`/`vec_b`; uses `each_value` for the second vector

## [0.1.0] - 2026-05-07

- Initial release
