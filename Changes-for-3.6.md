## New features
* The user is now warned when applying the "Fill down" or "Blank down" operations with a pending sorting criterion ([#3256](https://github.com/OpenRefine/OpenRefine/issues/3256))
* The import preview refreshing can be disabled ([#4009](https://github.com/OpenRefine/OpenRefine/issues/4009))
* A new GREL function, `parent()`, was introduced to obtain the parent element of an XML element ([#4181](https://github.com/OpenRefine/OpenRefine/issues/4181))
* A new GREL function, `scriptText()`, was introduced to obtain the text contained in a `<script>` or `<style>` element in HTML ([#4189](https://github.com/OpenRefine/OpenRefine/issues/4189))
* Menu items to reveal collapsed columns were added to the column menus ([#4067](https://github.com/OpenRefine/OpenRefine/issues/4067))
* The path to the `refine.ini` configuration file can now be changed on the command line ([#4113](https://github.com/OpenRefine/OpenRefine/issues/4113))
* It is now possible to download the JSON representation of the operation history, without resorting to copy and paste ([#4498](https://github.com/OpenRefine/OpenRefine/issues/4498))
* It is now possible to work with Wikibase instances with federation enabled ([#4287](https://github.com/OpenRefine/OpenRefine/issues/4287))
* The merge strategy for statements can be configured in the Wikibase schema editor. This also adds support for deleting statements. Beware that schemas created with earlier versions of OpenRefine will still use the original merge strategy. ([#3383](https://github.com/OpenRefine/OpenRefine/issues/3383), [#2116](https://github.com/OpenRefine/OpenRefine/issues/2116), [#4130](https://github.com/OpenRefine/OpenRefine/issues/4130))
* It is possible to disable the new version notification by setting the configuration variable `refine.display.new.version.notice=false` ([#4410](https://github.com/OpenRefine/OpenRefine/issues/4410))
* The dialog to reorder and delete columns was improved to easily delete most columns ([#4557](https://github.com/OpenRefine/OpenRefine/pull/4557))

## Incompatible changes
* The escaping of entity ids in reconciliation URLs was fixed to follow the specifications. This could break reconciliation services which use full URLs as entity identifiers. ([#3731](https://github.com/OpenRefine/OpenRefine/pull/3731))

## Bug fixes

* XML and JSON importers now correctly create File and Archive columns when requested ([#3462](https://github.com/OpenRefine/OpenRefine/issues/3462))
* Casing in UI text in English was made more consistent ([#3363](https://github.com/OpenRefine/OpenRefine/issues/3363))
* Zip files with an unsupported compression method are correctly rejected by the UI at import time ([#4112](https://github.com/OpenRefine/OpenRefine/issues/4112))
* Date parsing for Excel and ODS importers was fixed to avoid off-by-one errors due to changes in Daylight Saving Time ([#4294](https://github.com/OpenRefine/OpenRefine/issues/4294))
* Labels of checkboxes in text filters are correctly bound to the corresponding checkboxes ([#4243](https://github.com/OpenRefine/OpenRefine/issues/4243))
* The templating exporter correctly reports when a template contains errors ([#3382](https://github.com/OpenRefine/OpenRefine/issues/3382))
* The dialog to add a Wikibase instance gives better error messages when the manifest's JSON structure is invalid ([#4324](https://github.com/OpenRefine/OpenRefine/issues/4324))
* The missing separators when using the templating exporter in records mode have been fixed ([#3955](https://github.com/OpenRefine/OpenRefine/issues/3955))
* The handling of curly braces inside export templates has been fixed ([#3381](https://github.com/OpenRefine/OpenRefine/issues/3381))
* The options to parse column names in the CSV/TSV exporter have been turned into radio buttons ([#4299](https://github.com/OpenRefine/OpenRefine/issues/4299))
* The project metadata dialog was improved to avoid being cut off when containing large values ([#4119](https://github.com/OpenRefine/OpenRefine/issues/4119))
* The tabular exporter dialog was fixed to respect column order changes ([#4271](https://github.com/OpenRefine/OpenRefine/issues/4271))
* The duplicates facet was fixed, it now works for all column names ([#4233](https://github.com/OpenRefine/OpenRefine/issues/4233))
* Links from the tool to the documentation were improved ([#3578](https://github.com/OpenRefine/OpenRefine/issues/3578))
* The XML importer correctly populates project metadata with import options ([#4566](https://github.com/OpenRefine/OpenRefine/issues/4566))
* When running OpenRefine on Windows without Java, the user is now redirected to our docs about setting up Java ([#4511](https://github.com/OpenRefine/OpenRefine/issues/4511))