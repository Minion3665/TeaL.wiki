There are several different types of filters available for tasks

## Filters

### Only show completed tasks

### Only show incomplete tasks

## Sorts

### Show tasks in alphabetical order

### Show incomplete tasks first

## Searches

### Fuzzily-search, showing best matches first and filtering non-matches

Pressing `/` opens a fuzzy search. Matches and close matches are shown while all other tasks are hidden. The closest matches are shown at the top

For example, for these tasks
![TeaL's TUI open showing 4 tasks: "This is a task", "This is another task", "Thank you for using TeaL", "Unrelated stuff"](https://user-images.githubusercontent.com/34243578/214020785-4c90c4b8-7a0e-4a3b-bc2d-a266e6386337.png)

Searching for "thank" will show you "**Thank** you for using TeaL" at the top and "**Th**is is **an**other tas**k**" below
![image](https://user-images.githubusercontent.com/34243578/214021053-d770bba4-36b2-403d-aa35-34b465ed8ecf.png)

All other tasks are hidden, as they don't match the search closely enough. Pressing `<ENTER>` keeps the search active but returns to the task list. Pressing `<ESCAPE>` when searching will clear the search and return to the task list

### Regex search, filtering non-matches

## Case sensitivity

By default, all filters, sorts and searches are performed in a "smart case" way. This means that if you provide a query which includes capital letters it will be performed case-sensitively, otherwise it will be performed case-insensitively (for filters, searches and sorts which don't have queries the default is to perform case-insensitively). This can be changed to make filtering, sorting and searching either explicitly case-sensitive or explicitly case-insensitive.