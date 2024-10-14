# CHANGELOG for DB4S

All notable changes to the **Database Browser for SQLite** -DB4S - project are documented in this file.  
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] & [v3.13.1-RTM]
- https://github.com/sqlitebrowser/sqlitebrowser/releases/tag/continuous
- https://github.com/sqlitebrowser/sqlitebrowser/releases/tag/nightly
> v3.13.1-RTM is currently not publicly available. It will be released publicly as v3.13.1 stable after final review internally.

### Added
- Add links to the wiki as help for many dialogs (7af1256, b5abc86)

### Changed
- Change the default to install a shortcut to the Start menu when installing on Windows (623bec6)
- Improve icon image for links in 'Help' menu (#3693, 027c6a8)
- Pragma names and values can now be translated (#3697, bf62f3a, ad00ad4)
- Remove trailing characters when copying a single cell (#3735, 20f481a)
- Update AppImage binary to use the latest SQLCipher libarry (#3744, 21ba2d0)
- When editing the DB cells, expanded queries with parameters are included in the SQL Log (ac3209f)

### Fixed
#### ExtendedTableWidget
- Use Tab to close autocomplete popup and move to next item (3aff8c9)
- Troubleshoot 'Copy as SQL' action on a cell results in string being copied (#1952, 1ebe7bf)

#### Global
- Fix "Argument Missing" error in Korean translation (#3635, #3692, cd518de)
- Fix a bug that prevented autocomplete from working in some race conditions (#2567, #3706)
- Fix an issue that caused apps to crash on some older versions of macOS (#3691)
- Fix an issue when freezing after stopping a pragma (#3742, 15a9620)
- Fix an issue with outputting the wrong version on macOS
- Fix an issue when selecting queries containing multi-byte strings (#3731, f89097c)
- Troubleshooting poor HiDPI support on Windows (#3684)
- Troubleshoot SQL queries containing VACCUM that run incorrectly (#3723, 51784aa)

#### etc.
- Fix misleading links to Qt license information (8361aa5)
- Replace 'http' with 'https' in the 'AboutDialog' and 'MainWindow' (9832a52)
- Translation
  - German (#3749, 8e38bf0)
  - Indonesian (#3756, 6100595)
  - Japanese (#3755, e0f6aea)
  - Korean (7bbfcf9)
  - Simplified Chinese (9eb0a5a)
  - Spanish (ac33918)

### Removed

- _none_

## [3.13.0] - 2024-07-23 UTC

> https://github.com/sqlitebrowser/sqlitebrowser/releases/tag/v3.13.0

Release version of DB4S - DB Browser for SQLite.
The basic features of the program are described in the
[README.](https://github.com/sqlitebrowser/sqlitebrowser)

Download release versions from
[https://sqlitebrowser.org/dl/](https://sqlitebrowser.org/dl/)