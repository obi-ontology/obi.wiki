The top-level organization of the main classes of the ontology is laid out in the following figure:

![Basic Class Hierarchy](figs/journal.pone.0154556.g001.PNG)

This is conformant to the Basic Formal Ontology (BFO) upper ontology and provides a basic model for how we attempt to structure our theoretical description of experimental methodology. The key to using OBI to generate linked data that describe experiments (at least in terms of the organization of their protocols) is illustrated in the following figure: 

![Domains and Ranges for Object Properties](figs/obi_schema.png)

Although, this view is quite complicated, much of the design of OBI revolves round four classes: (A) [`planned process`](http://purl.obolibrary.org/obo/OBI_0000011)
(B) [`plan specification`](http://purl.obolibrary.org/obo/IAO_0000104), (C) [`material entity`](http://purl.obolibrary.org/obo/BFO_0000040), and (D) [`information content entity`](http://purl.obolibrary.org/obo/IAO_0000030). 

An [`investigation`](http://purl.obolibrary.org/obo/OBI_0000066) is the highest level 