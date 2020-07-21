OpenRefine Preferences for the Preferences page (in progress - feel free to add!):

Setting | Key | Value syntax | Default | Example
-- | -- | -- | -- | --
Interface language | userLang | ISO 639-1 two-digit code | en | fr
Maximum facets | ui.browsing.listFacet.limit | Number | 2000 | 5000
Rows per page|ui.browsing.pageSize|Array (integers)|[5,10,25,50]|(not functional until v3.5)
Timeout for Google Drive import|googleReadTimeOut|Number (microseconds?)|180000 (actually set to "3*60000" in the code)|500000
Timeout for Google Drive authorization|googleConnectTimeOut|Number (microseconds?)|180000 (actually set to "3*60000" in the code)|500000
Maximum lag for Wikidata edit retries|wikibase.upload.maxLag|Number (seconds)|5|
Reconciliation preview|cell-ui.previewMatchedCells|True/False|false|
_the following rows_|_aren't publicly_|_editable values_
?|scripting.starred-expressions||
?|scripting.expressions|
?|globalExpressions|
Export Template|exporters.templating.template|
?|reconciliation.standardServices|
?|cell-ui.previewMatchedCells|
Wikidata credentials|wikidata_credentials|["username", "password"]|Not actually used by users - only used to erase credentials?|

We may not need the "example" category but I think as we advance into more niche preferences it may prove its usefulness.

Unfortunately, we were not consistent in how we wired up the PreferenceStore.  If you look in each of these files from this search, you will see many of them:
https://github.com/OpenRefine/OpenRefine/search?p=2&q=getPreferenceStore%28%29&unscoped_q=getPreferenceStore%28%29

TODO:
- [ ] Update our code so that its easy for us to know what so we can pre-populate the PreferencesStore and UI grid and always show the user the preferences available that can be set in the UI. Probably extend this along with updates where PreferenceStore is used. https://github.com/OpenRefine/OpenRefine/blob/master/main/src/com/google/refine/commands/GetAllPreferencesCommand.java

## Preferences

Expressions (Json Array)
- `scripting.starred-expressions`
- `scripting.expressions`
- `globalExpressions`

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



## Project metadata fields
<!-- these fields do not belong here - project metadata fields are different from preferences -->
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



## JVM Preferences (not set on the Preferences page):

* refine.autoreload - false
* refine.autosave -  5 (minutes)
* refine.connection.max_idle_time - 60000
* refine.context_path - /
* refine.data_dir
* refine.development - false
* refine.headless - false
* refine.host - 127.0.0.1
* refine.max_form_content_size - 1048576
* refine.memory - 1400 MB (set at JVM startup, so informational only)
* refine.port - 3333
* refine.queue.idle_time - 60 
* refine.queue.max_size - 300
* refine.queue.size - 30
* refine.scanner.period - 1
* refine.verbosity - info
* refine.webapp - main/webapp

(from https://github.com/OpenRefine/OpenRefine/issues/1677#issuecomment-648335037) 


JVM preferences are many... refer to [official Java documentation](https://docs.oracle.com/javase/8/docs/technotes/tools/windows/java.html) for those.

