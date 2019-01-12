* [Value specifications vs data properties](#value-specifications-vs-data-properties)

## Value specifications vs data properties

<img align="right" src="figs/data_john_data_properties.png">

One advantage of having value specifications about qualities and calculated data items is that the duo reduces the need for a plethora of data properties. Rather than establish a `has age` data property, we express a value specification about age.  Both hold a value, but the latter allows us to focus on defining the semantics of the quality 'age' and its subclasses - `age since planting` etc. In this view a data property is analogous to a kind of compressed and semantically opaque value specification because a data property's semantic detail is limited to a few attributes (functional, domain, and range constraints).

Data property values don't support units directly. In the example diagram of John's data properties, is the `has weight` decimal value given in kilos or grams? Is height in meters or cm? Either assumptions are made about units associated with a data property, or a second set of data properties must be created to capture unit info.  Value specifications allow units to be expressed explicitly.

A data property doesn't support a relevant time of measurement value.  For example in the diagram, when was John's `has height` observed, and was it the same time as `has weight`, such that an accurate BMI can be calculated?  Time differentiated data is rather complex to model in OWL, so a pragmatic approach, if workable, is to only load data into an OWL reasoner platform that doesn't need to be differentiated by time. In the BMI example, we could assume height and weight data properties are adequately close in time that any derivative calculations are appropriate. 

For these reasons, OBI has a very small number of data properties (e.g. `has specified value`), and a larger and growing set of measurement / setting / prediction datums.


