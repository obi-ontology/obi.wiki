
## Value specifications vs data properties

<img align="right" src="figs/data_john_data_properties.png">

Using value specifications to record entity qualities and other measurables reduces the need for a plethora of data properties. Rather than establish a `has age` data property, we express a value specification about age.  Both hold a value, but the latter allows us to focus on defining the semantics of the quality 'age' and its subclasses - `age since planting` etc. In this view a data property is analogous to a kind of compressed and semantically opaque value specification because a data property's semantic detail is limited to a few attributes (functional, domain, and range constraints).

Data property values don't support units directly. In the example diagram of John's data properties, is the `has weight` decimal value given in kilos or grams? Is height in meters or centimetres? Either assumptions are made about units associated with a data property, or a second set of data properties must be created to capture unit info.  Value specifications allow units to be expressed explicitly.

A data property doesn't support a relevant time of measurement value.  For example in the diagram, when was John's `has height` observed, and was it the same time as `has weight`, such that an accurate BMI can be calculated?  Admittedly, time differentiated data is rather complex to model in OWL, so a pragmatic approach, if workable, is to only load data into an OWL reasoner platform that doesn't need to be differentiated by time. In the BMI example, we could assume height and weight data properties are adequately close in time that any derivative calculations are appropriate. See the `Time-stamped datums` section for other approaches.

For these reasons, OBI has a handful of data properties (e.g. `has specified value`), and a larger and growing set of measurement / setting / prediction datums and the material entity qualities that they are about, complements of PATO and other ontologies.

<img align="right" src="figs/data_john_properties_as_vs.png">

*This diagram doesn't show instance level data.*

*Now some fields such as "name" may not be involved in any process modelling, and so in many cases do not need to appear in OWL modelling.*

- Shall we allow including ICE values directly, e.g. a "person 'bearer of' ICE name"; "anon instance of person has value John"    ??? We'd have to add **'has value'** to OBI.
- Can we allow string values in value specification. After all OWL allows strings as xsd:string, and the "pattern" functionality enables recognition of selected strings (and so acts as categorical value list).
- Is it best to say "eye part of some mamallia", or "eye located in mammalia" as a shortcut? Or do we say the complete UBERON ... "eye part of some visual system", "visual system part of some mammalia?
- 

