Here is a list of projects which could be internship topics for OpenRefine's participation in [Outreachy](https://www.outreachy.org/) or [Google Summer of Code](https://summerofcode.withgoogle.com/) in 2024.

Potential mentors are encouraged to add their project descriptions here, following the template below. For examples, you can check out the previous years: [[GSoC Outreachy 2023 Ideas]], [[GSoC Outreachy 2022 Ideas]] and [[GSoC 2020 Ideas]]. We are coordinating our participation in those programmes in [this thread](https://forum.openrefine.org/t/participation-in-google-summer-of-code-and-or-outreachy/1178).

## Support for the new reconciliation protocol

* **Difficulty (rough estimate):** medium
* **Description:** The reconciliation feature in OpenRefine relies on [a unified protocol](https://www.w3.org/community/reports/reconciliation/CG-FINAL-specs-0.2-20230410/), which is used to communicate with various web services offering data matching functionalities for various data sources. The [W3C Entity Reconciliation Community Group](https://www.w3.org/community/reconciliation/) has been working on [a new version of this protocol](https://reconciliation-api.github.io/specs/draft/), addressing a number of problems in the current one.
For instance, it is currently very cumbersome to reconcile entities in OpenRefine when one does not have a column with names of those entities, because the existing protocol assumes that those names must always be provided ([#6044](https://github.com/OpenRefine/OpenRefine/issues/6044)). We would like to add support for the new protocol to address this issue, and various others (see below). We would like to maintain support for the existing protocol, so that existing reconciliation services continue to work.
As we do this work, we might be able to bring up issues to the W3C group, so that the new specifications can be improved accordingly.
This might be a good opportunity to clean up our current reconciliation code so that it bases itself on [an external library](https://github.com/wetneb/ReconToolkit) instead.
* **Expected outcomes:** OpenRefine can use reconciliation services which implement the new API, and this addresses at least some of the user-facing issues listed below.
* **Skills required/preferred:** JavaScript & Java
* **Possible mentors:** [@wetneb](https://github.com/wetneb), perhaps jointly with [@ayushrai206](https://github.com/ayushrai206)?
* **Relevant issues:** [#6234](https://github.com/OpenRefine/OpenRefine/issues/6234), [#6053](https://github.com/OpenRefine/OpenRefine/issues/6053), [#6044](https://github.com/OpenRefine/OpenRefine/issues/6044), [#4715](https://github.com/OpenRefine/OpenRefine/issues/4715), [#3139](https://github.com/OpenRefine/OpenRefine/issues/3139), [#2332](https://github.com/OpenRefine/OpenRefine/issues/2332), [#2075](https://github.com/OpenRefine/OpenRefine/issues/2075)

## New operation to add blank rows to a project

* **Difficulty (rough estimate):** easy
* **Description:** Sometimes people use OpenRefine not just for data cleaning, but also for data entry. In such contexts, it is convenient to be able to add more rows to a project, so that one can add more data in those rows. Although this is slightly outside of OpenRefine's original intended use, it is a highly requested feature. It used to be supported by [an extension](https://github.com/ostephens/refine-gokbutils) which does not work for recent versions of OpenRefine anymore. Therefore, we propose to add this functionality in the core tool directly.
* **Expected outcomes:** OpenRefine has a new operation, discoverable from its interface, letting users add more rows to a project
* **Skills required/preferred:** JavaScript & Java
* **Possible mentors:** [@wetneb](https://github.com/wetneb)
* **Relevant issues:** [#1855](https://github.com/OpenRefine/OpenRefine/issues/1855)

## Create an official guide to develop extensions

* **Difficulty (rough estimate):** hard
* **Description:** OpenRefine's functionality can be augmented via extensions. However, the process of developing and maintaining such extensions is [not very well documented](https://openrefine.org/docs/technical-reference/writing-extensions). This means that it is hard to maintain extensions and keep them working with newer versions of OpenRefine. The goal of this project would be to improve this by:
   * cleaning up the existing documentation, making sure it is up to date and provides all the necessary information. We may take inspiration from external resources written on this subject, such as [Giuliano Tortoreto's guide](https://github.com/giTorto/OpenRefineExtensionDoc/raw/master/main.pdf) or [Owen Stephen's blog post](http://www.meanboyfriend.com/overdue_ideas/2017/05/writing-an-extension-to-add-new-grel-functions-to-openrefine/). For instance, one important workflow that we have not documented yet is how to run OpenRefine in debugging mode to debug a third-party extension, and documenting that would be of great help to extension developers.
   * provide a "model" extension, following the best practices (Java and Cypress tests, CI, only using clearly documented extension points), that people can take inspiration from. As an example extension, we could for instance implement an OAI-PMH importer. The [OAI-PMH](https://www.openarchives.org/pmh/) protocol is a standard that libraries, archives or other scholarly repositories use to expose collections of documents. The protocol can be used to retrieve the list of documents available in the collection, with standardized metadata.
It is supported by [thousands of repositories covering a wide range of domains](http://www.openarchives.org/Register/BrowseSites).
Currently, there is no simple way to import data from such a repository into OpenRefine. With an OAI-PMH extension, the user would be able to create a project by providing an OAI-PMH endpoint, alongside other parameters to configure the ingestion of records (such as an OAI "set" to restrict the download to). The extension would then take care of making the appropriate calls to the endpoint, handling pagination and translating the results into a table suitable for further processing in OpenRefine.
* **Expected outcomes:** We have a great documentation to write extensions and are able to point to an extension that follows all the best practices we recommend
* **Skills required/preferred:** proficiency Java and Javascript
* **Possible mentors:** [@wetneb](https://github.com/wetneb)
* **Relevant issues:** (none yet)

## Project template

* **Difficulty (rough estimate):** 
* **Description:** 
* **Expected outcomes:** 
* **Skills required/preferred:** 
* **Possible mentors:** 
* **Relevant issues:** 