This module provides a file selection field similar to the 'file' selection field. The difference is that legend text is saved per filename, not per content. So files with the same filename will always have the same legend for this field. The legends are stored in the table file_legends (see doc/changes.sql).

Usage is simple. After enabling the module, edit the form to use 'global_legend_file' instead of 'file' where desired. All options are the same as for the file field. Legends are preserved and moved to the file_legends table everytime a content is saved. (But that doesn't work the other way, when changing from 'global_legend_file' to 'file'!)

Warning: The module is currently not language aware, so it can only be used in projects with a single language. 