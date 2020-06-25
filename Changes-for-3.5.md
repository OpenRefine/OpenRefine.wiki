## New features

* The `cross` function now accepts implicit project and column names ([#2504](https://github.com/OpenRefine/OpenRefine/issues/2504))
* The left panel can be collapsed ([#1038](https://github.com/OpenRefine/OpenRefine/issues/1038))
* Support for more Wikidata constraints was added (multi-value constraint, difference within range constraint, conflicts with constraint) ([#2354](https://github.com/OpenRefine/OpenRefine/issues/2354))
* Splitting multi-valued cells is now possible by transition between uppercase/lowercase ([#2238](https://github.com/OpenRefine/OpenRefine/issues/2238))
* When importing multiple archive files, importers can store the filename of the archive file each row was extracted from ([#1963](https://github.com/OpenRefine/OpenRefine/issues/1963))
* It is now possible to go to a page of the project table directly ([#2638](https://github.com/OpenRefine/OpenRefine/issues/2638))
* The pagination sizes offered by the UI can now be configured by setting the `ui.gridPaginationSize` preference to values such as `[100,500,1000,2000]` ([#2624](https://github.com/OpenRefine/OpenRefine/issues/2624))
* Format detection at the import stage was improved ([#2805](https://github.com/OpenRefine/OpenRefine/issues/2805), [#2800](https://github.com/OpenRefine/OpenRefine/issues/2800))

## Bug fixes

* The fields of the form to connect to a SQL database better adapt to the type of database selected ([#2615](https://github.com/OpenRefine/OpenRefine/pull/2615))
* A bug in the way blank and error values are counted in text facets in records mode has been fixed ([#2588](https://github.com/OpenRefine/OpenRefine/issues/2588))
* Unescaped tabs in JSON files no longer result in a truncated import ([#1164](https://github.com/OpenRefine/OpenRefine/issues/1164))
* Plurals in translated UI text are now supported ([#2700](https://github.com/OpenRefine/OpenRefine/issues/2700))
* Encoding issues for the HTML exporter have been fixed ([#1197](https://github.com/OpenRefine/OpenRefine/issues/1197))
* Many issues with the Google Sheets exporter have been fixed ([#2760](https://github.com/OpenRefine/OpenRefine/issues/2760), [#2306](https://github.com/OpenRefine/OpenRefine/issues/2306), [#2785](https://github.com/OpenRefine/OpenRefine/issues/2785), [#2786](https://github.com/OpenRefine/OpenRefine/issues/2786))

## For developers

* We have switched from using archive utilities from Apache Ant to Apache Commons ([#2690](https://github.com/OpenRefine/OpenRefine/issues/2690))