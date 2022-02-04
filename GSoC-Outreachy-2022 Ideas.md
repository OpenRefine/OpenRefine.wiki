Here is a non-exhaustive list of projects which would potentially be suitable for an intern over the summer. We highly encourage prospective interns to also join our [Users mailing list](https://groups.google.com/forum/#!forum/openrefine-dev) to see real use cases.

OpenRefine's participation in Google Summer of Code or Outreachy for 2022 has **not been confirmed yet**. We will only apply to those programs if we gather enough prospective mentors and project ideas.

Feel free to get in touch with us via [Gitter](https://gitter.im/OpenRefine/OpenRefine) or [the mailing list](https://groups.google.com/forum/#!forum/openrefine-dev) if you are interested. If we participate in Google Summer of Code, we will also welcome spontaneous applications on projects of your own choosing.

## Implement a SPARQL importer

* **Difficulty:** easy
* **Description:** SPARQL is a query language that can be used to get tabular data out of a triple store. It would be great if users could directly create a project from a SPARQL query to a given SPARQL endpoint without downloading the query results themselves, similarly to the existing SQL integration. There could be some interplay with reconciliation (the importer could create reconciled values directly).
* **Expected outcomes:** a new importer would be added, either in the core software or as an extension
* **Skills required/preferred:** this will require both backend (Java) and frontend (HTML/CSS/JS) work. Familiarity with RDF and SPARQL would also help.
* **Possible mentors:** [@wetneb](https://github.com/wetneb)
* **Relevant issues:** [#1212](https://github.com/OpenRefine/OpenRefine/issues/1212) and [some Documentation links discussion](https://groups.google.com/forum/?utm_medium=email&utm_source=footer#!msg/openrefine/lz7ac9ONro0/wFvg8WNoCAAJ) 

## Server-side localization

* **Difficulty:** easy
* **Description:** We are currently only able to translate messages generated in our web frontend. Some messages shown to the user are generated in the backend, and those are always in English, without the possibility to translate them. This project would introduce a mechanism to localize the backend too.
* **Expected outcomes:** a new mechanism would be introduced to easily generate translatable messages from the backend. The translation files would be exposed to Weblate, so that our existing community of translators can also translate the backend.
* **Skills required/preferred:** this will primarily require work on the backend (Java) but some light frontend work might be required too. Familiarity with localization best practices could help.
* **Possible mentors:** [@wetneb](https://github.com/wetneb)
* **Relevant issues:** [#2443](https://github.com/OpenRefine/OpenRefine/issues/2443)

## User-defined clustering

* **Difficulty:** medium
* **Description:** Our binning clusterers let the user choose between various methods to generate bins in which the values are spread. Extensions can define new binning methods, but writing an extension is still quite some work. It would be even better if users could simply provide an expression (GREL, Jython, Clojure…) which would compute the bin in which a given value falls in. That would potentially let users better adapt the binning strategy to their own uses cases.
* **Expected outcomes:** A new clustering method which accepts a user-defined expression
* **Skills required/preferred:** both the backend (Java) and frontend (HTML/CSS/JS) will need adapting
* **Possible mentors:** [@wetneb](https://github.com/wetneb)
* **Relevant issues:** [#4301](https://github.com/OpenRefine/OpenRefine/issues/4301)

## Template

* **Difficulty:** 
* **Description:**
* **Expected outcomes:** 
* **Skills required/preferred:**
* **Possible mentors:** 
* **Relevant issues:** 