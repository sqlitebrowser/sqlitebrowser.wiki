**Note**: See the official SQLite documentation on the integrity check here: [https://www.sqlite.org/pragma.html](https://www.sqlite.org/pragma.html#pragma_integrity_check)

***

A database consists of records, and indexes that point to these records.  If DB4S crashes during an operation (for example, while adding or deleting records) then the database could become corrupted.

This section is only relevant if you use the normal (default) journal modes.  For all journal modes, see this page: 
[https://www.sqlite.org/pragma.html](https://www.sqlite.org/pragma.html#pragma_journal_mode)

![image](https://github.com/sqlitebrowser/sqlitebrowser/assets/7872218/76d49ebc-2dd1-42ea-aea2-ec44eecc016e)

In the same directory where the database lives, should be a journal file.  This is usually the same name as the database file, prefixed with '-journal'.

![image](https://github.com/sqlitebrowser/sqlitebrowser/assets/7872218/b362231c-7a41-4359-896a-04989646fdfd)

If you open a database where the journal file already exists (either due to another DB4S instance or application making amendments to the database or a previous session) you'll receive the above "Could not open database file" warning.
If another instance is not running and the journal file was from a previously crashed session, then you can attempt to delete the journal file.  
**Warning**
This is not a recommended method.  Depending on what was happening at the time of the crash, the database is in an unknown state.  Ideally, you should revert to a known good backup. 

To confirm if the database is at least consistent with the records and internal indexes, we can run an 'integrity check'.  This is only a check - if it does find an error, it's not like chkdsk in DOS which corrects any errors.  Errors can only be corrected by reverting to an earlier backup copy.

### Perform an integrity check

![image](https://github.com/sqlitebrowser/sqlitebrowser/assets/7872218/1a83aecb-1342-4e00-bc94-f712743e8b96)

A database has to be opened.  You cannot perform an integrity check on a database that cannot be opened.

Click 'Tools' and then 'Integrity check'.

![image](https://github.com/sqlitebrowser/sqlitebrowser/assets/7872218/ca881484-ad85-4f58-9b00-2e36adb59097)

A message will appear asking you to confirm, with the opportunity to visit the official [SQLite documentation](https://www.sqlite.org/pragma.html).

![image](https://github.com/sqlitebrowser/sqlitebrowser/assets/7872218/05f7466d-8c3f-4cef-8fc6-45d96f2d33a2)

After confirming the dialog, a new SQL tab will be opened and the command 'pragma integrity_check' will be executed.  The result of this command will be shown in the results pane.
