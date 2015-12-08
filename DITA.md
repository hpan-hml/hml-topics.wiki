This project will be applying the Darwin Information Typing Architecture (DITA) as a format for technical reference documentation. DITA may be applied for a purpose of developing topically focused documentation resources.

# DITA Versions

This project will be applying [DITA 1.2][dita12]

# DITA Schema 

This project will be applying at least the Document Type Definition (DTD) schema for [DITA 1.2][dita12]

# DITA Tools

## Commentary: Licensing of DITA Tools in Development of the HML TR

In a context of software products, this project endeavors to apply only any software products as are available for application without specific commercial licensing restrictions, moreover such software products as whose software source code is available for contributions by developers. As such, this project endeavors to apply only free/open source software (FOSS) software products, so far as there are FOSS software products available for immediate application in any single software workflow developed in this project. Considering the limited availability of FOSS tools for applications in DITA documentation development, this project may apply any small number of commercially licensed, non-FOSS software products, as principally in a role of the development of documentation to the project. 

Ideally, the number of non-FOSS tools applied in this documentation project shall be minimized, as towards defining a functional subset of the set of available non-FOSS tools in a context of DITA documentation authoring. Concerning such non-FOSS tools as may be normatively applied in the development of this documentation project: A non-FOSS tool should not be applied in this project, unless there is a notable functionality provided by the non-FOSS tool, such that the functionality would not be immediately available of any approximately analogous FOSS tools. 

Commercially licensed software products may be applied, in this project, if only in a context as in which the commercially licensed software products can be meaningfully, functionally replaced with components a FOSS toolchain -- albeit, to any estimable extent of "Added components," such as may be developed as to create an analogous workflow with a complete FOSS toolchain, juxtaposed to any single, commercially licensed toolchain components.

## Oxygen XML

### Licensing - OxygenXML

[Oxygen XML][oxygen] is principally a non-foss software product. 

### Source Access

Source code is available for the OxygenXML Maven Artifact `com.oxygenxml:oxygen:17.1.0`

### Notes

#### OxygenXML - Preferences - Editor - Edit Modes - Author - Profiling - Conditional Text

* Can be imported from a `ditaval` file
* Can be applied for indexing within DITA documents, e.g. such as to develop a manner of a specialized index about AWS service components, associatively with references to document sections describing the respective AWS service components 
* Provides a `String` description field for enumerated property values, such that the `String` description field is not immediately available in [DITA 1.2][dita12]. The `String` description field may be applied as to provide a textual label for each respective conditional processing value.
* See also: [DITA 1.2][dita12], section 2.1.3.6 _[Conditional processing (profiling)](http://docs.oasis-open.org/dita/v1.2/os/spec/archSpec/condproc.html)_

[dita12]: http://dita.xml.org/node/3170
[oxygen]: http://www.oxygenxml.com/