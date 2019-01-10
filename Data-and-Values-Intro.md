[//]: # (Please put comments like this one into the text to communicate with other OBI-ers)

* [Introduction](#introduction-to-obi-process-and-data-modelling)
* [Data Collection](##data-collection)
    * [Value specifications vs data properties](#value-specifications-vs-data-properties)
    * [Time stamped datums](#time-stamped-datums)


# Introduction to OBI process and data modelling

*One of OBI's missions, to model the logical structure of experimental assays, requires a close study of entity attributes, processes and their participants, and data being collected. Below we introduce the general framework for describing processes, datums used as process input or output, and data collection specifications. Some stakeholders are involved only in process modelling in order to document study design and/or protocol details as metadata; others are turning to OBI ontology to provide standardization of data collection and exchange; software developers will require knowledge in both these areas in order to provide the next generation of integration tools. We aim to provide analysis approaches and diagrams to satisfy these needs.*

Note that the diagrams in this section are contained in a [figs/data_obi_draw.io.xml](figs/data_obi_draw.io.xml) file, in [draw.io](http://draw.io) diagram format for reuse in ontology design work.  Most of the diagrams below skip relation cardinality details (e.g. "some|all|max 3|only"), but these will be detailed in code examples.*

*In synchronization with BFO, OBI divides references about study design and assay things into roughly four domains - **[`material entities`](http://purl.obolibrary.org/obo/BFO_0000040)**, their observable **[`qualities`](http://purl.obolibrary.org/obo/BFO_0000019)**, `processes`, and `information artifacts`, which all show up in process and data modelling.  Under material entity we find OBI's **[`organism`](http://purl.obolibrary.org/obo/OBI_0100026)** - the usual focus of biomedical investigations. Organism related terms - whether in OBI or in other ontologies that cover taxonomic, anatomic, developmental, pathological, environmental etc. aspects - will likely occur in study design objectives, protocols and experimental observations.  

## Material entity properties

<img align="right" src="figs/data_john_mass_entity_property.png">

*We use "**entity property diagrams**" to show material entities and object properties linking to qualities, as well as class-subclass relations, which together illustrate the "terminological component" (Tbox) content of an ontology. An optional rose-tinted box may be provided to illustrate how to compose instances of classes and relations - this is "assertion component" (Abox) content. Abox content can form the bulk of a triple-store graph, with the reasoning axioms of related ontologies added separately when validation of data structures and models is desired.* 

*In this example, a material entity is shown to be the "bearer of" some mass. (This axiom is not currently in OBI but is included to show how this could enhance reasoning capability.)  "[Bearer of](http://purl.obolibrary.org/obo/RO_0000053)" is a generic object property existing between a BFO independent continuent entity (the bearer) and a dependent continuent (i.e. something that depends on the existence of its continuent).  We then state that "John" is an instance of Homo sapiens, and bears an instance of mass (or mass quality) that can then be referred to by other expressions.*

## Information Content Entities

*All information items that are derived from material entities - that is, statements that use this vocabulary to make factual claims about an entity - would fall under the domain of* **[`information content entity`](http://purl.obolibrary.org/obo/IAO_0000030)** (ICE), very generally defined as a type of entity which bears information about something<sup>1</sup>.  Any ICE class may have **[`is about`](http://purl.obolibrary.org/obo/IAO_0000136)** object relations that connect it to other material entities or ICEs which define its _aboutness_.  Aboutness axioms should reinforce the content of term definitions.  Examples: an "[`age since planting measurement datum`](http://purl.obolibrary.org/obo/OBI_0001156) `is about` some [`Spermatophyta`](http://purl.obolibrary.org/obo/NCBITaxon_58024)" (among other things); a "[`minimal inhibitory concentration`](http://purl.obolibrary.org/obo/OBI_0001514) `is about` some [`dose response curve`](http://purl.obolibrary.org/obo/OBI_0001172)", another ICE.

[//]: # (The defining characteristic of an `Information Content Entity` is that it is 'about' something. Thus, the scope of the OBI representation of data is to capture the details and characteristics of the information, rather than the thing that it describes. This is a crucial scoping step in developing representations in OBI.)

<img align="right" src="figs/data_iao_branch.png">

The `information content entity` **[`data item`](http://purl.obolibrary.org/obo/IAO_0000027)** class holds singular entities or collections of entities that specifically record inputs or outputs of processes / equipment / human interaction. OBI distinguishes the following singular types of data items, called "datums", as follows:

* A [`measurement datum`](http://purl.obolibrary.org/obo/IAO_0000109) class names and models the datum outputs of an assay, and their contextual semantics while avoiding the value specification level of detail. 
* A [`settings datum`](http://purl.obolibrary.org/obo/IAO_0000140) class which enables modeling an apparatus control input.
* A [`predicted data item`](http://purl.obolibrary.org/obo/OBI_0302867) class that applies to output of a [`prediction`](http://purl.obolibrary.org/obo/OBI_0302910) process.

## Process modelling

<img align="right" src="figs/data_john_mass_process.png">

*A "**process / datum model diagram**" shows how a datum which describes some quality or other observable can be an input or output of some process. Here a "mass measurement assay" takes in John as an input (standing on a scale, say), and outputs a "mass measurement datum" which is connected as a quality measurement of John's mass. In this way a process modeller can work at a more abstract level, avoiding references to specific protocols involving, say, units of measure.*

If the target of an `is about` relation is a quality then one may see an `is about` sub-property called [`is quality measurement of`](http://purl.obolibrary.org/obo/IAO_0000221) used, for example "[`mass measurement datum`](http://purl.obolibrary.org/obo/IAO_0000414) `is quality measurement of` only [`mass`](http://purl.obolibrary.org/obo/PATO_0000125) ".

<img align="right" src="figs/data_item_branch.png">

*Different assays may output the same datum and value specification combination.  For example an `age since planting measurement datum` and its `age in years` value specification could be output from assays that calculate or estimate by tree ring count, carbon 14 analysis, planting date, height of species etc.  It is up to an ontology implementer to define a more specific process as a sub-class of an existing general process if needed; if it falls within the scope of OBI, it may be candidates for inclusion.  A measurement datum that is enriched by an [`output of`](http://purl.obolibrary.org/obo/RO_0002353) relation to a process that generated it thus carries implications for what it is about.**

<br clear="both">

<img align="right" src="figs/data_processed_material.png">

*Processes don't necessarily generate information products.  The OBI [`material processing`](http://purl.obolibrary.org/obo/OBI_0000094) class covers many kinds of process such as sample preparation, manufacturing, staining, etc. `processed specimen` is likely needed as part of experimental protocol modeling involving biosamples. It is still a material entity, not a `data item` which an assay ultimately yeilds.*

*The assay diagram below details axioms that enable types of assay to inherit  requirements: [paraphrasing] that an assay input is a material entity playing an evaluant role. The output of the assay is said to be about that evaluant.*

<img align="right" src="figs/data_assay_2.png">

<br clear="both"/>

##Data Collection

*This brings us to the collection of data - where specific protocols or instruments are used, generating data on particular scales and scientific units. Here a "**data collection diagram**" is useful for showing a given observation's type of variable, and permitted units. This diagram and modelling approach can exist independently of the process model described above, but is designed to fit seamlessly with it as well. It can be useful as tabular data column metadata.*

<img align="right" src="figs/data_john_mass_data_collection.png">

To establish constraints on what a datum can have for a value, OBI introduces a **[`value specification`](http://purl.obolibrary.org/obo/OBI_0001933)** (VS) class which can express those constraints in axioms (for example string length, pertinent units, or valid categorical choices). An instance of a value specification can have a **[`has specified value`](http://purl.obolibrary.org/obo/OBI_0002135)** data property that holds its literal value. A value specification details allowable values for a given purpose; in contrast, a data item references the process that generated it. One can model processes, inputs, and outputs without having to reference a "data" layer of value specifications. Conversely, one can have data about entities which bear various qualities, and their value specifications, without necessarily having connections to a model layer of processes and datums. 

The connection between a datum (or any ICE term) and a value specification is accomplished with the [`has value specification`](http://purl.obolibrary.org/obo/OBI_0001938) object property. Thus an `age measurement datum` would be linked to a numeric value specification which details the unit - year, month, day etc. of the measure. (For past discussion on this, see [#870](https://github.com/obi-ontology/obi/issues/870), [#945](https://github.com/obi-ontology/obi/issues/945) and [#833](https://github.com/obi-ontology/obi/issues/833)).  

A value specification's primary aboutness is expressed using the **[`specifies value of`](http://purl.obolibrary.org/obo/OBI_0001927)** object relation.  For example "[`mass value specification`](http://purl.obolibrary.org/obo/OBI_0001929) `specifies value of` some [`mass`](http://purl.obolibrary.org/obo/PATO_0000125)", as shown below. An instance of the VS `specifies value of` an instance of the mass quality which inheres in John. The VS instance has a kilogram unit, and a decimal value of 70.0 .

## A Combined View

<img align="right" src="figs/data_john_mass.png">

([full-sized image](figs/data_john_mass.png))

In the case where a value specification is about the conjunction of a few different things, the aboutness target can be a precomposed term or instance of those components, with one component providing the primary type of the measure.  For example "eye color" is primarily about color - and so limited to ways that can be reported, but secondarily about the body part being observed, and finally - in the instance, references a particular organism being observed. An example value specification instance: "_vs1 `has specified value` some color and `is quality of` eye and `is about` _patient123". 


# Value specifications vs data properties

<img align="right" src="figs/data_john_data_properties.png">

One advantage of having value specifications about qualities and calculated data items is that the duo reduces the need for a plethora of data properties. Rather than establish a `has age` data property, we express a value specification about age.  Both hold a value, but the latter allows us to focus on defining the semantics of the quality 'age' and its subclasses - `age since planting` etc. In this view a data property is analogous to a kind of compressed and semantically opaque value specification because a data property's semantic detail is limited to a few attributes (functional, domain, and range constraints).

Data property values don't support units directly. In the example diagram of John's data properties, is the `has weight` decimal value given in kilos or grams? Is height in meters or cm? Either assumptions are made about units associated with a data property, or a second set of data properties must be created to capture unit info.  Value specifications allow units to be expressed explicitly.

A data property doesn't support a relevant time of measurement value.  For example in the diagram, when was John's `has height` observed, and was it the same time as `has weight`, such that an accurate BMI can be calculated?  Time differentiated data is rather complex to model in OWL, so a pragmatic approach, if workable, is to only load data into an OWL reasoner platform that doesn't need to be differentiated by time. In the BMI example, we could assume height and weight data properties are adequately close in time that any derivative calculations are appropriate. 

For these reasons, OBI has a very small number of data properties (e.g. `has specified value`), and a larger and growing set of measurement / setting / prediction datums.

# Time stamped datums

OBI's preferred datum, quality, and value specification approach can be enhanced with time data points in a few ways.  Assays and other processes can be marked with start and/or stop times, and therefore any specified output would have those time points to mark its relevance [*using which relations?*]. Currently a `time stamped measurement datum` exists to associate time directly with a datum rather than the process that led to it; however this older term is under discussion as it needs clarification.

# Basic Implementation Issues: RDF, OWL, etc. 

[//]: # (OWL-driven reasoning and SPARQL querying can be applied to data represented in a graph to compare sets of specimen qualities or phenotypes like weight, length, life stage, handedness, and other dimensions.) 

OWL inherits most of RDF's ability to specify XML string, numeric, datetime, and URI datatype values as data properties of an entity, and can compare data properties across entities (see [here](https://www.w3.org/TR/xmlschema-2/) and [here](https://www.w3.org/TR/swbp-xsch-datatypes)).  OWL can also be used to specify constraints on string value length and content, and can specify numeric bounds on numbers.  OBI currently focuses on reuse of RDF/XML datatypes to capture experimental data.  Those who need further functionality may find other datatype representations useful (e.g. [here](https://www.sciencedirect.com/science/article/pii/S0020025515005800)). 

In addition to reasoning prowess, using an OWL ontology to detail types of assay data - parameters, measurables, independent and dependent variables - will encourage standardization of their usage, enable experimental reproducibility, and facilitate data exchange and conversion.



# Missing values and other metadata

Data sources likely have a variety of ways to mark missing values. A food database example: “When the content of a food for a component is not known, a hyphen stands in place of the number. It is important for users to take into account these missing values and not to consider them as zero”<sup>6</sup>.  Currently, a simple way to express this is to have an instance of a value specification, but no 'has specified value' data property for it.

Other metadata may need to be marked e.g. how to deal with: “In some cases, a component is detected in the food matrix, but it cannot be quantified precisely. The analytical result can therefore be considered as ‘trace’.” Another case is where a data item exists but has been obfuscated for privacy reasons.  OBI does not currently have a metadata standard that addresses these cases.

# "Other" values

# Data Sets

A collection of datums of a given data type is called a [`data set`](http://purl.obolibrary.org/obo/IAO_0000100). A numeric data set (like a numeric spreadsheet column) can have statistical calculations performed on it by using an RDF query language like [SPARQL](https://en.wikipedia.org/wiki/SPARQL).  The [`member of`](http://purl.obolibrary.org/obo/RO_0002350) relation can connect datum or value specification instances to such a data set.

***
References: 

* https://github.com/obi-ontology/obi-legacy-svn/blob/master/trunk/src/examples/development/data-prototype.pdf
* https://mitpress.mit.edu/books/building-ontologies-basic-formal-ontology

***
<sup>1</sup>The ability of an ICE to bear information depends on the coding scheme and medium it inheres in, hence it is a generically dependent continuant.

<sup>2</sup>https://github.com/HajoRijgersberg/OM

<sup>3</sup>http://qudt.org/

<sup>4</sup>https://www.w3.org/2001/sw/BestPractices/OEP/Time-Ontology

<sup>5</sup>https://www.w3.org/TR/owl-time/

<sup>6</sup>https://ciqual.anses.fr/cms/sites/default/files/inline-files/TableCiqual2017_XML_docENG.pdf