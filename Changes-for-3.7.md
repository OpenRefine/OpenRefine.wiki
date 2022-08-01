## New features
* New media files can be uploaded to Wikibase instances such as Wikimedia Commons ([#4682](https://github.com/OpenRefine/OpenRefine/issues/4682))
* A button "Discover Wikibase instances…" was added on the dialog which lists the registered Wikibase instances ([#5007](https://github.com/OpenRefine/OpenRefine/issues/5007)), whose design was improved ([#5009](https://github.com/OpenRefine/OpenRefine/issues/5009))

## GREL changes
* Improved error handling in number formatting with the GREL `toString` function ([#816](https://github.com/OpenRefine/OpenRefine/issues/816))
* The behaviour of the GREL function `wholeText()` has changed slightly in the way it handles newlines, following [an upstream change in the jsoup library](https://jsoup.org/news/release-1.15.1) (jsoup issue [#1636](https://github.com/jhy/jsoup/issues/1636))

## Breaking changes

## Bug fixes
* The layout of the dialog to select a reconciliation match was improved so that the auto-complete widget does not hide the other options ([#4821](https://github.com/OpenRefine/OpenRefine/issues/4821))
* Better in-tool documentation around the way the scatterplot facet detects numerical columns ([#4890](https://github.com/OpenRefine/OpenRefine/issues/4890))
* The detection of URLs in cell values was fixed ([#4546](https://github.com/OpenRefine/OpenRefine/issues/4546))
* The error message displayed when trying to add a Wikibase manifest with a manifest version that is too old or recent was improved ([#4847](https://github.com/OpenRefine/OpenRefine/issues/4847))
* Errors returned by Jython expressions are more readable ([#3012](https://github.com/OpenRefine/OpenRefine/issues/3012))
* The ODS exporter no longer creates a default sheet "Sheet1" in the documents it creates ([#4864](https://github.com/OpenRefine/OpenRefine/issues/4864))
* Longer descriptions in auto-completion widget are not cut off anymore ([#4988](https://github.com/OpenRefine/OpenRefine/issues/4988))
* The interface for editing cell values was improved to better explain how to input dates ([#3082](https://github.com/OpenRefine/OpenRefine/issues/3082))

## For developers
