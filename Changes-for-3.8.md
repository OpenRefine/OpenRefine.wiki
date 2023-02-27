## New features
* 

## GREL changes
* The `forRange` GREL function was improved to accept negative increments ([#5520](https://github.com/OpenRefine/OpenRefine/issues/5520))

## Bug fixes
* 

## For developers
* The timestamps for project changes have been migrated to UTC time objects ([#3047](https://github.com/OpenRefine/OpenRefine/issues/3047))
* We migrated from using `.less` to `.css` for our stylesheets. Extensions should still be able to use `.less` but are encouraged to migrate to using CSS variables instead ([#5525](https://github.com/OpenRefine/OpenRefine/pull/5525))