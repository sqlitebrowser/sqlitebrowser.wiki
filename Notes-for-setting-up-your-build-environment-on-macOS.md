These are some rough notes, prior to making a full document.

## Qt

We removed support for Qt4 after our version 3.9.1 release. We now require Qt5
instead.

An easy way to install it is through Homebrew:
```sh
$ brew install qt@5
```

If you are using Apple Silicon Mac, you need to install other packages instead:
```sh
brew tap sqlitebrowser/tap
brew install sqlb-qt@5 sqlb-sqlcipher sqlb-sqlite
```

This will work fine for most DB4S development. The only downside is a lack of
debugging information on the Qt function calls themselves.

So, if you experience some kind of crash in DB4S, a stacktrace won't let you
productively double click (in Qt Creator) on any **Qt function calls**. Doing
that will just open an assembler view on the output, which is generally not useful.

To compile Qt5 with debugging information included isn't difficult. It's just a
bit more time consuming. The official Qt instructions are here:

&nbsp; &nbsp; https://doc.qt.io/qt-5/osx-building.html

Or you can cheat, and copy the options from the Homebrew formula:

&nbsp; &nbsp; https://github.com/Homebrew/homebrew-core/blob/master/Formula/q/qt%405.rb

If you copy the Homebrew formula options, make sure you replace the `-release` line
with `-debug-and-release` so debugging information gets kept.

It's also useful to use more than one thread when compiling. Do that by adding a
`-j` option to the `make` command line. eg `make -j6` to compile with 6 threads in
parallel. This speeds up Qt compile time significantly. 6 threads are fine for a
quad core CPU, use more threads (or less) depending on how many cores you have in
your system.

## Qt Creator

An easy way to install it is through Homebrew:

```sh
$ brew install --cask qt-creator
```

In case Qt was not automatically detected by Qt Creator, you need to link it
manually:
1. Add the Qt Version:
   - Open Qt Creator.
   - Open Preferences (<kbd>cmd</kbd> + <kbd>,</kbd>).
   - Go to `Kits` (left sidebar) > `Qt Versions` (top tab bar) > `Link with Qt…`
     (right sidebar).
   - In the `Qt installation path` field, enter the full path returned by:
     ```sh
     brew --prefix qt@5
     ```
     or
     ```sh
     brew --prefix sqlb-qt
     ```
     if you are using Apple Silicon Mac.
   - Confirm the linking by pressing the `Link with Qt` button, and then choose
     to restart to apply the linking.
2. Add the Kit:
   - Open Qt Creator.
   - Open Preferences (<kbd>cmd</kbd> + <kbd>,</kbd>).
   - Go to `Kits` (left sidebar) > `Kits` (top tab bar) > `Add` (right sidebar).
   - In the `Name` field, enter `Qt %{Qt:Version} (/opt/homebrew/opt/qt@5)` or
     `Qt %{Qt:Version} (/opt/homebrew/opt/sqlb-qt)`.
   - Confirm the addition by pressing the `Apply` button (top right corner).

## Build DB Browser for SQLite

- Open Qt Creator.
- Go to `File` (top menu bar) > `Open File or Project…`.
- Navigate to the `sqlitebrowser` and select the `CMakeLists.txt` file.
- Make sure that the `Debug` configuration is selected, and click
  `Configure Project`.
- If you are using Apple Silicon Mac, go to `Project` (left sidebar) > `Qt <…>`
  (left sidebar) > `Build Settings` (top tap bar) > `CMake` section >
  `Initial Configuration` (middle tab bar):
  - `Add` (right sidebar) > `Boolean`, and set `Key` to `customTap` and `Value`
    to `ON`.
  - `Add` (right sidebar) > `Directory`, and set `Key` to
    `SQLite3_INCLUDE_DIR:PATH` and `Value` to
    `/opt/homebrew/opt/sqlb-sqlite/include`.
  - `Add` (right sidebar) > `Boolean`, and set `Key` to
    `SQLite3_LIBRARY:FILEPATH` and `Value` to
    `/opt/homebrew/opt/sqlb-sqlite/lib/libsqlite3.dylib`.
- Select `Build` > `Build All Projects`.

You can also follow the [steps for Ubuntu](https://github.com/sqlitebrowser/sqlitebrowser/wiki/Compiling-on-Ubuntu-16.04-with-Qt-Creator#build-db-browser-for-sqlite) which includes (partially outdated!) screenshots.

It should also work without disabling the "Shadow build" option:

![Qt Creator shadow build enabled](https://github.com/sqlitebrowser/db4s-screenshots/raw/master/wiki/ubuntu_16.04/15_qt_creator_shadow_build_enabled.png)

Then, uncheck the `Add build library search path to DYLD_LIBRARY_PATH and DYLD_FRAMEWORK_PATH` option from the `Run` section in the `Projects` tab:

![qtcreator](https://user-images.githubusercontent.com/5748627/40748162-2a8f4e50-6468-11e8-8de9-17a005557fe6.jpg)

### SQLCipher support

If you want SQLCipher support, follow these steps:
- Install SQLCipher using:
  ```sh
  $ brew install sqlcipher
  ```
  or
  ```sh
  brew install sqlb-sqlcipher
  ```
  if you are using Apple Silicon Mac.
- Go to `Project` (left sidebar) > `Qt <…>` (left sidebar) > `Build Settings`
  (top tap bar) > next to `Active build configuration` select `Clone…` > set the `New configuration name` field to
  `Debug-SQLCipher`.
- If you are using Apple Silicon Mac, go to `Project` (left sidebar) > `Qt <…>`
  (left sidebar) > `Build Settings` (top tap bar) > `CMake` section >
  `Initial Configuration` (middle tab bar):
  - `Add` (right sidebar) > `Boolean`, and set `Key` to `sqlcipher` and `Value`
    to `ON`.
  - `Add` (right sidebar) > `Directory`, and set `Key` to
    `SSQLCIPHER_INCLUDE_DIR:PATH` and `Value` to
    `/opt/homebrew/opt/sqlb-sqlcipher/include`.
  - `Add` (right sidebar) > `Boolean`, and set `Key` to
    `SQLCIPHER_LIBRARY:FILEPATH` and `Value` to
    `/opt/homebrew/opt/sqlb-sqlcipher/lib/libsqlcipher.dylib`.
- Select `Re-configure with Initial Parameters`.
- Select `Build` > `Build All Projects`.

 [this step](https://github.com/sqlitebrowser/sqlitebrowser/wiki/Win64-setup-—-Compiling-SQLCipher#7-compile-sqlcipher-into-db4s):

![Add sqlcipher qmake option](https://github.com/sqlitebrowser/db4s-screenshots/raw/master/wiki/win64_install/clone_sqlcipher_repo/compilesqlcipher05.png)
