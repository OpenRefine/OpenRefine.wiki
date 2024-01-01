## New features and improvements
* Keyboard navigation improvements, primarily by @Abbe98
  * Dialogs are focusable ([#5578](https://github.com/OpenRefine/OpenRefine/pull/5578)), by @Abbe98
  * The tab order for reconciliation create and match buttons is fixed ([#5685](https://github.com/OpenRefine/OpenRefine/pull/5685)), by @Abbe98
  * The show/hide left panel is keyboard accessible ([#5852](https://github.com/OpenRefine/OpenRefine/pull/5852)) by @Abbe98
  * Menu buttons in the extension-bar can be opened with the keyboard ([#5853](https://github.com/OpenRefine/OpenRefine/pull/5853)) by @Abbe98
  * Tab buttons are outlined when focused ([#5851](https://github.com/OpenRefine/OpenRefine/pull/5851)) by @Abbe98
  * The element outlines set by the browser are retained ([#5867](https://github.com/OpenRefine/OpenRefine/pull/5867)) by @Abbe98
  * The project permalink can be selected ([#5871](https://github.com/OpenRefine/OpenRefine/pull/5871)) by @Abbe98
  * The button to rename a project can be selected  ([#5868](https://github.com/OpenRefine/OpenRefine/pull/5868)) by @Abbe98
  * The column header buttons are selectable/openable by keyboard ([#5854](https://github.com/OpenRefine/OpenRefine/pull/5854)) by @Abbe98
  * Make action area tabs selectable by keyboard ([#5885](https://github.com/OpenRefine/OpenRefine/pull/5885)) by @Abbe98
  * Make it possible to set custom headers using only the keyboard when fetching urls ([#5886](https://github.com/OpenRefine/OpenRefine/pull/5886)) by @Abbe98
  * The menu system is navigable by keyboard ([#5901](https://github.com/OpenRefine/OpenRefine/pull/5901)) by @Abbe98
  * The "Get data from" menu is keyboard accessible ([#5900](https://github.com/OpenRefine/OpenRefine/pull/5900)) by @Abbe98

* Reconciliation usability improvements, primarily by @ayushrai206 and @Lydiaofficial
  * The waiting screen while guessing reconciliation types is internal to the reconciliation dialog ([#4877](https://github.com/OpenRefine/OpenRefine/issues/4877)) by @ayushrai206
  * The "auto-match" checkbox persists after restarts of OpenRefine ([#4722](https://github.com/OpenRefine/OpenRefine/issues/4722)) by @ayushrai206
  * The documentation of the reconciliation service is displayed in the reconciliation dialog (if available) ([#5784](https://github.com/OpenRefine/OpenRefine/pull/5784)) by @ayushriai206
  * The default types supplied by the reconciliation service are always offered to users ([#4224](https://github.com/OpenRefine/OpenRefine/issues/4224)) by @ayushrai206
  * The reconciliation types are displayed with both name and id ([#5907](https://github.com/OpenRefine/OpenRefine/issues/5907)) by @ayushrai206
  * OpenRefine honours the batch size announced by reconciliation services ([#5603](https://github.com/OpenRefine/OpenRefine/issues/5603)) by @ayushrai206
  * The dialog for the operation to add a column of entity identifiers is improved ([#5998](https://github.com/OpenRefine/OpenRefine/issues/5998)) by @elebitzero
  * Errors encountered by the reconciliation operation are displayed in the grid and are available via the `cell.recon.error` GREL expression ([#3194](https://github.com/OpenRefine/OpenRefine/issues/3194)) by @ayushrai206
  * The interface to select a reconciliation service when reconciling was improved ([#6118](https://github.com/OpenRefine/OpenRefine/pull/6118)) by @ayushrai206, @Lydiaofficial
  * The "Search for match" option is present in cells with reconciliation errors so that they can be fixed manually ([#6192](https://github.com/OpenRefine/OpenRefine/pull/6192)) by @ayushrai206
  * The error messages generated during reconciling are more helpful ([#6111](https://github.com/OpenRefine/OpenRefine/issues/6111)) by @ayushrai206
  * A [new design for the reconciliation dialog was proposed](https://forum.openrefine.org/t/update-on-column-mappings-reconciliation-dialog-redesign/1112) but has not been implemented yet. Your opinion about it is welcome on the forum. By @Lydiaofficial

* Facet improvements, primarily by @elebitzero
  * The height of text facets is fitted to their contents ([#5514](https://github.com/OpenRefine/OpenRefine/pull/5514)) by @elebitzero

* Improvements to linking to specific parts of OpenRefine via URLs
  * It is possible to link to a given home screen panel ([#5597](https://github.com/OpenRefine/OpenRefine/pull/5597)) by @Abbe98
  * The tags used to filter projects are also reflected in the URL ([#5769](https://github.com/OpenRefine/OpenRefine/pull/5769)) by @Abbe98

* Layout improvements to the Wikibase extension
  * Layout improvements in the Wikibase schema editor fixes ([#5449](https://github.com/OpenRefine/OpenRefine/issues/5449)) by @prashasti-7
  * The Wikibase issues tab displays the number of schema validation errors ([#5358](https://github.com/OpenRefine/OpenRefine/issues/5358)) by @SoniaSun810
  * The list of available Wikibase schemas is numbered ([#5893](https://github.com/OpenRefine/OpenRefine/issues/5893)) by @Hisiste

* Applying a list of operations stored in a JSON file is possible without copy and paste ([#5022](https://github.com/OpenRefine/OpenRefine/issue/5022)), by @IjayAbby
* The cluster choice limit is configurable via the preferences ([#5847](https://github.com/OpenRefine/OpenRefine/pull/5847))
* The metadata dialog shows JSON contents in a more readable way ([#5870](https://github.com/OpenRefine/OpenRefine/pull/5870)) by @Abbe98
* OpenRefine is known to be compatible with Java versions 11 to 20 ([#5930](https://github.com/OpenRefine/OpenRefine/pull/5930)) by @wetneb
* URIs with the `geo:` protocol are rendered as links in cells ([#5940](https://github.com/OpenRefine/OpenRefine/pull/5940)) by @Abbe98
* Project archives can be imported via URL ([#5431](https://github.com/OpenRefine/OpenRefine/issues/5431)) by @SoniaSun810
* A Windows installer is available on top of the existing zip distribution. We no longer publish zip distribution without embedded Java. Do [let us know](https://forum.openrefine.org/t/releasing-3-8-beta1/1136/4) if this is a problem for you. ([#3224](https://github.com/OpenRefine/OpenRefine/issues/3224)) by @dori4n

## GREL changes
* The `forRange` GREL function accepts negative increments ([#5520](https://github.com/OpenRefine/OpenRefine/issues/5520)) by @Huishin-pie
* Accessing the `record` & `columnNames` fields works again ([#5633](https://github.com/OpenRefine/OpenRefine/issues/5633)) by @tfmorris
* The `split()` function filters trailing empty token when there is a trailing string separator and leading empty token when there is a leading pattern separator match ([#5587](https://github.com/OpenRefine/OpenRefine/issues/5587)) by @tfmorris
* The `replaceEach()` function is more faithful to its documentation ([#5463](https://github.com/OpenRefine/OpenRefine/issues/5463)) by @Huishin-pie
* The `cross()` function returns an empty list on no match ([#5531](https://github.com/OpenRefine/OpenRefine/issues/5531)) by @jenny-Musah
* The `length()` function returns the number of keys in object ([#5991](https://github.com/OpenRefine/OpenRefine/issues/5991)) by @tfmorris
* The `forEachIndex()` control supports JSON objects and arrays ([#3147](https://github.com/OpenRefine/OpenRefine/issues/3147)) by @tfmorris

## Bug fixes
* The reconciliation dialog does not suggest properties specific to a type when "No Type" is selected ([#5523](https://github.com/OpenRefine/OpenRefine/issues/5523)) by @tfmorris
* The text facet windows to their content ([#5513](https://github.com/OpenRefine/OpenRefine/issues/5513)) by @elebitzero
* The facets panel does not shift vertically on refresh ([#5610](https://github.com/OpenRefine/OpenRefine/issues/5610)) by @elebitzero
* The word facet uses an internationalized word separator instead of just space characters ([#557](https://github.com/OpenRefine/OpenRefine/issues/557)) by @tfmorris
* The HTTP proxy configuration is correctly handled ([#5476](https://github.com/OpenRefine/OpenRefine/issues/5476)) by @tledoux
* The 'Facet choices' dialog does not bleed over the dialog window on resize. ([#5619](https://github.com/OpenRefine/OpenRefine/pull/5619)) by @elebitzero
* The memory usage display shows up correctly on project creation ([#5665](https://github.com/OpenRefine/OpenRefine/issues/5665)) by @elebitzero
* The readability of the no-projects message is improved ([#5679](https://github.com/OpenRefine/OpenRefine/pull/5679)) by @Abbe98
* The visual style of the database import panel is more consistent with the rest of the application ([#5548](https://github.com/OpenRefine/OpenRefine/issues/5548)) by @Abbe98

* Made it so dialogs cannot be dragged past the top of the window ([#5724](https://github.com/OpenRefine/OpenRefine/pull/5724)) by @elebitzero
* Fix style of project creation progress bar. Closes #5741. by @wetneb
* ensure the clipboard import input does not overflow in narrow windows ([#5753](https://github.com/OpenRefine/OpenRefine/pull/5753)) by @Abbe98
* Style the input type=file button as other buttons #5743  by @Abbe98
* Don't swallow exception on error. Refs #5772 ([#5785](https://github.com/OpenRefine/OpenRefine/pull/5785)) by @tfmorris
* Made it so numeric facets are properly refreshed when switching tabs ([#5781](https://github.com/OpenRefine/OpenRefine/pull/5781)) by @elebitzero
* Closes #4625. Manages importing URL with illegal characters ([#5787](https://github.com/OpenRefine/OpenRefine/pull/5787)) by @yeungven
* Fix usage of MediaWiki API in auto-completion for fields in the Wikibase schema ([#5809](https://github.com/OpenRefine/OpenRefine/pull/5809)) Fixes #5716. by @SoniaSun810
* Fix problem with frequent writes to metadata files Closes #3805. by @ComgLq24
* Flush precompute cache on revert of RowRemovalOperation Fixes #5799 by @tfmorris
* Fix escaping of column names in SQL exporter ([#5835](https://github.com/OpenRefine/OpenRefine/pull/5835)) by @mahika2
* Improve DOM update of the star/flag action Closes #5738 by @SoniaSun810
* fix pointer cursor in column headers ([#5869](https://github.com/OpenRefine/OpenRefine/pull/5869)) by @Abbe98
* Default "Use quote as separator" to False for TSV import Closes #3853. by @jnchen1
* Fixed the issue with transpose so it treats blank cells as null ([#5862](https://github.com/OpenRefine/OpenRefine/pull/5862)) by @skhoylow8
* Skip Wikibase edits on deleted items. ([#5895](https://github.com/OpenRefine/OpenRefine/pull/5895)) by @wetneb
* Remove maximum Java version on Windows. Closes #5583. by @wetneb
* Wikibase: Layout and label changes to schema alignment tab ([#5935](https://github.com/OpenRefine/OpenRefine/pull/5935)) by @Abbe98
* Added auto cluster checkbox to cluster dialog ([#5898](https://github.com/OpenRefine/OpenRefine/pull/5898)) by @elebitzero
     * Added preference for auto cluster ([#5974](https://github.com/OpenRefine/OpenRefine/pull/5974))
* Fix: Reconciliation services can be added multiple times ([#5964](https://github.com/OpenRefine/OpenRefine/pull/5964))
* fix custom metadata edit action ([#5973](https://github.com/OpenRefine/OpenRefine/pull/5973)) Fixes #5722
* CSV Byte Order Mark (BOM) support. Fixes #1241 ([#6025](https://github.com/OpenRefine/OpenRefine/pull/6025)) by @tfmorris
* Remove SQL keyword checking. Fixes #6019 ([#6022](https://github.com/OpenRefine/OpenRefine/pull/6022)) by @tfmorris
* Extract view/link URL for reconciled cells #1457 ([#5960](https://github.com/OpenRefine/OpenRefine/pull/5960)) by @ayushrai206
* Commons: Widen file name scrutinizer regex pattern ([#5814](https://github.com/OpenRefine/OpenRefine/pull/5814)) by @santi4o, Widen regex of allowed characters in Commons filenames. ([#6227](https://github.com/OpenRefine/OpenRefine/pull/6227)) by @wetneb. Closes #5656
* Fix case sensitive string sort. Fixes #6047 ([#6050](https://github.com/OpenRefine/OpenRefine/pull/6050)) by @tfmorris
* Fix launch in snap mode ([#6065](https://github.com/OpenRefine/OpenRefine/pull/6065)) by @kristbaum
* Add missing space in facet sorting ([#6072](https://github.com/OpenRefine/OpenRefine/pull/6072))
* Make sure all mock http server requests have timeouts. Fixes #6099 ([#6100](https://github.com/OpenRefine/OpenRefine/pull/6100)) by @tfmorris
* Switch to uniVocity CSV parser. Fixes #2268 & #1372  ([#6098](https://github.com/OpenRefine/OpenRefine/pull/6098)) by @tfmorris
* Improved property selection in reconciliation dialog ([#6060](https://github.com/OpenRefine/OpenRefine/pull/6060)) by @elebitzero
* Return error, not null, on bad URL. Fixes #6137. ([#6141](https://github.com/OpenRefine/OpenRefine/pull/6141)) by @tfmorris
* Fix bzip2 import and add support for concatenated compressed streams ([#6130](https://github.com/OpenRefine/OpenRefine/pull/6130)) by @tfmorris
* Improved type selection in recon dialog ([#6131](https://github.com/OpenRefine/OpenRefine/pull/6131)) by @elebitzero
* Add missing space in "add column based on reconciled values" dialog ([#6151](https://github.com/OpenRefine/OpenRefine/pull/6151)) by @SrinathKadam048
* Localize dates on Open Project page. Fixes #6172. ([#6173](https://github.com/OpenRefine/OpenRefine/pull/6173)) by @tfmorris
* Made text selectable in alert dialog ([#6198](https://github.com/OpenRefine/OpenRefine/pull/6198)) by @elebitzero
* Make UI update when matching cell. ([#6239](https://github.com/OpenRefine/OpenRefine/pull/6239)) by @elebitzero
* Make sure encoding is set before fetching writer. Fixes #6063 ([#6242](https://github.com/OpenRefine/OpenRefine/pull/6242)) by @tfmorris

## Performance improvements
* make project initialization requests in parallel ([#5941](https://github.com/OpenRefine/OpenRefine/pull/5941)) by @Abbe98
* Don't write newly read projects before they're modified ([#6026](https://github.com/OpenRefine/OpenRefine/pull/6026)) by @tfmorris
* Defer initialization of Jython interpeter from startup ([#6175](https://github.com/OpenRefine/OpenRefine/pull/6175)) by @tfmorris

## For developers
* The timestamps for project changes have been migrated to UTC time objects ([#3047](https://github.com/OpenRefine/OpenRefine/issues/3047)), Switch HistoryEntry to Instant from OffsetDateTime(at UTC) ([#6176](https://github.com/OpenRefine/OpenRefine/pull/6176))
* We migrated from using `.less` to `.css` for our stylesheets. Extensions should still be able to use `.less` but are encouraged to migrate to using CSS variables instead ([#5525](https://github.com/OpenRefine/OpenRefine/pull/5525)). This is part of an ongoing effort to offer a dark mode ([#3017](https://github.com/OpenRefine/OpenRefine/pull/3017)) by @Abbe98, @elebitzero
* Extensions can now register commands which can respond to HTTP HEAD requests ([#6097](https://github.com/OpenRefine/OpenRefine/pull/6097))
* The `get-all-preferences-command` now respond to HTTP GET requests. HTTP POST requests are still supported but extensions and clients are encouraged to migrate ([#5850](https://github.com/OpenRefine/OpenRefine/pull/5850)) by @Abbe98
* The `create-project-from-upload` command can now be used to set a project description and creator ([#5739](https://github.com/OpenRefine/OpenRefine/pull/5739))
* make it optional for action areas to implement a resize function ([#5598](https://github.com/OpenRefine/OpenRefine/pull/5598)) by @Abbe98
* project tags: expose tag name in a data attribute ([#5590](https://github.com/OpenRefine/OpenRefine/pull/5590)) by @Abbe98
* API: Add HTTP HEAD support to commands ([#6097](https://github.com/OpenRefine/OpenRefine/pull/6097)) by @Abbe98
