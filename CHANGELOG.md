# Changelog
All notable changes to this project will be documented in this file. See [conventional commits](https://www.conventionalcommits.org/) for commit guidelines.

- - -
## v0.12.3 - 2026-12-11
#### Bug Fixes
- (**deps**) bump the github-actions group - (bbdd819) - dependabot[bot]
#### Documentation
- (**agents**) say Dependabot PRs need common-repo apply before merge - (5866f44) - Michael Erps, *Claude Opus 5.5*
#### Continuous Integration
- (**dependabot**) bump GitHub Actions in the shipped src/ workflows - (f68df8d) - Michael Erps, *Claude Opus 5.5*
#### Miscellaneous Chores
- (**deps**) apply the src workflow bumps to the root workflows - (b6fa90c) - Michael Erps, *Claude Opus 5.5*

- - -

## v0.12.2 - 2026-11-04
#### Bug Fixes
- (**ci**) pin the Validate job to common-repo v0.38.4 - (e37097e) - Devin AI, *Devin AI*
- (**release**) keep the release job alive on cancel so rollback runs - (849b4d1) - Devin AI, *Devin AI*

- - -

## v0.12.1 - 2026-11-04
#### Bug Fixes
- (**release**) roll back when a run is cancelled after the tag push - (b9b6a07) - Devin AI, *Devin AI*

- - -

## v0.12.0 - 2026-11-04
#### Features
- (**common-repo**) update conventional-commits to v1.5.0 - (0c4efb3) - Devin AI, *Devin AI*

- - -

## v0.11.0 - 2026-11-04
#### Features
- (**ci**) merge the ci.yaml stub steps by name - (aeebe69) - Devin AI, *Devin AI*

- - -

## v0.10.3 - 2026-11-04
#### Bug Fixes
- (**release**) ignore prerelease tags in the unreconciled-tag guard - (9191542) - Devin AI, *Devin AI*

- - -

## v0.10.2 - 2026-11-03
#### Bug Fixes
- (**release**) preserve explicit-version manual recovery - (5fe3976) - Jathan McCollum
- (**release**) fail closed on unreconciled version tags - (31369fe) - Jathan McCollum

- - -

## v0.10.1 - 2026-11-03
#### Bug Fixes
- (**deps**) consume released conventional-commits and regenerate - (4a04d61) - Jathan McCollum
- (**deps**) update workflow action pins and regenerate - (4aba57c) - Jathan McCollum

- - -

## v0.10.0 - 2026-11-03
#### Features
- (**common-repo**) update upstream to v2.3.0 - (8daf682) - jathanism

- - -

## v0.9.5 - 2026-11-03
#### Bug Fixes
- (**ci**) self-heal unsuperseded dangling release tags - (b8804aa) - jathanism

- - -

## v0.9.4 - 2026-10-30
#### Bug Fixes
- (**ci**) run common-repo diff in the Validate job - (7b3d97b) - jathanism

- - -

## v0.9.3 - 2026-10-29
#### Bug Fixes
- (**release**) reject a dispatched version below the latest release - (6d28429) - Jathan McCollum

- - -

## v0.9.2 - 2026-10-28
#### Bug Fixes
- (**release**) keep the tag when the rollback cannot delete its release - (4d29378) - Jathan McCollum
- (**release**) accept only X.Y.Z for a dispatched version - (5603f76) - Jathan McCollum
- (**release**) fail the version check when the tag lookup fails - (62550f4) - Jathan McCollum

- - -

## v0.9.1 - 2026-10-28
#### Bug Fixes
- (**release**) reject a dispatched version that is already tagged - (fcdcf89) - Jathan McCollum

- - -

## v0.9.0 - 2026-10-28
#### Features
- (**release**) add version input and script/release-setup and plan-release hooks - (5ea05b9) - Jathan McCollum

- - -

## v0.8.3 - 2026-10-28
#### Bug Fixes
- (**release**) restore the major tag only while it points at this run's push - (8573517) - jathanism
- (**release**) detect a landed bump commit by reachability - (c83904b) - jathanism

- - -

## v0.8.2 - 2026-10-27
#### Bug Fixes
- (**release**) roll back only the artifacts this run published - (2f64813) - jathanism

- - -

## v0.8.1 - 2026-10-27
#### Bug Fixes
- (**release**) only publish releases from the default branch - (93d987e) - jathanism
- (**release**) prevent stranded releases from mid-run merges to main - (4e03310) - jathanism

- - -

## v0.8.0 - 2026-10-27
#### Features
- (**common-repo**) declare auto-merge for the ci.yaml stub - (29b21a4) - jathanism
#### Miscellaneous Chores
- drop CLAUDE.md shim; AGENTS.md is read natively - (df76f87) - Jacob Alheid

- - -

## v0.7.2 - 2026-10-07
#### Bug Fixes
- (**release**) keep hard line breaks of two or more spaces - (b3155f8) - Jacob Alheid
- (**release**) normalize the changelog with Python and keep hard line breaks - (f79b9ac) - Jacob Alheid
- (**release**) read the dotted changelog.path key too - (3f2c5c1) - Jacob Alheid
- (**release**) match the closing quote of the changelog path - (0d5c0ac) - Jacob Alheid
- (**release**) read quoted changelog paths and state how cog stages hook output - (0417a4b) - Jacob Alheid
- (**release**) use client-id with create-github-app-token v3.2.0 - (f6e84c2) - Jacob Alheid
- (**release**) stage tracked changes only and read the changelog path - (48d479f) - Jacob Alheid
- (**release**) normalize CHANGELOG.md after cog bump - (eec7771) - Jacob Alheid
#### Documentation
- (**release**) rewrap the normalization comment - (b8aba62) - Jacob Alheid

- - -

## v0.7.1 - 2026-09-17
#### Bug Fixes
- define release template defaults in source scope - (1077d2a) - Jacob Alheid
#### Documentation
- add agent navigation index and Claude pointer - (db347f0) - Jacob Alheid

- - -

## v0.7.0 - 2026-05-15
#### Features
- (**common-repo,src**) ship ci.yaml stub for downstream consumers - (6c08518) - Jacob Alheid

- - -

## v0.6.4 - 2026-05-14
#### Bug Fixes
- allow markdownlint-cli2 in release prek run - (3811ad7) - Jacob Alheid
- target only safe formatting hooks in release prek run - (11cc600) - Jacob Alheid
- run prek after cog bump to fix CHANGELOG formatting - (c655bb5) - Jacob Alheid

- - -

## v0.6.3 - 2026-05-08
#### Bug Fixes
- update common-repo upstream version - (5567006) - jathanism

- - -

## v0.6.2 - 2026-05-05
#### Bug Fixes
- (**src**) derive release identity from GitHub App token - (e886516) - Jacob Alheid

- - -

## v0.6.1 - 2026-04-23
#### Bug Fixes
- (**ci,src**) prevent script injection via github.ref_name - (4a0e5cf) - Jacob Alheid
#### Refactoring
- (**src**) namespace release concurrency group under common-repo/semantic-release - (b787ebc) - Jacob Alheid

- - -

## v0.6.0 - 2026-04-23
#### Features
- (**common-repo**) update upstream to v2.1.4 and conventional-commits to v1.4.0 - (bf47a55) - Jacob Alheid
#### Bug Fixes
- (**common-repo**) remove intermediate configuration no longer relevant - (8796897) - Jacob Alheid

- - -

## v0.5.2 - 2026-04-19
#### Bug Fixes
- (**common-repo**) bump conventional-commits upstream to v1.3.1 - (f897257) - Jacob Alheid
- (**pre-commit**) remove stale duplicate builtin repo block - (9732a09) - Jacob Alheid

- - -

## v0.5.1 - 2026-04-17
#### Bug Fixes
- (**ci**) add trailing newline to CHANGELOG.md for end-of-file-fixer - (0e8b4f4) - Jacob Alheid

- - -

## v0.5.0 - 2026-04-17
#### Features
- <span style="background-color: #d73a49; color: white; padding: 2px 6px; border-radius: 3px; font-weight: bold; font-size: 0.85em;">BREAKING</span>(**src**) cocogitto-based release flow with pre-bump slot - (ae9b5d1) - Jacob Alheid
#### Miscellaneous Chores
- ignore llms.txt - (a025f8d) - Jacob Alheid

- - -

Changelog generated by [cocogitto](https://github.com/cocogitto/cocogitto).
