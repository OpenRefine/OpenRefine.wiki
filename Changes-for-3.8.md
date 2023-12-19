## New features
* 

## GREL changes
* The `forRange` GREL function was improved to accept negative increments ([#5520](https://github.com/OpenRefine/OpenRefine/issues/5520))

## Bug fixes
* 

## For developers
* The timestamps for project changes have been migrated to UTC time objects ([#3047](https://github.com/OpenRefine/OpenRefine/issues/3047))
* We migrated from using `.less` to `.css` for our stylesheets. Extensions should still be able to use `.less` but are encouraged to migrate to using CSS variables instead ([#5525](https://github.com/OpenRefine/OpenRefine/pull/5525))
* Extensions can now register commands which can respond to HTTP HEAD requests ([#6097](https://github.com/OpenRefine/OpenRefine/pull/6097))
* The `get-all-preferences-command` now respond to HTTP GET requests. HTTP POST requests are still supported but extensions and clients are encouraged to migrate ([#5850](https://github.com/OpenRefine/OpenRefine/pull/5850))
* The `create-project-from-upload` command can now be used to set a project description and creator ([#5739](https://github.com/OpenRefine/OpenRefine/pull/5739))