# Overview

This project will be applying the Darwin Information Typing Architecture (DITA). DITA, as an XML schema, represents a format for technical reference documentation. DITA may be applied for a purpose of developing topically focused documentation resources.

# DITA Schema 

## DITA Schema Versions

This project will be applying [DITA 1.2][dita12]

## DITA Schema Formats

This project will be applying at least the normative Document Type Definition (DTD) schema for [DITA 1.2][dita12]. The [DITA 1.2][dita12] schema is also available in a normative edition, in the XML Schema Definition (XSD) format. Both normative editions of the DITA 1.2 schema are referenced in the text, _[Darwin Information Typing Architecture (DITA) Version 1.2][dita12_html]_

* [DITA 1.2 DTD (Zip archive)](http://docs.oasis-open.org/dita/v1.2/os/DITA1.2-dtds.zip)
* [DITA 1.2 XSD (Zip archive)](http://docs.oasis-open.org/dita/v1.2/os/DITA1.2-xsds.zip) 

Unofficial editions of the DITA schema may be available in RELAX NG XML (RNG) and RELAX NG Compact (RNC) schema formats.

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

#### Conditional Formatting with DITA `ditaval` and OxygenXML Preferences

[OxygenXML][oxygen], as a desktop application, provides a _user preferences_ field for specification of _conditional formatting_ values, in a manner as analogous to DITA `ditaval` definitions. Within a documentation project, a _conditional formatting_ definition may be applied such as to ensure that specific content will be specially _annotated_ or altogether _excluded_ from output documents.

The _user preferences_ field for specifying _conditional formatting_ in [OxygenXML][oxygen] may be defined in a context either of a user's primary [OxygenXML][oxygen] installation, or in a context as would be specific to any single _project_ whose content is being edited in [OxygenXML][oxygen]. Once defined in [OxygenXML][oxygen], the _conditional formatting_ values may be applied in creation of new DITA document sections, such as when creating DITA `ditamap` and DITA `topic` documents.

The _conditional formatting_ values can be configured within [OxygenXML][oxygen], in the application's _Options - Preferences_ window, under the configuration heading: _Editor - Edit Modes - Author - Profiling - Conditional Text_.

The conditional formatting values can be imported from a `ditaval` file. Ideally, a `ditaval` file would serve to provide a platform-agnostic definition of the respective _conditional formatting_ values, such that the `ditaval` file may be shared across individual projects.

Further notes about the conditional formatting values, in an abbreviated manner:

* Provides an effective superclass of DITA `prop` and `revprop` elements

* Provides a `String` description field for enumerated property values (i.e. values analogous to the `val` atribute of DITA `prop` and `revprop` elements), such that the `String` description field is not immediately available in [DITA 1.2][dita12]. The `String` description field may be applied as to provide a textual label for each respective conditional processing value. This `String` description field may be functionally emulated, in a cross-platform manner, by applying an `rdfs:label` attribute to each respective `ditaval` `prop` element -- however, such an extension might not be immediately recognized by [OxygenXML][oxygen]

* Can be applied for indexing within DITA documents -- e.g. such as to develop a manner of a specialized _index_ about AWS _service components_, associatively with references to document sections describing the respective AWS service components 

* May be applied in a manner as analogous to the DocBook `remark` element.

* See also: [DITA 1.2][dita12], section 2.1.3.6 _[Conditional processing (profiling)](http://docs.oasis-open.org/dita/v1.2/os/spec/archSpec/condproc.html)_

[dita12]: http://dita.xml.org/node/3170
[dita12_html]: http://docs.oasis-open.org/dita/v1.2/spec/DITA1.2-spec.html
[oxygen]: http://www.oxygenxml.com/
[ixia_ditaval]:http://www.ixiasoft.com/en/products/dita-cms/documentation/4-1/dita-cms-user-guide-xmetal/profiling-and-conditional-processing/using-ditaval-files-conditional-processing/