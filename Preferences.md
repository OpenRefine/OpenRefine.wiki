JVM preferences are many... refer to [official Java documentation](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/java.html) for those.

For OpenRefine preferences...
Unfortunately, we were not consistent in how we wired up the PreferenceStore.  But if you look in each of these files from this search, you will see many of them, like the listFacet.limit you found:

https://github.com/OpenRefine/OpenRefine/search?p=2&q=getPreferenceStore%28%29&unscoped_q=getPreferenceStore%28%29

TODO:

- [ ] Update our code so that its easy for us to know what so we can pre-populate the PreferencesStore and UI grid and always show the user the preferences available that can be set in the UI. Probably extend this along with updates where PreferenceStore is used. https://github.com/OpenRefine/OpenRefine/blob/master/main/src/com/google/refine/commands/GetAllPreferencesCommand.java

Expressions (Json Array)
- scripting.starred-expressions (https://github.com/OpenRefine/OpenRefine/blob/master/main/src/com/google/refine/commands/expr/ToggleStarredExpressionCommand.java#L23)
Example: `"expressions":["code":"value.toString()"]`
- scripting.expressions (https://github.com/OpenRefine/OpenRefine/blob/master/main/src/com/google/refine/commands/expr/LogExpressionCommand.java#L57)
- globalExpressions (https://github.com/OpenRefine/OpenRefine/blob/master/main/src/com/google/refine/commands/expr/GetExpressionHistoryCommand.java#L81)

## Preferences

Language
- `userLang` (Default is `en` for English)

Facets
- `ui.browsing.listFacet.limit`
- `ui.browsing.pageSize`

Google Drive Timeouts
- `googleConnectTimeOut`
- `googleReadTimeOut`

Export Template
- `exporters.templating.template`

Reconciliation
- `reconciliation.standardServices`  (Json Array)
- `cell-ui.previewMatchedCells` (boolean)


Wikidata (Json Array)
- `"wikidata_credentials":["username", "password"]`

## Deprecated Preferences
Metadata (Json Array) (These fields not currently available)
- USER_NAME
- projectName
- projectTags
- title
- homepage
- image
- license
- encoding
- userMetadata
- customMetadataColumns
- ??? @jackyq2015 will have to document these.

