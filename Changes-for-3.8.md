## New features
* Adds a fix to fit the text facet windows to their content (#5514) by @elebitzero
* make dialogs focusable (#5578) and fix the tab order for reconciliation create and match buttons (#5685) by @Abbe98
* Make it possible to link to a given home screen panel (#5597) by @Abbe98
    * open project: move tag filter state from URL hash to query params (#5769)
* Change waiting screen while guessing reconciliation types to be internal to the reconciliation dialog #4877 by @ayushrai206
* reconciliation: add a preference for default automatch option #4722 by @ayushrai206
* Layout improvements in the Wikibase schema editor fixes #5449 by @prashasti-7
* Apply operation json from a file (#5748)
* make the show/hide left panel keyboard accessible (#5852) by @Abbe98
* menu buttons in the extension-bar can now be opened with the keyboard (#5853) by @Abbe98
* add an outline to tab buttons when focused (#5851) by @Abbe98
* Make cluster choice limit configurable via preferences (#5847)
* do not remove element outlines set by the browser (#5867) by @Abbe98
* project-permalink: keyboard support (#5871) by @Abbe98
* make the rename-project-button usable from the keyboard (#5868) by @Abbe98
* make the column header buttons selectable/openable by keyboard (#5854) by @Abbe98
* metadata dialog: pretty print JSON for readability (#5870) by @Abbe98
* Make Wikibase issues tab display the number of schema validation errors  (#5859) by @SoniaSun810
* make action area tabs selectable by keyboard (#5885) by @Abbe98
* Make it possible to set custom headers using only the keyboard when fetching urls (#5886) by @Abbe98
* Add reconciliation service's documentation link (#5784) by @ayushriai206
* Make the menu system navigable by keyboard (#5901) by @Abbe98
* Always include the default types supplied in the reconciliation manifest (#5906) by @ayushrai206
* Display reconciliation default types with both name and id (Closes #5907) by @ayushrai206
* Make the "Get data from" menu keyboard accessible (#5900) by @Abbe98
*  Bump Java's maximum version to 20 (#5930) by @wetneb
* render geo: URIs as links in cells (#5940) by @Abbe98
* make project initialization requests in parallel (#5941) by @Abbe98
* Support for importing a project via url (#5892) by @SoniaSun810
* Add Windows installer using InnoSetup 6 (#5833) by @dori4n
* Add numbering to the list of Wikibase schemas (#5976) by @Hisiste
* Respect reconciliation batch size announced by the service (#5992) by @ayushrai206
* Issue 5998 entity identifiers dialog improvements (#6021) by @elebitzero
* Add double quotes to column in title. (#6046) by @elebitzero
* Store reconciliation errors in cell.recon.error (#6006) by @ayushrai206
* Simplifies the reconciliation service dialog (#6118) by @ayushrai206
* Adds the Search for match option (#6192) by @ayushrai206
*  Improve error messages in reconciliation operation (#6191) by @ayushrai206

## GREL changes
* The `forRange` GREL function was improved to accept negative increments ([#5520](https://github.com/OpenRefine/OpenRefine/issues/5520)) by @Huishin-pie
* Fix accessor for "record" & "columnNames" field, Fixes #5633 by @tfmorris
* Changes split() to filter trailing empty token when there's a trailing string separator and leading empty token when there's a leading pattern separator match. Fixes #5587
* Fix a bug of object array conversion and adjust error message (#5650) by @Huishin-pie
* Make cross function return empty list on no match (#5713) by @jenny-Musah
* length() returns # of keys in object. Fixes #5991 (#5994) by @tfmorris
* Add support for JSON Objects to forEachIndex() control (Fixes #3147) by @tfmorris
* Fix case sensitive string sort. Fixes #6047 (#6050) by @tfmorris

## Bug fixes
* Clear selected type when "No Type" is selected. Fixes #5523 by @tfmorris
* Adds a fix to fit the text facet windows to their content (#5514) by @wetneb
* Added a fix to stop the facets panel from shifting on refresh (#5611) by @elebitzero
* Use internationalized word separator. Fixes #557. by @tfmorris
* Handle proxy configuration, closes #5476 by @tledoux
* Added a fix to prevent the 'Facet choices' dialog from bleeding over the dialog window on resize. (#5619) by @elebitzero
* Ensures that there is at least one reconciliation service in the selection. (#5632) by @elebitzero
* Fixed the memory usage display to show up correctly on project creation. (#5666) by @elebitzero
* improve readability of the no-projects message (#5679) by @Abbe98
* database extension: drop Bootstrap and Pure #5548 (#5550) by @Abbe98
* Made it so dialogs cannot be dragged past the top of the window (#5724) by @elebitzero
* Fix style of project creation progress bar. Closes #5741. by @wetneb
* ensure the clipboard import input does not overflow in narrow windows (#5753) by @Abbe98
* Style the input type=file button as other buttons #5743  by @Abbe98
* Don't swallow exception on error. Refs #5772 (#5785) by @tfmorris
* Made it so numeric facets are properly refreshed when switching tabs (#5781) by @elebitzero
* Closes #4625. Manages importing URL with illegal characters (#5787) by @yeungven
* Fix usage of MediaWiki API in auto-completion for fields in the Wikibase schema (#5809) Fixes #5716. by @SoniaSun810
* Fix problem with frequent writes to metadata files Closes #3805. by @ComgLq24
* Flush precompute cache on revert of RowRemovalOperation Fixes #5799 by @tfmorris
* Fix escaping of column names in SQL exporter (#5835) by @mahika2
* Improve DOM update of the star/flag action Closes #5738 by @SoniaSun810
* fix pointer cursor in column headers (#5869) by @Abbe98
* Default "Use quote as separator" to False for TSV import Closes #3853. by @jnchen1
* Fixed the issue with transpose so it treats blank cells as null (#5862) by @skhoylow8
* Skip Wikibase edits on deleted items. (#5895) by @wetneb
* Remove maximum Java version on Windows. Closes #5583. by @wetneb
* Wikibase: Layout and label changes to schema alignment tab (#5935) by @Abbe98
* Added auto cluster checkbox to cluster dialog (#5898) by @elebitzero
     * Added preference for auto cluster (#5974)
* Fix: Reconciliation services can be added multiple times (#5964)
* fix custom metadata edit action (#5973) Fixes #5722
* CSV Byte Order Mark (BOM) support. Fixes #1241 (#6025) by @tfmorris
* Remove SQL keyword checking. Fixes #6019 (#6022) by @tfmorris
* Extract view/link URL for reconciled cells #1457 (#5960) by @ayushrai206
* Commons: Widen file name scrutinizer regex pattern (#5814) by @santi4o, Widen regex of allowed characters in Commons filenames. (#6227) by @wetneb. Closes #5656
* Fix launch in snap mode (#6065) by @kristbaum
* Add missing space in facet sorting (#6072)
* Make sure all mock http server requests have timeouts. Fixes #6099 (#6100) by @tfmorris
* Switch to uniVocity CSV parser. Fixes #2268 & #1372  (#6098) by @tfmorris
* Improved property selection in reconciliation dialog (#6060) by @elebitzero
* Return error, not null, on bad URL. Fixes #6137. (#6141) by @tfmorris
* Fix bzip2 import and add support for concatenated compressed streams (#6130) by @tfmorris
* Improved type selection in recon dialog (#6131) by @elebitzero
* Add missing space in "add column based on reconciled values" dialog (#6151) by @SrinathKadam048
* Localize dates on Open Project page. Fixes #6172. (#6173) by @tfmorris
* Made text selectable in alert dialog (#6198) by @elebitzero
* Make UI update when matching cell. (#6239) by @elebitzero
* Make sure encoding is set before fetching writer. Fixes #6063 (#6242) by @tfmorris

## Performance improvements
* Don't write newly read projects before they're modified (#6026) by @tfmorris
* Defer initialization of Jython interpeter from startup (#6175) by @tfmorris

## For developers
* The timestamps for project changes have been migrated to UTC time objects ([#3047](https://github.com/OpenRefine/OpenRefine/issues/3047)), Switch HistoryEntry to Instant from OffsetDateTime(at UTC) (#6176)
* We migrated from using `.less` to `.css` for our stylesheets. Extensions should still be able to use `.less` but are encouraged to migrate to using CSS variables instead ([#5525](https://github.com/OpenRefine/OpenRefine/pull/5525)). This is part of an ongoing effort to offer a dark mode (#3017) by @Abbe98, @elebitzero
* Extensions can now register commands which can respond to HTTP HEAD requests ([#6097](https://github.com/OpenRefine/OpenRefine/pull/6097))
* The `get-all-preferences-command` now respond to HTTP GET requests. HTTP POST requests are still supported but extensions and clients are encouraged to migrate ([#5850](https://github.com/OpenRefine/OpenRefine/pull/5850)) by @Abbe98
* The `create-project-from-upload` command can now be used to set a project description and creator ([#5739](https://github.com/OpenRefine/OpenRefine/pull/5739))
* make it optional for action areas to implement a resize function (#5598) by @Abbe98
* project tags: expose tag name in a data attribute (#5590) by @Abbe98
* API: Add HTTP HEAD support to commands (#6097) by @Abbe98