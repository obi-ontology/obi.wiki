Here we present a fully documented worked example from two subdomains. 

# Molecular Interaction Experiments

*GULLY TO DO*

# Biobanking 

TURBO is principally concerned with patient demographics and clinical findings.  It also addresses the design and objectives of material and data processing steps.  It's less concerned with experimental results.  So being able to tie a wide range of literals (numbers, stings, date, etc.) to instances of OBI classes is of higher concern than (for example) being able to capture the precision of a data value.

We would especially like to compare notes with other people or groups instantiating data in an RDF graph (as opposed to "just" using OBI terms for tagging)

Representative TURBO data items:
* patient identifiers
* encounter identifiers
* encounter dates/age at time of donation
* height
* weight
* BMI
* gender/sex
* DOB
* diagnoses (ICD)
* tumor grades and cancer stages
* medications (free text or RxNorm terms)
* ethnicity/race

TURBO native data properties... could some of these be value specifications?
* has literal value
* has Boolean value
* has date value
* has textual value... mostly for provenance

Easy case:  How to model weights or heights, which may come out of a relational database in one form, and then get materialized in the graph in another form (most likely kg or cm)

![TURBO mass value specification example](https://raw.githubusercontent.com/PennTURBO/Turbo-Documentation/master/images/turbo_mass_measurement_instances_curated.png)

A the magnitude of the mass is instantiated with datatype triples using the `has specified value` predicate, like this:

```
prefix obo: <http://purl.obolibrary.org/obo/>
prefix owl: <http://www.w3.org/2002/07/owl#>
<urn:04ee92b7d3dc3ba7359860aae7740da> obo:OBI_0002135 "72.7"^^owl:real .
```

----

Our height/length source data could look like any one of these: 174 cm, 68.5 total inches, 5 feet + 8.5 inches (slightly complex... a composite datum or value specification?)








