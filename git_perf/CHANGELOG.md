# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.22.1](https://github.com/kaihowl/git-perf/compare/git-perf-v0.22.0...git-perf-v0.22.1) - 2026-12-27

### Added

- *(audit)* read separate_by per measurement from .gitperfconfig ([#774](https://github.com/kaihowl/git-perf/pull/774))

### Other

- *(deps)* bump rust-toolchain from 1.100.1 to 1.101.0 ([#800](https://github.com/kaihowl/git-perf/pull/800))
- *(deps)* bump cargo-dependencies and adapt to sysinfo 0.40 ([#789](https://github.com/kaihowl/git-perf/pull/789))
- *(deps)* bump the cargo-dependencies group across 1 directory with 10 updates ([#769](https://github.com/kaihowl/git-perf/pull/769))

## [0.22.0](https://github.com/kaihowl/git-perf/compare/git-perf-v0.21.0...git-perf-v0.22.0) - 2026-08-16

### Added

- *(git_perf)* add study command for pre-merge benchmark COV tuning ([#728](https://github.com/kaihowl/git-perf/pull/728))
- *(audit)* implement Phase 2 change point warning ([#697](https://github.com/kaihowl/git-perf/pull/697))
- *(audit)* add CoV flagging with --max-cov threshold ([#696](https://github.com/kaihowl/git-perf/pull/696))
- *(config)* add [environment] and [defaults] config sections for auto metadata ([#692](https://github.com/kaihowl/git-perf/pull/692))

### Fixed

- *(git_perf)* serialize local git push to fix concurrent-push corruption ([#749](https://github.com/kaihowl/git-perf/pull/749))
- *(config)* handle measurement names with special chars in config lookup ([#709](https://github.com/kaihowl/git-perf/pull/709))
- *(git)* eliminate panic, make notes-append lockable, fix wait-status capture
- *(git)* re-enable --no-separator for git notes append ([#691](https://github.com/kaihowl/git-perf/pull/691))

### Other

- *(deps)* bump the cargo-dependencies group across 1 directory with 8 updates ([#751](https://github.com/kaihowl/git-perf/pull/751))
- *(git_perf)* bump rust-toolchain to 1.97.1 and fix clippy lint ([#750](https://github.com/kaihowl/git-perf/pull/750))
- *(deps)* bump the cargo-dependencies group across 1 directory with 4 updates ([#741](https://github.com/kaihowl/git-perf/pull/741))
- *(ci)* increase add_measurements base case from 1 to 10 items ([#733](https://github.com/kaihowl/git-perf/pull/733))
- *(ci)* replace subprocess report-benchmark with in-process Criterion benchmark ([#724](https://github.com/kaihowl/git-perf/pull/724))
- *(ci)* improve reliability of add_measurement/1 benchmark ([#720](https://github.com/kaihowl/git-perf/pull/720))
- *(git)* verify no-op execute_notes_operation skips upstream push ([#719](https://github.com/kaihowl/git-perf/pull/719))
- *(ci)* replace subprocess add-benchmark with in-process Criterion benchmark ([#704](https://github.com/kaihowl/git-perf/pull/704))
- *(deps)* bump the cargo-dependencies group with 2 updates ([#702](https://github.com/kaihowl/git-perf/pull/702))
- *(git)* document reftable lock coverage, fix arm order and comment typo ([#703](https://github.com/kaihowl/git-perf/pull/703))
- *(git)* batch note content fetching for size --detailed command ([#689](https://github.com/kaihowl/git-perf/pull/689))

## [0.21.0](https://github.com/kaihowl/git-perf/compare/git-perf-v0.20.0...git-perf-v0.21.0) - 2026-05-24

### Added

- *(git_perf)* add --since/--until date filtering to audit and report ([#674](https://github.com/kaihowl/git-perf/pull/674))

### Fixed

- *(ci)* fix doc-tests, add rust-cache to report job, and disable fail-fast in compat
- *(git)* handle packed-refs.lock contention and eliminate cleanup panics ([#685](https://github.com/kaihowl/git-perf/pull/685))
- *(git_perf)* resolve clippy warning from Rust 1.95.0 toolchain bump ([#682](https://github.com/kaihowl/git-perf/pull/682))

### Other

- *(deps)* bump the cargo-dependencies group across 1 directory with 8 updates ([#681](https://github.com/kaihowl/git-perf/pull/681))
- *(status)* batch git process spawning in status command ([#671](https://github.com/kaihowl/git-perf/pull/671))

## [0.20.0](https://github.com/kaihowl/git-perf/compare/git-perf-v0.19.0...git-perf-v0.20.0) - 2026-04-05

### Added

- *(audit)* add --separate-by option for grouped auditing ([#586](https://github.com/kaihowl/git-perf/pull/586))

### Other

- *(deps)* bump the cargo-dependencies group with 3 updates ([#666](https://github.com/kaihowl/git-perf/pull/666))
- *(deps)* bump the cargo-dependencies group with 4 updates ([#661](https://github.com/kaihowl/git-perf/pull/661))
- *(deps)* bump the cargo-dependencies group with 3 updates ([#655](https://github.com/kaihowl/git-perf/pull/655))

## [0.19.0](https://github.com/kaihowl/git-perf/compare/git-perf-v0.18.3...git-perf-v0.19.0) - 2026-03-14

### Added

- make confidence_threshold user configurable ([#650](https://github.com/kaihowl/git-perf/pull/650))
- add changepoints config to detailed config output ([#649](https://github.com/kaihowl/git-perf/pull/649))
- add min_absolute_deviation ([#647](https://github.com/kaihowl/git-perf/pull/647))
- *(cli)* add status and reset commands ([#589](https://github.com/kaihowl/git-perf/pull/589))
- *(audit)* show aggregation method in audit output ([#618](https://github.com/kaihowl/git-perf/pull/618))
- *(reporting)* add commit author and title to change point hover text ([#599](https://github.com/kaihowl/git-perf/pull/599))

### Other

- *(deps)* bump the cargo-dependencies group across 1 directory with 9 updates ([#654](https://github.com/kaihowl/git-perf/pull/654))
- *(deps)* bump the cargo-dependencies group with 6 updates ([#646](https://github.com/kaihowl/git-perf/pull/646))
- *(deps)* bump the cargo-dependencies group with 4 updates ([#637](https://github.com/kaihowl/git-perf/pull/637))
- *(deps)* bump thiserror from 2.0.17 to 2.0.18 in the cargo-dependencies group ([#631](https://github.com/kaihowl/git-perf/pull/631))
- *(deps)* bump the cargo-dependencies group with 2 updates ([#628](https://github.com/kaihowl/git-perf/pull/628))
- *(deps)* bump the cargo-dependencies group with 4 updates ([#621](https://github.com/kaihowl/git-perf/pull/621))
- *(deps)* bump the cargo-dependencies group across 1 directory with 4 updates ([#616](https://github.com/kaihowl/git-perf/pull/616))

## [0.18.3](https://github.com/kaihowl/git-perf/compare/git-perf-v0.18.2...git-perf-v0.18.3) - 2026-01-02

### Fixed

- skipping audit due to missing history is info and not error ([#592](https://github.com/kaihowl/git-perf/pull/592))

### Other

- *(deps)* bump the cargo-dependencies group with 2 updates ([#596](https://github.com/kaihowl/git-perf/pull/596))

## [0.18.2](https://github.com/kaihowl/git-perf/compare/git-perf-v0.18.1...git-perf-v0.18.2) - 2025-12-30

### Added

- *(git-perf)* add commit title/author for hover ([#578](https://github.com/kaihowl/git-perf/pull/578))
- committish support, ImportOptions, and non-head docs ([#545](https://github.com/kaihowl/git-perf/pull/545))
- *(reporting)* multi-section dashboard templates with config module ([#503](https://github.com/kaihowl/git-perf/pull/503))
- rename detect-changes to show-changes ([#549](https://github.com/kaihowl/git-perf/pull/549))
- *(change_point)* add PELT detection with epochs, enrichment, CLI, and visualization ([#474](https://github.com/kaihowl/git-perf/pull/474))
- *(reporting)* add HTML template support for customizable reports ([#502](https://github.com/kaihowl/git-perf/pull/502))

### Fixed

- *(ci)* resolve 500 error and add --dry-run flag ([#501](https://github.com/kaihowl/git-perf/pull/501))

### Other

- *(test)* adopt isolated setup helpers across tests ([#583](https://github.com/kaihowl/git-perf/pull/583))
- isolate test setup of test_audit_multiple_with_no_measurements ([#582](https://github.com/kaihowl/git-perf/pull/582))
- clean up git perf asserts and migrate to new harness ([#570](https://github.com/kaihowl/git-perf/pull/570))
- *(bash_tests)* interleave stdout and stderr for proper output ordering ([#572](https://github.com/kaihowl/git-perf/pull/572))
- *(deps)* bump the cargo-dependencies group with 2 updates ([#547](https://github.com/kaihowl/git-perf/pull/547))
- use glob_test for stable glob-based test names ([#554](https://github.com/kaihowl/git-perf/pull/554))
- use rstest to run bashtests as separate tests ([#552](https://github.com/kaihowl/git-perf/pull/552))
- *(logging)* show correct logging messages for change point detection ([#548](https://github.com/kaihowl/git-perf/pull/548))
- *(git_perf)* add zero min_measurements audit tests; fix NaN display in stats ([#538](https://github.com/kaihowl/git-perf/pull/538))
- *(deps)* bump rust-toolchain from 1.91.1 to 1.92.0 ([#537](https://github.com/kaihowl/git-perf/pull/537))
- *(clippy)* drop index_slicing lint; add must_use, pattern matching ([#525](https://github.com/kaihowl/git-perf/pull/525))
- *(reporting)* use markers for change points instead of vertical lines ([#523](https://github.com/kaihowl/git-perf/pull/523))
- *(git)* expand mutation tests for size_ops; exclude test_helpers.rs ([#507](https://github.com/kaihowl/git-perf/pull/507))
- *(defaults)* centralize default config values and remove magic numbers ([#511](https://github.com/kaihowl/git-perf/pull/511))
- clean up test helpers for hermiticity ([#496](https://github.com/kaihowl/git-perf/pull/496))
- fix non hermetic test_gather_global_settings test ([#495](https://github.com/kaihowl/git-perf/pull/495))
- remove unused imports ([#494](https://github.com/kaihowl/git-perf/pull/494))
- fix missing canonicalization of paths for macOS ([#493](https://github.com/kaihowl/git-perf/pull/493))
- clarify minimum measurement requirement ([#489](https://github.com/kaihowl/git-perf/pull/489))

## [0.18.1](https://github.com/kaihowl/git-perf/compare/git-perf-v0.18.0...git-perf-v0.18.1) - 2025-11-15

### Added

- *(config)* add git-perf config command (list, json, validate) ([#451](https://github.com/kaihowl/git-perf/pull/451))
- *(git_size)* add shallow clone detection and warning in size measurement ([#469](https://github.com/kaihowl/git-perf/pull/469))
- *(reporting)* support multiple split keys for grouping measurements ([#461](https://github.com/kaihowl/git-perf/pull/461))
- *(size)* sync read-branch with pending writes for accurate measurements ([#454](https://github.com/kaihowl/git-perf/pull/454))
- *(cli)* add regex filter for audit and report (OR, anchored) ([#445](https://github.com/kaihowl/git-perf/pull/445))
- *(cli)* size subcommand (phases 1-3 complete) ([#446](https://github.com/kaihowl/git-perf/pull/446))
- *(cli)* allow multiple -m flags for bump-epoch command ([#441](https://github.com/kaihowl/git-perf/pull/441))
- *(ci)* CI benchmark + import integration (sample bench) ([#439](https://github.com/kaihowl/git-perf/pull/439))
- *(cli)* add import command for JUnit XML and Criterion JSON ([#437](https://github.com/kaihowl/git-perf/pull/437))
- *(converters)* implement and complete import-test benchmark phase ([#434](https://github.com/kaihowl/git-perf/pull/434))
- *(parsers)* Phase 1 complete: JUnit XML and Criterion JSON parsers ([#433](https://github.com/kaihowl/git-perf/pull/433))
- *(units)* implement parse and auto-scale units in audit output ([#428](https://github.com/kaihowl/git-perf/pull/428))
- *(audit)* show summaries on skip with sparkline ([#429](https://github.com/kaihowl/git-perf/pull/429))
- CSV header and unit column in long-format export ([#425](https://github.com/kaihowl/git-perf/pull/425))
- *(report)* render unit-aware names and axis labels in HTML reports (phase 3) ([#423](https://github.com/kaihowl/git-perf/pull/423))
- *(audit)* display head/tail mean with unit and thousands separators ([#422](https://github.com/kaihowl/git-perf/pull/422))
- *(audit)* display measurement units in audit output (phase 2) ([#420](https://github.com/kaihowl/git-perf/pull/420))
- *(config)* add measurement unit configuration support (phase 1) ([#419](https://github.com/kaihowl/git-perf/pull/419))
- *(audit)* unify per-measurement config resolution and CLI precedence ([#405](https://github.com/kaihowl/git-perf/pull/405))
- *(audit)* sparkline for all measurements in skip and normal audits ([#408](https://github.com/kaihowl/git-perf/pull/408))

### Fixed

- handle zero tail median in audit ([#458](https://github.com/kaihowl/git-perf/pull/458))
- *(audit)* show threshold note only when audit would fail without it ([#468](https://github.com/kaihowl/git-perf/pull/468))
- *(git_interop)* filter out empty lines when parsing refs ([#467](https://github.com/kaihowl/git-perf/pull/467))
- *(git_interop)* handle unexpected output format in get_refs ([#466](https://github.com/kaihowl/git-perf/pull/466))
- *(audit)* handle NaN safely in direction arrow computation ([#409](https://github.com/kaihowl/git-perf/pull/409))

### Other

- *(tests)* centralize hermetic test setup with shared helpers ([#465](https://github.com/kaihowl/git-perf/pull/465))
- *(git)* add unit tests for size_ops.rs (get_repo_stats, get_notes_size) ([#464](https://github.com/kaihowl/git-perf/pull/464))
- *(audit)* remove #[allow(clippy::too_many_arguments)] attribute ([#457](https://github.com/kaihowl/git-perf/pull/457))
- localize temp ref with ReadBranchGuard and size_ops ([#456](https://github.com/kaihowl/git-perf/pull/456))
- *(size)* batch OIDs to git cat-file to reduce spawns ([#449](https://github.com/kaihowl/git-perf/pull/449))
- *(test)* centralize test helpers into shared module ([#438](https://github.com/kaihowl/git-perf/pull/438))
- hermetic git env for tests; remove CI git config steps ([#435](https://github.com/kaihowl/git-perf/pull/435))
- *(dependencies)* move criterion to dev-dependencies in Cargo.toml ([#436](https://github.com/kaihowl/git-perf/pull/436))
- add mutation testing analysis and tests for git_interop ([#410](https://github.com/kaihowl/git-perf/pull/410))
- *(deps)* upgrade plotly from 0.8.3 to 0.13.5 and update related dependencies ([#396](https://github.com/kaihowl/git-perf/pull/396))

## [0.18.0](https://github.com/kaihowl/git-perf/compare/git-perf-v0.17.2...git-perf-v0.18.0) - 2025-10-05

### Added

- *(cli)* add optional remote parameter to push command ([#375](https://github.com/kaihowl/git-perf/pull/375))
- merge prune functionality into remove command ([#370](https://github.com/kaihowl/git-perf/pull/370))
- *(cli)* add list-commits command, cleanup orphaned gh-pages reports with safety confirmations, scheduled cleanup workflow, and comprehensive testing & documentation ([#353](https://github.com/kaihowl/git-perf/pull/353))
- add support for git 2.43.0 by using git symbolic-ref ([#355](https://github.com/kaihowl/git-perf/pull/355))
- [**breaking**] Fix global settings inconsistency ([#292](https://github.com/kaihowl/git-perf/pull/292))
- implement summarize measurement for csv  ([#276](https://github.com/kaihowl/git-perf/pull/276))
- MAD dispersion method ([#261](https://github.com/kaihowl/git-perf/pull/261))

### Fixed

- *(reporting)* improve error message when no commits are found and add test for empty repository ([#348](https://github.com/kaihowl/git-perf/pull/348))
- *(config)* ensure non-inline tables are created in empty config files ([#306](https://github.com/kaihowl/git-perf/pull/306))
- *(audit)* add measurement name header for insufficient data messages and include tests ([#300](https://github.com/kaihowl/git-perf/pull/300))
- only show finite z-scores ([#259](https://github.com/kaihowl/git-perf/pull/259))

### Other

- *(mutation)* add tests for critical missed mutants ([#392](https://github.com/kaihowl/git-perf/pull/392))
- resolve clippy warnings for code quality improvements ([#383](https://github.com/kaihowl/git-perf/pull/383))
- *(git)* move concurrent modification error handling to push retry logic ([#377](https://github.com/kaihowl/git-perf/pull/377))
- remove outdated TODO comment in update_read_branch function ([#376](https://github.com/kaihowl/git-perf/pull/376))
- remove outdated TODO comment in reporting module ([#374](https://github.com/kaihowl/git-perf/pull/374))
- *(filter)* express measurement filters using subset relation semantics ([#372](https://github.com/kaihowl/git-perf/pull/372))
- *(report)* add comprehensive output validation and improved existing tests ([#368](https://github.com/kaihowl/git-perf/pull/368))
- *(git_interop)* improve authorization header verification in test_customheader_pull ([#365](https://github.com/kaihowl/git-perf/pull/365))
- *(reporting,serialization)* add comprehensive unit tests for coverage improvement ([#354](https://github.com/kaihowl/git-perf/pull/354))
- *(git)* move get_repository_root from high-level to low-level module ([#340](https://github.com/kaihowl/git-perf/pull/340))
- *(reporting)* replace TODO with explanatory comment for axis reversal ([#338](https://github.com/kaihowl/git-perf/pull/338))
- *(data)* extract key-value filtering logic into reusable utility method ([#337](https://github.com/kaihowl/git-perf/pull/337))
- replace TODO comments with explanatory NOTE comments ([#336](https://github.com/kaihowl/git-perf/pull/336))
- *(stats)* move sigma threshold check to is_significant method and add boundary tests ([#335](https://github.com/kaihowl/git-perf/pull/335))
- *(audit)* improve test clarity for relative deviation calculation  ([#334](https://github.com/kaihowl/git-perf/pull/334))
- *(audit)* improve test coverage and add core audit logic tests ([#316](https://github.com/kaihowl/git-perf/pull/316))
- *(reporting)* clarify axis reversal limitation in plotly-rs 0.8.3 ([#317](https://github.com/kaihowl/git-perf/pull/317))
- add weekly mutation testing with comprehensive coverage ([#299](https://github.com/kaihowl/git-perf/pull/299))
- *(data)* centralize data structures by moving Commit to data.rs ([#313](https://github.com/kaihowl/git-perf/pull/313))
- *(git_interop)* abstract common git notes operations into execute_notes_operation ([#312](https://github.com/kaihowl/git-perf/pull/312))
- remove outdated TODO #96 comment about no-separator option ([#308](https://github.com/kaihowl/git-perf/pull/308))
- *(git)* update minimum git version to 2.46.0 with explanation ([#307](https://github.com/kaihowl/git-perf/pull/307))
- Remove deprecated TODOs and clean up test scripts ([#295](https://github.com/kaihowl/git-perf/pull/295))
- *(config)* implement hierarchical configuration system ([#287](https://github.com/kaihowl/git-perf/pull/287))
- Simplify manpage versioning ([#291](https://github.com/kaihowl/git-perf/pull/291))
- migrate to nextest ([#280](https://github.com/kaihowl/git-perf/pull/280))
- proper version check for manpage docs ([#286](https://github.com/kaihowl/git-perf/pull/286))
- MAD documentation ([#263](https://github.com/kaihowl/git-perf/pull/263))
- manpage generation with clap_markdown ([#269](https://github.com/kaihowl/git-perf/pull/269))
- *(cli)* clarify that remove only affects published measurements ([#344](https://github.com/kaihowl/git-perf/pull/344))
- *(cli)* clarify that remove only affects published measurements ([#343](https://github.com/kaihowl/git-perf/pull/343))
- Add MAD dispersion method documentation and improve CLI help ([#272](https://github.com/kaihowl/git-perf/pull/272))

## [0.17.2](https://github.com/kaihowl/git-perf/compare/git-perf-v0.17.1...git-perf-v0.17.2) - 2025-08-23

### Added

- allow ignoring relative median differences ([#255](https://github.com/kaihowl/git-perf/pull/255))

### Fixed

- ad missing repository key in git_perf_cli_types ([#251](https://github.com/kaihowl/git-perf/pull/251))

## [0.17.1](https://github.com/kaihowl/git-perf/compare/git-perf-v0.17.0...git-perf-v0.17.1) - 2025-08-18

### Fixed

- retry on bad object ([#250](https://github.com/kaihowl/git-perf/pull/250))

## [0.17.0](https://github.com/kaihowl/git-perf/compare/git-perf-v0.16.0...git-perf-v0.17.0) - 2025-08-15

### Added

- shorten audit output and 100% more emojis ([#240](https://github.com/kaihowl/git-perf/pull/240))
- hack some ascii sparklines in the output ([#233](https://github.com/kaihowl/git-perf/pull/233))
- support auditing multiple metrics ([#229](https://github.com/kaihowl/git-perf/pull/229))
- add z-score and direction decorator ([#226](https://github.com/kaihowl/git-perf/pull/226))
- add new GitError variant for empty or never pushed remote ([#175](https://github.com/kaihowl/git-perf/pull/175))
- generate man page with build ([#156](https://github.com/kaihowl/git-perf/pull/156))

### Fixed

- remove explicit fetch output ([#238](https://github.com/kaihowl/git-perf/pull/238))
- improve locale handling in compatibility tests ([#237](https://github.com/kaihowl/git-perf/pull/237))
- handle equality for comparison of mean correctly ([#239](https://github.com/kaihowl/git-perf/pull/239))
- properly handle concurrent fetches ([#234](https://github.com/kaihowl/git-perf/pull/234))
- typo in context error message ([#230](https://github.com/kaihowl/git-perf/pull/230))
- do not run auto maintenance when invoking git commands ([#228](https://github.com/kaihowl/git-perf/pull/228))
- use temporary read references ([#217](https://github.com/kaihowl/git-perf/pull/217))
- revert "do not use git 2.46's symref-create for broader compatibility ([#207](https://github.com/kaihowl/git-perf/pull/207))" ([#212](https://github.com/kaihowl/git-perf/pull/212))
- min version needed is 2.45.0 for git ([#208](https://github.com/kaihowl/git-perf/pull/208))
- do not use git 2.46's symref-create for broader compatibility ([#207](https://github.com/kaihowl/git-perf/pull/207))
- use proper origin for git-perf ([#203](https://github.com/kaihowl/git-perf/pull/203))
- clean up badly reviewed, cursor-generated PR fallout ([#202](https://github.com/kaihowl/git-perf/pull/202))
- address clippy warnings ([#158](https://github.com/kaihowl/git-perf/pull/158))

### Other

- remove outdated todos ([#221](https://github.com/kaihowl/git-perf/pull/221))
- use consistent lifetime annotations ([#225](https://github.com/kaihowl/git-perf/pull/225))
- replace TODO by documentation ([#222](https://github.com/kaihowl/git-perf/pull/222))
- improve walk_commits implementation ([#219](https://github.com/kaihowl/git-perf/pull/219))
- remove outdated todos ([#218](https://github.com/kaihowl/git-perf/pull/218))
- remove outdated todo ([#216](https://github.com/kaihowl/git-perf/pull/216))
- remove unnecessary emptiness check ([#215](https://github.com/kaihowl/git-perf/pull/215))
- add TODOs for documentation and config improvements ([#204](https://github.com/kaihowl/git-perf/pull/204))
- remove outdated TODOs ([#201](https://github.com/kaihowl/git-perf/pull/201))
- remove outdated TODO comments in git_push_notes_ref function ([#200](https://github.com/kaihowl/git-perf/pull/200))
- remove outdated TODO comment in raw_push function ([#198](https://github.com/kaihowl/git-perf/pull/198))
- improve error messages for commit header retrieval in walk_commits function ([#197](https://github.com/kaihowl/git-perf/pull/197))
- silence noisy test output ([#195](https://github.com/kaihowl/git-perf/pull/195))
- split git module into high and low level ([#194](https://github.com/kaihowl/git-perf/pull/194))
- enhance read_config_from_file function signature ([#193](https://github.com/kaihowl/git-perf/pull/193))
- update comment in raw_push to clarify fetch behavior ([#191](https://github.com/kaihowl/git-perf/pull/191))
- simplify temporary reference creation by introducing helper function ([#190](https://github.com/kaihowl/git-perf/pull/190))
- remove outdated TODO comments in new_symbolic_write_ref ([#189](https://github.com/kaihowl/git-perf/pull/189))
- remove outdated TODO comment in raw_add_note_line_to_head ([#186](https://github.com/kaihowl/git-perf/pull/186))
- remove unnecessary explicit drop ([#187](https://github.com/kaihowl/git-perf/pull/187))
- consolidate temporary reference creation functions ([#183](https://github.com/kaihowl/git-perf/pull/183))
- implement configurable backoff policy for git operations ([#182](https://github.com/kaihowl/git-perf/pull/182))
- rename ReductionFuncIterator to MeasurementReducer for clarity ([#181](https://github.com/kaihowl/git-perf/pull/181))
- clean up and clarify outdated TODOs ([#180](https://github.com/kaihowl/git-perf/pull/180))
- enhance measurement retrieval with epoch filtering ([#179](https://github.com/kaihowl/git-perf/pull/179))
- remove outdated todo ([#178](https://github.com/kaihowl/git-perf/pull/178))
- improve error handling in config file operations ([#177](https://github.com/kaihowl/git-perf/pull/177))
- improve write_config function to return Result ([#176](https://github.com/kaihowl/git-perf/pull/176))
- add documentation for performance measurement constants in git_interop.rs ([#174](https://github.com/kaihowl/git-perf/pull/174))
- update environment variables for git command execution ([#173](https://github.com/kaihowl/git-perf/pull/173))
- remove outdated TODO comment in audit function ([#172](https://github.com/kaihowl/git-perf/pull/172))
- remove outdated TODO comments in measurement storage ([#168](https://github.com/kaihowl/git-perf/pull/168))
- remove outdated TODO comment in audit function ([#169](https://github.com/kaihowl/git-perf/pull/169))
- enhance error handling for system time retrieval in measurement storage ([#166](https://github.com/kaihowl/git-perf/pull/166))
- optimize MeasurementData creation in add_multiple function ([#167](https://github.com/kaihowl/git-perf/pull/167))
- remove TODO comment and add epoch parsing tests ([#160](https://github.com/kaihowl/git-perf/pull/160))
- clean up build script by removing unnecessary print statements ([#162](https://github.com/kaihowl/git-perf/pull/162))
- use std::sync::Once for one-time warning about duplicate keys ([#164](https://github.com/kaihowl/git-perf/pull/164))
- remove commented-out TODO in deserialize_single function ([#163](https://github.com/kaihowl/git-perf/pull/163))
