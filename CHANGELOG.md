# CHANGELOG for DB4S

All notable changes to the **Database Browser for SQLite** -DB4S - project are documented in this file.  
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
> https://github.com/sqlitebrowser/sqlitebrowser/releases/tag/continuous, https://github.com/sqlitebrowser/sqlitebrowser/releases/tag/nightly

### Added

- Added links to the wiki as help for many dialogs ([7af1256](https://github.com/sqlitebrowser/sqlitebrowser/commit/7af12565e77a5d88a0530a019aedd210763027b7), [b5abc86](https://github.com/sqlitebrowser/sqlitebrowser/commit/b5abc868aef3cc5ca908eb0af61e182205aa2291))

### Changed
 
- Pragma names and values can now be translated ([bf62f3a](https://github.com/sqlitebrowser/sqlitebrowser/commit/bf62f3a), [ad00ad4](https://github.com/sqlitebrowser/sqlitebrowser/commit/ad00ad4), [#3697](https://github.com/sqlitebrowser/sqlitebrowser/pull/3697)).
- When editing the DB cells, expanded queries with parameters are included in the SQL Log. [ac3209f](https://github.com/sqlitebrowser/sqlitebrowser/commit/ac3209f9e1e0b1386cebea9ab60c71d84632f5c1)

### Fixed

#### ExtendedTableWidget
- Troubleshoot 'Copy as SQL' action on a cell results in string being copied. ([#1952](https://github.com/sqlitebrowser/sqlitebrowser/issues/1952), [1ebe7bf2505d91876da6f0bb29d597edc3834015](https://github.com/sqlitebrowser/sqlitebrowser/commit/1ebe7bf2505d91876da6f0bb29d597edc3834015)

#### Global
- Fix "Argument Missing" error in Korean translation (cd518dee13e60d499d4c34b0b7b1ba1ddb52b26a, #3635, #3692)
- Fix a bug that prevented autocomplete from working in some race conditions (#2567, #3706)
- Fix an issue that caused apps to crash on some older versions of macOS (#3691)
- Troubleshoot poor HiDPI support on Windows

#### etc.
- Replace `http` with `https` in the `AboutDialog` and `MainWindow`. ([9832a52d95001397cc75e9780c0864672b6860c7)](https://github.com/sqlitebrowser/sqlitebrowser/commit/9832a52d95001397cc75e9780c0864672b6860c7)))
- Fix misleading links to Qt license information (3bbedaf57d77ca4234156193a5d978db1d3554dc, #3684)

### Removed

- _none_

## [3.13.0] - 2024-07-23 UTC

> https://github.com/sqlitebrowser/sqlitebrowser/releases/tag/v3.13.0

Release version of DB4S - DB Browser for SQLite.
The basic features of the program are described in the
[README.](https://github.com/sqlitebrowser/sqlitebrowser)

Download release versions from
[https://sqlitebrowser.org/dl/](https://sqlitebrowser.org/dl/)