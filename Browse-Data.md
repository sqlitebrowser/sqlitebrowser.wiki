### Sorting columns
* It is now possible to sort by multiple columns in the Browse Data tab. You can configure any number of sort keys. Their order will appear in the column headers.

* Simply clicking a column header resets any old sort orders and sorts by just the clicked column. To add another sort key hold the <kbd>Ctrl</kbd> / <kbd>cmd</kbd> key while clicking the column header. Holding the <kbd>Ctrl</kbd> / <kbd>cmd</kbd> key and clicking a column header which is already in the list of columns for sorting changes the sort order of that column.

![sort_order](https://user-images.githubusercontent.com/3153504/76457366-f738c500-63d8-11ea-9252-4eec974ca6e1.png)

* All the columns used for sorting are stored in your [[Project Files|project files]].

### Resizing columns
By default, columns are automatically resized to fit column headings and contents, up to a maximum. You can individually alter the column width dragging the column edge.  You can double-click the column resize bar to automatically size the column to fit the column heading and contents, ignoring the maximum limit used by default.

![Resizing](http://i.imgur.com/kAFNIHp.png)

You can highlight multiple columns (they have to be adjacent, not non-adjacent columns) and double-click the column resize bar, but this will have the effect of resizing all columns to the size of the column you double-clicked on, which isn't perfect, so select the largest column.

You can highlight all columns by clicking the square to the left of the first column.

![Resizing](http://i.imgur.com/cObTIxM.png)

Once all your columns have the desired width, you can use the "[[Save Project|Project-Files]]" feature for saving this setting for later loading.

### Highlighting multiple columns
To highlight a group of adjacent columns you can use the context menu that appears when you right-click on a column header. Put the cursor on the header of the first column and choose "Select column" from the context menu. Then move to the last column, hold down <kbd>Shift</kbd> and do the same. 

Another way to highlight multiple columns is to use the shortcut <kbd>Ctrl</kbd>+<kbd>Space</kbd>. Start by highlighting a group of cells in the data area that span the columns required. Then type <kbd>Ctrl</kbd>+<kbd>Space</kbd>. The highlight changes to whole columns.

### Additional operations on the column
You can do a secondary-button click on the column header to get additional operations:
![Uploading imagen.png…]()

* Show [row-id](https://www.sqlite.org/lang_createtable.html#rowid) column
* Freeze columns
* Hide column
* Show all columns
* Select column
* Edit [[display format|Display-Formats]]
* Set [[encoding|Encodings]]
* Set encoding for all tables
* Copy column name to the clipboard
