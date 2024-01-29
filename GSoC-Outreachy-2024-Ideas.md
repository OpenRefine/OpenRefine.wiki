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

## Project template

* **Difficulty (rough estimate):** 
* **Description:** 
* **Expected outcomes:** 
* **Skills required/preferred:** 
* **Possible mentors:** 
* **Relevant issues:** 