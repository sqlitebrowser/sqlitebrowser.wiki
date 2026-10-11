# CHANGELOG for DB4S

All notable changes to the **Database Browser for SQLite** -DB4S - project are documented in this file.  
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
- https://github.com/sqlitebrowser/sqlitebrowser/releases/tag/continuous
- https://github.com/sqlitebrowser/sqlitebrowser/releases/tag/nightly

### Added

- A **JSON column display format** using SQLite's `json()` function. ([a1b5a9d0](https://github.com/sqlitebrowser/sqlitebrowser/commit/a1b5a9d035f765b65be3d7062c2c497dbe539f33))
- A preference to enable or disable **word wrapping in table cells**. Wrapping is enabled by default. ([5096be74](https://github.com/sqlitebrowser/sqlitebrowser/commit/5096be740e1c345b94325212b1a10f4f86781792), [c9481bf2](https://github.com/sqlitebrowser/sqlitebrowser/commit/c9481bf29140b2260bdcd45e391b72e01b9c5969))
- An advanced CSV import option to replace non-alphanumeric characters in column names with underscores, while preserving Unicode letters and numbers. ([43bbfe26](https://github.com/sqlitebrowser/sqlitebrowser/commit/43bbfe26d75fb1c9a7059d3014c079f90d612337), [675eb2cc](https://github.com/sqlitebrowser/sqlitebrowser/commit/675eb2cc49f732189e7ba72e1454f8aed711ca31))
- An option to **automatically refresh Browse Data** when a database opened in read-only mode changes on disk. This option is disabled by default. ([6ec047a6](https://github.com/sqlitebrowser/sqlitebrowser/commit/6ec047a66360051fd7ad5bacb8ad1fdde4b5e3d9))
- **Find Column** in Browse Data: search column names, move between matches, and optionally match case. The matching column is selected and scrolled into view. ([23a6d0e8](https://github.com/sqlitebrowser/sqlitebrowser/commit/23a6d0e8f79010c14d20abf25e04ee76dcd217a7))
- **Help ΓåÆ Check for UpdatesΓÇª** for checking for a newer release manually. Manual checks can show an ignored release without clearing your saved ignored-version preferences. ([c6ce01b3](https://github.com/sqlitebrowser/sqlitebrowser/commit/c6ce01b3c5702db28f79ea95a506b8eb2f5edd95), [42dbf541](https://github.com/sqlitebrowser/sqlitebrowser/commit/42dbf5415e7f50258ccc62670916731bb764f019))
- Independent **logarithmic scales for the X and Y axes** in the Plot dock. ([62b2ef56](https://github.com/sqlitebrowser/sqlitebrowser/commit/62b2ef56aaf6807606530d103e3269d2ec38d42e), [6c8c13af](https://github.com/sqlitebrowser/sqlitebrowser/commit/6c8c13affe6f5ea45adeef44d44c12803ea172af))
- **INSERT statement templates** in the DB Schema dock, alongside SELECT statements and object names, for drag and drop or clipboard copying. ([ff830e7f](https://github.com/sqlitebrowser/sqlitebrowser/commit/ff830e7f5f0fed2f8c93baa74a4fe6745c2a1e65), [b3aba371](https://github.com/sqlitebrowser/sqlitebrowser/commit/b3aba3719c8591843540e4d32498cd4f901c878c))
- **Plist as JSON** and **Plist as JSON (Deserialized)** display formats in the `formats` extension, with the corresponding `plistToJson()` and `plistDeserializedToJson()` SQL functions. ([c37e1e7a](https://github.com/sqlitebrowser/sqlitebrowser/commit/c37e1e7aec3aef7e72de7d410be7cfc6da1747be), [73045fbf](https://github.com/sqlitebrowser/sqlitebrowser/commit/73045fbff82dd64ac74cff20412554329a498152))
- SQL editor call tips for additional SQLite functions, including `concat()`, `concat_ws()`, `format()`, `octet_length()`, `unhex()`, and `string_agg()`. ([38663281](https://github.com/sqlitebrowser/sqlitebrowser/commit/3866328111a33d0ca2a72bb61d3335ac649c6c4d))

### Changed

- CHECK constraint editing now assigns names to newly added constraints and provides clearer Add/Remove controls. ([e2fcd337](https://github.com/sqlitebrowser/sqlitebrowser/commit/e2fcd337dea84c295bab199aa5ae874009d8b88e), [ba4e74a1](https://github.com/sqlitebrowser/sqlitebrowser/commit/ba4e74a1e5037ae459a0999c9a362e7047879d38))
- JSON auto-formatting in the cell editor now has a **Sort Keys** option. Turn it off to preserve the original key order; sorting remains enabled by default. ([4f2b4a15](https://github.com/sqlitebrowser/sqlitebrowser/commit/4f2b4a152685fa717502ebfbc31db75a8c12b4ff))
- Shortcuts that conflicted with AltGr input have been changed:  
use `F3` for the global filter, `Ctrl+0` to reset the window layout, and `Alt+Shift+W` as the alternative Close Database shortcut. `Ctrl+F4` remains available for Close Database. ([51c37deb](https://github.com/sqlitebrowser/sqlitebrowser/commit/51c37deb8ba57cea06cf203a4de14e4fcad0aa88), [1a89154f](https://github.com/sqlitebrowser/sqlitebrowser/commit/1a89154f576a178d535b6a8a6f490e172cc0ba6c))
- SQLCipher password and settings lookup now prefers **`.db4s.env`** over `.env`. An optional preference enables searching parent folders for `.db4s.env`; parent-folder lookup is disabled by default.  
**When a local `.db4s.env` exists, it takes precedence even if it has no entry for the requested database.** Ensure that it contains the required entries. ([8814966a](https://github.com/sqlitebrowser/sqlitebrowser/commit/8814966a8d23fa4d3ea0a94a29e73d855aa379b3), [45daafd5](https://github.com/sqlitebrowser/sqlitebrowser/commit/45daafd5bad83c5604d035265b431d0e04d2a0f3), [23806c69](https://github.com/sqlitebrowser/sqlitebrowser/commit/23806c696328b7f71e312752611794247c54d3fc))
- The `Ctrl+Shift+1`ΓÇô`Ctrl+Shift+9` shortcuts that toggle the read-only mode of recent files are now optional and disabled by default, reducing conflicts with keyboard layouts. ([085e823d](https://github.com/sqlitebrowser/sqlitebrowser/commit/085e823d15d46cf3557410d2598c11a3adcec8a6))

### Removed

- DBHub.io service has been discontinued, so the related features have been removed.  
For more details, please refer to the following blog post: https://sqlitebrowser.org/blog/dbhub-shutdown/

### Fixed

#### Browsing data and editing structure

- Fix a crash when deleting a newly added CHECK constraint, and correct iteration over constraints when modifying table columns. ([e2fcd337](https://github.com/sqlitebrowser/sqlitebrowser/commit/e2fcd337dea84c295bab199aa5ae874009d8b88e), [6ee2eac9](https://github.com/sqlitebrowser/sqlitebrowser/commit/6ee2eac9949bca76561e3bfd05dee228d43b219c))
- Fix a crash when saving a project after an attached database has been detached. ([37dcb65c](https://github.com/sqlitebrowser/sqlitebrowser/commit/37dcb65c7845f32f9e13bb949c0248e6bea5de7f), [222e430e](https://github.com/sqlitebrowser/sqlitebrowser/commit/222e430e8311329a46d97e284b2cfdf0e6224175))
- Fix inline record insertion in databases without an `sqlite_sequence` table. ([27179d76](https://github.com/sqlitebrowser/sqlitebrowser/commit/27179d769de5ad5236be75e94a96bc5012e7039b))
- Handle database object names that differ only in letter case, resolving related table-browsing failures. ([222e430e](https://github.com/sqlitebrowser/sqlitebrowser/commit/222e430e8311329a46d97e284b2cfdf0e6224175))
- Make Modify and Delete act on the table or view currently displayed in Browse Data. ([2f3f65b0](https://github.com/sqlitebrowser/sqlitebrowser/commit/2f3f65b0267d39b2c58c4e2fe4f2c46d5f069f88))
- Preserve manually adjusted column widths when table data is loaded. ([aec14038](https://github.com/sqlitebrowser/sqlitebrowser/commit/aec140384824ad5b00692ae208f2321eee0eb598))
- Preserve nonnumeric text in columns with numeric affinity, such as textual timestamps in DATETIME columns, instead of incorrectly converting it to zero. ([868a0e83](https://github.com/sqlitebrowser/sqlitebrowser/commit/868a0e83eb9f3616acd86b32e903cd2a4618217b))
- Prevent repeated Apply Changes prompts when filtering with pending cell edits. ([0d5fe45a](https://github.com/sqlitebrowser/sqlitebrowser/commit/0d5fe45a61bdae1737b19e58c947baff66df8a26))

#### Import, export, and clipboard

- Exclude generated columns from SQL exports, so exported files can be imported again instead of failing with "table X has N columns but M values were supplied" or "cannot INSERT into generated column". ([106d7cb](https://github.com/sqlitebrowser/sqlitebrowser/commit/106d7cb2ade0435b8153b62185cf4e2c2c8eb9f2), [25c6eff](https://github.com/sqlitebrowser/sqlitebrowser/commit/25c6eff0d0c1ab1abf37c3258e79cb232caf8c35))
- Exclude SQLite internal tables whose names start with `sqlite_` from SQL exports. ([19d975af](https://github.com/sqlitebrowser/sqlitebrowser/commit/19d975af8fbeb50a9ac0db40ea854e72a3325157))
- Fill in a default file name when importing an SQL file into a new database, and show the file dialog again, instead of aborting the import, when an existing file is chosen. ([8096e46](https://github.com/sqlitebrowser/sqlitebrowser/commit/8096e46329f0b94c0d576255f5a3aa958fce7e81), [6c0fe0d](https://github.com/sqlitebrowser/sqlitebrowser/commit/6c0fe0ddf5b30f5786fd4f2eda315aa23cfe11aa))
- Fix importing clipboard data as CSV when temporary files cannot be created in the current folder, including when launching from Finder on macOS. ([00f6daef](https://github.com/sqlitebrowser/sqlitebrowser/commit/00f6daef8c170a357e21aad904408f4fca9ee7ef))
- Fix parsing of pasted text containing double quotes. ([6de9190d](https://github.com/sqlitebrowser/sqlitebrowser/commit/6de9190da27a02eadc8e9e9426d2fa4c678e9728))
- Generate correct SQL literals when copying or dragging table data from the DB Schema dock, preserving `NULL`, numeric, and binary values and correctly escaping text. ([73d3e07f](https://github.com/sqlitebrowser/sqlitebrowser/commit/73d3e07ff8a29965ac7f825d68b21c4e35561a51))
- Generate valid `CREATE VIRTUAL TABLE IF NOT EXISTS` statements when exporting virtual tables with **Keep old schema** enabled. ([3390185e](https://github.com/sqlitebrowser/sqlitebrowser/commit/3390185eae88b84f500a7bb1219a15da21c75d5a))
- Improve plist conversion robustness and preserve original input values when they cannot be converted as supported plists. ([c37e1e7a](https://github.com/sqlitebrowser/sqlitebrowser/commit/c37e1e7aec3aef7e72de7d410be7cfc6da1747be), [73045fbf](https://github.com/sqlitebrowser/sqlitebrowser/commit/73045fbff82dd64ac74cff20412554329a498152))

#### Interface and preferences

- Correct out-of-range numeric preference values to the nearest allowed value. ([f37fd5d1](https://github.com/sqlitebrowser/sqlitebrowser/commit/f37fd5d1b526ca9dce7c0f5be3fbf4d7d26870c6))
- Correctly initialize schema drag-and-drop/copy settings and limit the schema dock's Copy shortcut to that widget. ([6751104a](https://github.com/sqlitebrowser/sqlitebrowser/commit/6751104a7f8b1745537d92ded10d66f4d02e7d4e), [986830f7](https://github.com/sqlitebrowser/sqlitebrowser/commit/986830f7e4b88f33f8ce031b7accc274f3346cb7))
- Correctly load PRAGMA values when opening a database while Edit Pragmas is active, and restore the tab's left-aligned layout. ([8690b8a6](https://github.com/sqlitebrowser/sqlitebrowser/commit/8690b8a6f5a03ef2b49c143fb651ff313218905e), [43468385](https://github.com/sqlitebrowser/sqlitebrowser/commit/4346838529f19fa8ef4eeea483591296fdf4e11e))
- Correctly remember the last-used folder in file dialogs, including Execute SQL dialogs. ([94b2f235](https://github.com/sqlitebrowser/sqlitebrowser/commit/94b2f23517e59fdd8dd222989f704bef2c9460a2), [4405d32c](https://github.com/sqlitebrowser/sqlitebrowser/commit/4405d32ccb3a834303bf20efdd0f322854fcd7bf))
- Display the "Collation needed" dialog as plain text so collation names cannot be interpreted as rich-text markup. ([705dab7d](https://github.com/sqlitebrowser/sqlitebrowser/commit/705dab7de278e16d1a0c776affd243dbc3712194))
- Fill in the correct default project file name when saving a project for a database file without an extension, instead of cutting off its last character. ([8096e46](https://github.com/sqlitebrowser/sqlitebrowser/commit/8096e46329f0b94c0d576255f5a3aa958fce7e81))
- Fix progress reporting when preparing print previews and avoid opening a preview after preparation is cancelled. ([22650108](https://github.com/sqlitebrowser/sqlitebrowser/commit/22650108f0d26edd2484b632617d1705a19e6853), [7a2b94b8](https://github.com/sqlitebrowser/sqlitebrowser/commit/7a2b94b8875d503dbb06240658df45de364a5bc4))
- Mark SQL tabs as saved only after the project file has been written successfully, and show an error message if writing the project file fails. ([9e0d3a6](https://github.com/sqlitebrowser/sqlitebrowser/commit/9e0d3a6f226671345c7f9eaf78f3177ad386fb2a))
- Save settings written during application shutdown and correctly restore the cell editor's word-wrap setting. ([1edd9fb5](https://github.com/sqlitebrowser/sqlitebrowser/commit/1edd9fb549c1cf8eeb4720be6e8ae629ed783a6e), [7518ce2d](https://github.com/sqlitebrowser/sqlitebrowser/commit/7518ce2da8fab93ecb11b27a05d2707c47cfd409))

#### SQL execution and editing

- Always ask before closing an individual SQL tab with unsaved content, including when project save prompts are disabled. ([61ec43b2](https://github.com/sqlitebrowser/sqlitebrowser/commit/61ec43b2ce9e9410ad412be92381b480311123b2), [409fe8bc](https://github.com/sqlitebrowser/sqlitebrowser/commit/409fe8bc03944a16b379ab281c6b23628b6112f8))
- Correct an additional `VACUUM` execution case where the final statement could be treated as cancelled. ([e8595ba2](https://github.com/sqlitebrowser/sqlitebrowser/commit/e8595ba293312aceff8ab218a64af2e72759c7c3))
- Display SQLite errors that occur while fetching query results, including invalid JSON path errors, and improve handling of empty statements and trailing blank lines. ([0a0b0f42](https://github.com/sqlitebrowser/sqlitebrowser/commit/0a0b0f4276a957c8f97a6ab6760c72d1b23701dc), [bcf4364c](https://github.com/sqlitebrowser/sqlitebrowser/commit/bcf4364cd8354d0754b76c82b945478e2f5e5822))
- Fix a crash when logging SQL query results with stale editor positions, for example after the editor text changed during execution. ([624c254](https://github.com/sqlitebrowser/sqlitebrowser/commit/624c2547023d50a409540682562f58dbbb3ce819), [9dda068](https://github.com/sqlitebrowser/sqlitebrowser/commit/9dda0687c5213556f4cbc26f83f26e80be0a9606))
- Keep SQL tabs' modified-state asterisks separate from their names when renaming or duplicating tabs and saving projects. ([791a2d87](https://github.com/sqlitebrowser/sqlitebrowser/commit/791a2d874e4edc43bad8c9cf857230c2da3d148f))
- Refresh the database structure after executing `ANALYZE`. ([84d67afb](https://github.com/sqlitebrowser/sqlitebrowser/commit/84d67afbcd0982fc3bd37382b3b6c6b9cbe28547))

### Translations

Updated and expanded translations for:

- Brazilian Portuguese. ([3e3e367a](https://github.com/sqlitebrowser/sqlitebrowser/commit/3e3e367a33da2098e52a366314471582562a3005), [a793da86](https://github.com/sqlitebrowser/sqlitebrowser/commit/a793da86142ce5d761b008ab580171a2896b9afb))
- Punjabi. ([b5b9f26](https://github.com/sqlitebrowser/sqlitebrowser/commit/b5b9f26138b4d76ebcfca6a0ae81619a98a3dc23), [e90824f](https://github.com/sqlitebrowser/sqlitebrowser/commit/e90824f7bfc7f7d1d6f168668b4885feba5bf848))
- Russian. ([1d8e9fb8](https://github.com/sqlitebrowser/sqlitebrowser/commit/1d8e9fb874239be9f0ac7b2beeb3cd6fef7ddf07))
- Traditional Chinese (Taiwan). ([b5b49c70](https://github.com/sqlitebrowser/sqlitebrowser/commit/b5b49c70271cfdd362594fd1c568dd154c618091))
- Turkish. ([2b93615d](https://github.com/sqlitebrowser/sqlitebrowser/commit/2b93615d24c7b95b299f95bfe2d5c41ee09cf404))

### Platform and build improvements

- Add **ARM64 Linux AppImage build support**, alongside x86_64 builds. ([4c432a07](https://github.com/sqlitebrowser/sqlitebrowser/commit/4c432a07b592446fd19bb5d52c60d5b870a768d1))
- The Developer ID used for macOS code signing has changed: https://github.com/sqlitebrowser/sqlitebrowser/discussions/4044

## [3.13.1] - 2024-09-16 UTC

> https://github.com/sqlitebrowser/sqlitebrowser/releases/tag/v3.13.1

Release version of DB4S - DB Browser for SQLite.
The basic features of the program are described in the
[README.](https://github.com/sqlitebrowser/sqlitebrowser)

Download release versions from
[https://sqlitebrowser.org/dl/](https://sqlitebrowser.org/dl/)