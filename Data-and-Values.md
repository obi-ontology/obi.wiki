[//]: # (Please put comments like this one into the text to communicate with other OBI-ers)

* [Introduction](#introduction)
* [Data Types](#data-type)
   * [String](#string)
   * [Categorical](#categorical)
      * [Categorical string choice](#categorical-string-choice)
      * [Categorical ontology term choice](#categorical-ontology-term-choice)
      * [Boolean](#boolean)
      * [Ordinal](#ordinal)
   * [Numeric](#numeric)
      * [Decimal](#decimal)
      * [Integer](#integer)
      * [Float](#float)
      * [Units](#units)
   * [Duration](#duration)
   * [Datetime](#datetime)
   * [Missing values and other metadata](#missing-values-and-other-metadata)

# Introduction

OBI has adopted IAO's **`Information Content Entity`** (ICE, [IAO_0000030](http://purl.obolibrary.org/obo/IAO_0000030)), very generally defined as a type of entity which bears information about something<sup>1</sup>. Any ICE class may have **`is about`** ([IAO_0000136](http://purl.obolibrary.org/obo/IAO_0000136)) object relations to other entities which define its _aboutness_, for example, a "`minimal inhibitory concentration` ([OBI_0001514](http://purl.obolibrary.org/obo/OBI_0001514)) `is about` some `dose response curve` ([OBI_0001172](http://purl.obolibrary.org/obo/OBI_0001172))"; an "`age since planting measurement datum` ([OBI_0001156](http://purl.obolibrary.org/obo/OBI_0001156)) `is about` some `Spermatophyta` ([NCBITaxon_58024](http://purl.obolibrary.org/obo/NCBITaxon_58024))" (among other things). If the target of an `is about` relation is a quality then one may see an `is about` sub-property called `is quality measurement of` ([IAO_0000221](http://purl.obolibrary.org/obo/IAO_0000221)) used, for example "`length measurement datum` ([IAO_0000408](http://purl.obolibrary.org/obo/IAO_0000408)) `is quality measurement of` some `length` ([PATO_0000122](http://purl.obolibrary.org/obo/PATO_0000122))".

The `Information Content Entity` **`data item`** ([IAO_0000027](http://purl.obolibrary.org/obo/IAO_0000027)) class holds singular entities or collections of entities that specifically record inputs (parameters) or outputs (measurement/prediction/transformation datums) of processes/equipment/human interaction.  To establish some constraints on what a singular data item (datum) can have for a value, OBI introduces a data item subclass called **`value specification`** [OBI_0001933](http://purl.obolibrary.org/obo/OBI_0001933)) (VS) which can express those constraints in axioms (for example string length, pertinent units, or valid categorical choices). An instance of a value specification can have a **`has specified value`** ([OBI_0002135](http://purl.obolibrary.org/obo/OBI_0002135)) data property that holds its literal value.

[diagram]

OBI also has a `measurement datum` ([IAO_0000109](http://purl.obolibrary.org/obo/IAO_0000109)) class intended to name the data item outputs of an assay while avoiding their value specification details. In OBI measurement datums and value specifications have been considered independent classes, with measurement datums (or any ICE term) allowed a parallel value specification via the `has value specification` ([OBI_0001938](http://purl.obolibrary.org/obo/OBI_0001938)) object property. Thus an `age measurement datum` would be linked to a decimal number value specification.  However, because both are so similar in content - capable of having value, unit, and aboutness axioms, it appears that - and this is under discussion - a measurement datum could be situated as a subclass of value specification, with the differentiae that a measurement datum is the 'specified output of' some assay. Similarly transformation, simulation and prediction datums are value specifications that are "specified output of" some data transformation process, simulation process, and prediction process, respectively (these terms are under consideration).

[//]: # (Damion Dooley's note: One could say that measurement datums are abstract outputs of abstract processes, while value specifications are tangible outputs of tangible, low level processes. A weight measurement process outputs a weight measurement datum; a kilogram weighing station outputs a 'kilogram weight value specification'.)

Many assays can output the same value specification, for example the age of a tree in years since planting can be calculated or estimated by tree ring count, carbon 14 analysis, planting date, height etc. Although the process that output a value specification might not be known or formalized in ontology, it may be trusted enough for use in analysis. Consequently a value specification class about age or any other ICE can stand alone, but of course is enriched by `output of` ([RO_0002353](http://purl.obolibrary.org/obo/RO_0002353)) relations to the process(es) that generated it, and in that case, is also provided with a context that has implications for what it is about.

A value specification's primary aboutness is expressed using the **[specifies value of](http://purl.obolibrary.org/obo/OBI_0001927)** object relation.  For example "[mass value specification](http://purl.obolibrary.org/obo/OBI_0001929) subClassOf : 'specifies value of' some [mass](http://purl.obolibrary.org/obo/PATO_0000125)". In the case where a value specification is about the conjunction of a few different things, the aboutness target can be a precomposed term or instance of those components, with one component given as the primary type.  For example "eye color" is primarily about color - and so limited to ways that can be reported, but secondarily about the body part and organism being observed.  An anonymous axiom of "type color and 'is quality of' eye and 'is about' George123" could be referenced. 

[diagram]

However, the defining characteristic of an `Information Content Entity` is that it is 'about' something. Thus, the scope of the OBI representation of data is to capture the details and characteristics of the information, rather than the thing that it describes. This is a crucial scoping step in developing representations in OBI.

[//]: # (damion notes: Can we say that this suggests that measurement datums and value specifications are allowed to reference the things they are about to 1 degree, but the things they are about shouldn't be relying on information content entities as differentiae? )
 
# Basic Implementation Issues: RDF, OWL, etc. 

[//]: # (OWL-driven reasoning and SPARQL querying can be applied to data represented in a graph to compare sets of specimen qualities or phenotypes like weight, length, life stage, handedness, and other dimensions.) 

OWL inherits most of RDF's ability to specify XML string, numeric, datetime, and URI datatype values as data properties of an entity, and can compare data properties across entities (see [here](https://www.w3.org/TR/xmlschema-2/) and [here](https://www.w3.org/TR/swbp-xsch-datatypes)).  OWL can also be used to specify constraints on string value length and content, and can specify numeric bounds on numbers.  OBI currently focuses on reuse of RDF/XML datatypes to capture experimental data.  Those who need further functionality may find other datatype representations useful (e.g. [here](https://www.sciencedirect.com/science/article/pii/S0020025515005800)). We will note in the documentation where there is ongoing discussion about how best to represent some types of data.

In addition to reasoning prowess, using an OWL ontology to detail types of assay data - parameters, measurables, independent and dependent variables - will encourage standardization of their usage, enable experimental reproducibility, and facilitate data exchange and conversion.

Data may be structured in a pure fashion within an ontology according to some model that positions each input or output with respect to a process, but surfacing this information may require grouping it into more human-oriented chunks. This is under discussion so we will have recommendations in the future, but for now note that OBI's `data representational model` ([OBI_0000658](http://purl.obolibrary.org/obo/OBI_0000658)) may be an appropriate place to create a class that represents a data record - a group of input and output value specifications one needs for ontology-driven modelling at some level.  A record representing an [NCBI BioSample](https://www.ncbi.nlm.nih.gov/biosample/docs/attributes/) could be composed of value specifications attached to the record with the `has component` ([RO_0002180](http://purl.obolibrary.org/obo/RO_0002180)) relation which allows [some | min x | max x] cardinality constraints, allowing multiple instances of a particular value specification, e.g. a patient disease symptom. We will have recommendations for enabling composite data items (a structure composed of several datums or value specifications). This would allow, e.g. allowing multiple instances of a symptom, start date, and duration in connection with a patient.

# Value specifications vs data properties

One advantage of having value specifications is that they reduce the need for a plethora of data properties. Rather than establish a 'has age' data property, we express a value specification about age.  Both hold a value, but the latter allows us to focus on defining the semantics of the quality 'age' and its subclasses - 'age since planting' etc. (In this view a data property is analogous to a kind of compressed and semantically opaque value specification because its semantic detail is limited to data property attributes.)

[diagram]

# Data Types
Here a handful of the primitive datatypes from RDF which are used in OWL are discussed. The possibility of [user defined datatypes](https://www.w3.org/TR/swbp-xsch-datatypes/#sec-userDefined) is avoided in favour of using enhanced value specifications to do the same work.  Some examples are expressed directly in OBI, while others can be constructed in an application ontology that draws on OBI components.  Recognizing that OWL isn't suitable for doing all types of validation, we have shown how value specifications can be enhanced with basic numeric range and string content restrictions.

Each of the datatypes below is described for use in the singular case; a collection of datums of a given data type is called a `data set` ([IAO_0000100](http://purl.obolibrary.org/obo/IAO_0000100)), which if numeric is amenable to statistical calculations, like a numeric spreadsheet column. It is appropriate to connect value specification instances to such a data set using the `member of` ([RO_0002350](http://purl.obolibrary.org/obo/RO_0002350)) relation.

## String
An OWL data property can hold a string as a plain literal with an optional language tag (see [here](https://www.w3.org/2007/OWL/wiki/PlainLiteral) ). This enables constraints on string length and its contents (by way of regular expressions).  

For example a US Zip Code is a string of 5 digits (stored as a string to anticipate compatibility with its Zip+4 extension). One could construct the following representation:

    Class: 'string value specification'
        subClassOf 'has specified value' only xsd:string
    Class: 'postal code'
        subClassOf 'string value specification'
        subClassOf 'has specified value' only xsd:string[pattern "[0-9A-Za-z \-]{2,10}"]
    Class: 'ZIP code'
        subClassOf 'postal code'
        subClassOf 'has specified value' only xsd:string[pattern "[0-9]{5}"]

[diagram]

String length constraints can be set via "length", "minLength" and "maxLength" parameters, e.g. "xsd:string[length "5"^^xsd:integer].  A "pattern" parameter supports [regular expression](https://www.regular-expressions.info/xml.html) syntax to some extent, allowing "[0-9] [a-z] [A-Z] . ? * + {m,n}" components.  Thus we can express fairly well-validated email addresses ([IAO_0000429](http://purl.obolibrary.org/obo/IAO_0000429)):

    Class: 'email address specification'
        subClassOf 'string value specification'
        subClassOf 'specifies value of' only 'email address' 
        subClassOf 'has specified value' only xsd:string[pattern "[A-Za-z0-9]+([_.\-][A-Za-z0-9]+)*\@[A-Za-z0-9]+([.\-][A-Za-z0-9]+){1,3}"]

Note one quirk: In pattern matching, the "@" character must be escaped or else the remainder of test string is ignored (i.e. "@" is interpreted as a language facet addition to the string).  Also more work is required to cover possible validation of [international / UTF-8 strings](https://www.regular-expressions.info/unicode.html).

## Categorical

A categorical value specification is a flat list or hierarchic tree structure containing a finite number of pre-determined choices. Here we provide for choices whose values are either strings or xsd:anyURI references to ontology terms.

    Class: 'categorical value specification'

    Class: 'categorical string value specification'
        subClassOf 'categorical value specification'
        subClassOf 'has specified value' only xsd:string

    Class: 'categorical ontology value specification'
        subClassOf 'categorical value specification'
        subClassOf 'specifies value of' only owl:Thing

### Categorical string choice

If a string must conform to a smaller set of choices, and nothing more needs to be axiomatized about each choice, then this can be accomplished with a value specification that is both string and categorical.  The value specification has a 'has specified value' component which uses a regular expression to enumerate the permitted strings. Note that in this approach one cannot easily provide other information (label, description) about choice in a user interface.

For example, an "E-coli K antigen value specification" can be represented as:

    Class: 'E-coli K antigen value specification'
        subClassOf 'categorical string value specification'
        subClassOf 'specifies value of' only 'K antigen'
        subClassOf 'has specified value' only xsd:string[pattern "K(1|2a|2ac|3|4|5|6|7|8|9|10|11|12|13|14|15|16|18a|18ab|19|20|22|23|24|26|27|28|29|30|31|34|37|39|40|41|42|43|44|45|46|47|49|50|51|52|53|54|56|96|55|74|82|84|85ab|85ac|87|92|93|95|97|98|100|101|102|103|X104|X105|X106)"]]

[diagram]

This allows a reasoner to raise the unsatisfiable alarm when an instance of `E-coli K antigen value specification`  `has specified value` 'K17a'.

One can potentially leave the `has specified value` axiom out, in which case validation enforcement would need to occur outside the OWL reasoning context.

### Categorical ontology term choice

Categorical choice lists or trees of ontology terms (e.g. of organism taxonomy, of disease, etc.) essentially have an xsd:anyURI datatype since a selection is an ontology URI. The aim here is to point to existing ontology class or instance identifiers within one's application ontology and/or imported from 3rd party ontologies as selections for a categorical variable. However, some complications arise which the following example will explore.  We could try to capture a "handedness" ([PATO_0000030](http://purl.obolibrary.org/obo/PATO_0002201)) quality with:

    Class: 'handedness value specification'
        subClassOf 'categorical ontology value specification'
        subClassOf 'has specified value' only handedness 

However, this is not permitted in OWL since **`has specified value`** data property can only have a literal on the right side. The target could be expressed simply as "`has specified value` only xsd:anyURI" but this then requires some other mechanism for validating categorical values. Instead, lets reformulate this using `specifies value of`:

    Class: 'handedness value specification'
        subClassOf 'categorical ontology value specification'
        subClassOf 'specifies value of' only handedness

Now an instance of `handedness value specification` can have a **`specifies value of`** axiom pointing to a `handedness` class instance. Awkwardly, this requires all `handedness` selections to be "**punned**" since they can't be referenced directly as classes. In other words an individual needs to be created to mirror each categorical choice, so for example classes for left handedness, right handedness, ambidextrous handedness all need mirrored individuals - and in this case these are not native to the PATO ontology that the classes originate from. (Punning is accomplished manually in Protege by copying an existing class URI into the "Create a new Named individual" form, with the "new entity options ..." set to expect a user supplied name.  This preserves the same identifier for both class and individual).

[//]: # (Is punning somehow automated so that loading an ontology with [individual x] `specifies value of` [Class y] causes Class y to be punned automatically? )

An underlying issue under discussion is about the most appropriate location - `categorical measurement datum` ([OBI_0000938](http://purl.obolibrary.org/obo/OBI_0000938)) or `categorical ontology value specification` - for enumerating categorical choices. Previously OBI has focused on `categorical measurement datum`, with a `has category label` ([OBI_0000999](http://purl.obolibrary.org/obo/OBI_0000999)) object property that links to a set or class of permissible terms (as shown in OBI's existing `handedness value specification` example).  A categorical measurement datum instance then points to a choice using `has category label` in the same way that the 'specifies value of' object property is used. Both relations inextricably refer to what they are about. A simplified model could shift the burden of choice enumeration directly to value specification. 

In a different approach, an OBI example using categorical value specification focuses on describing a tumor grading standard `histologic grade according to AJCC 7th edition` ([OBI_0002205](http://purl.obolibrary.org/obo/OBI_0002205)). Here the class has instances which are each interpreted as grades, and which could potentially be augmented with data properties that detail their assessment differentiae.  This approach is suited to cases where selections are not already established (and would not be in the future) as ontology classes with their own hierarchic context. Comparison of data over time likely becomes more involved as the instances must be cross-referenced across standards versions.

[//]: # (Slightly different from a boolean value specification below, a binary value specification is a categorical value specification with only two choices.)

## Boolean

Under discussion is the formalization of a "boolean value specification" datatype that pertains to the presence
or absence of a quality or categorical entity. Essentially any quality taken on its own can be treated as a boolean variable.  The information that an animal is characterized as a neonate ([EFO_0001372](http://www.ebi.ac.uk/efo/EFO_0001372)), for example may be the focus of interest in a study even if a more comprehensive categorical value specification of its `developmental stage` ([EFO_0000399](http://www.ebi.ac.uk/efo/EFO_0000399)) could have been posed as a Likert scale.

    Class: 'boolean value specification'
        subClassOf 'has specified value' only xsd:boolean

    Class: 'neonate value specification'
        subClassOf 'boolean value specification'
        subClassOf 'specifies value of' only 'neonate' 

Each categorical value specification choice instance should be interpretable as a boolean too.

## Ordinal

[//]: # (It isn't easy in OWL to express order within a group of choices, except perhaps with a ranking data property within the group.)

## Numeric

Currently all numeric value specifications are handled under the `scalar value specification` ([OBI_0001931](http://purl.obolibrary.org/obo/OBI_0001931)) term, which implies that each must have a unit as well. **Under discussion is the creation of decimal, integer and float value specifications as described below.**

The xml:decimal datatype forms the general basis of more specific integer and float datatypes; numeric conversion appears to be smooth between these types. Any number type can be paired with a unit as described below. 

OBI currently does not provide functionality for dealing with numeric precision or error range. 

### Decimal

    Class 'decimal value specification'
        subClassOf 'has specified value' only xsd:decimal

Here the pH acidity scale is effectively characterized as a decimal between 0.0 and 14.0:

    Class 'ph value specification'
        subClassOf 'decimal value specification'
        subClassOf 'has measurement unit label' only 'pH' 
        subClassOf 'specifies value of' only 'pH measurement'
        subClassOf 'has specified value' only xsd:decimal[ >=0, <=14 ]))

Note that the Protege axiom editor can be very fussy about exactly how the >,>=,<,<= comparators are positioned with spaces with respect to brackets and numbers.

#### Integer

Some variables are inherently integers - countable things that can't meaningfully have fractions except as intermediate calculations (quantities of water can be described in decimal to handle portions like 1.5 cups, while basepairs are not meaningful as fractions. Use xsd:integer where rounding during comparison won't be an issue.

    Class 'integer value specification'
        subClassOf 'has specified value' only xsd:integer
        subClassOf 'decimal value specification'

    Class 'MIC diffusion measurement specification'
        subClassOf 'integer value specification'
        subClassOf 'has measurement unit label' only 'millimeter' 
        subClassOf 'specifies value of' only 'MIC value'
        subClassOf 'has specified value' only xsd:integer[ >5 ,< 100]

(OWL actually provides access to further subclasses of integer such as xsd:positiveInteger, but OBI does not currently have value specifications designated for them.)

#### Float

    Class 'float value specification'
        subClassOf 'decimal value specification'
        subClassOf 'has specified value' only xsd:float

    Class 'MIC dilution measurement specification'
        subClassOf 'float value specification'
        subClassOf 'has measurement unit label' only ('milligram per liter' or 'microgram per milliliter')
        subClassOf 'specifies value of' only 'MIC value'
        subClassOf 'has specified value' only xsd:float[ >=0.01f ,<= 2048.0f]


### Units
OBI uses the `has measurement unit label` ([IAO_0000039](http://purl.obolibrary.org/obo/IAO_0000039)) relation to pair numeric scalar parameters with related units.  The [Units of Measurement Ontology](https://github.com/bio-ontology-research-group/unit-ontology) (UO) is the default unit ontology the OBOFoundry community uses, although there are other options<sup>2,3</sup>. It is left to a unit ontology to express the base units of the International System of Units, as well as compound units that have numerators and denominators sufficient for a problem space.

A value specification can select at a general level all the permissible units which underlying value specifications and their instances must conform to.

Units extend to countable things like nucleotide 'basepairs' and potentially even 'oranges' or 'fruit' etc. In this respect they are clearly indicating the aboutness of the value specification.

## Duration
Value specifications for date and time durations or intervals are generally handled by decimal value specifications with one or more time units attached to them. This allows for decimal fraction amounts, e.g. 2.5 days. An 'age since birth' value specification could be:

    Class: 'duration value specification'
        subClassOf 'value specification'
        subClassOf 'specifies value of' only xsd:decimal

    Class: 'age since birth value specification'
        subClassOf 'duration value specification'
        subClassOf 'has measurement unit label' only (year or month or day or hour)

[//]: # (Damion's note: Durations are differences in time calculated between two events, and so are equally about each event. Currently OBI does not formalize this.)

## Datetime

Of XML's native date/time datatypes, OWL has currently adopted [xsd:date](http://www.datypic.com/sc/xsd11/t-xsd_date.html), [xsd:datetime](http://www.datypic.com/sc/xsd11/t-xsd_dateTime.html) (format [-]CCYY-MM-DDThh:mm:ss.sss[Z|(+|-)hh:mm] according to the ISO 8601 standard) and [xsd:dateTimeStamp](http://www.datypic.com/sc/xsd11/t-xsd_dateTimeStamp.html) (format CCYY-MM-DDThh:mm:ss.sss(Z|(+|-)hh:mm), i.e. time zone required) into its reasoning specification.  A Gregorian calendar 24 hour clock instant of time is used, and will be compared down to the second and timezone offset for xsd:dateTime/Stamp formats. 

    Class: 'date value specification'
        subClassOf 'value specification'
        subClassOf 'specifies value of' only xsd:date

    Class: 'hospital admission date specification'
        subClassOf 'date value specification'
        subClassOf 'specifies value of' only 'hospital admission date'

Often a need for date obfuscation arises when dealing with confidential data points. Pairing a unit such as year, month, day, hour etc. can convey the semantic granularity of the given xsd:datetime but won't have an effect on OWL's equality test, so the remainder of the datetime components need to be the same (zero'ed out for example) in order for an equality constraint to succeed.  This could be done as a pre-processing step.

If a more complex model of date/time is required, the "Time Ontology in OWL"<sup>4,5</sup> may suffice. 

# Missing values and other metadata
Data sources likely have a variety of ways to mark missing values. A food database example: “When the content of a food for a component is not known, a hyphen stands in place of the number. It is important for users to take into account these missing values and not to consider them as zero”<sup>6</sup>.  Currently, a simple way to express this is to have an instance of a value specification, but no 'has specified value' data property for it.

Other metadata may need to be marked e.g. how to deal with: “In some cases, a component is detected in the food matrix, but it cannot be quantified precisely. The analytical result can therefore be considered as ‘trace’.” Another case is where a data item exists but has been obfuscated for privacy reasons.  OBI does not currently have a metadata standard that addresses these cases.

***
References: https://github.com/obi-ontology/obi-legacy-svn/blob/master/trunk/src/examples/development/data-prototype.pdf

***
<sup>1</sup>The ability of an ICE to bear information depends on the coding scheme and medium it inheres in, hence it is a generically dependent continuant.

<sup>2</sup>https://github.com/HajoRijgersberg/OM

<sup>3</sup>http://qudt.org/

<sup>4</sup>https://www.w3.org/2001/sw/BestPractices/OEP/Time-Ontology

<sup>5</sup>https://www.w3.org/TR/owl-time/

<sup>6</sup>https://ciqual.anses.fr/cms/sites/default/files/inline-files/TableCiqual2017_XML_docENG.pdf