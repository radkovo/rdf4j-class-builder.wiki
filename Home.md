# RDF4J Class Builder
(c) 2017-2019 Radek Burget (burgetr@fit.vutbr.cz)

RDF4J Class Builder is a tool for generating Java classes from OWL ontology definitions. For every class defined in the OWL file, it generates a Java class definition, that contains 

- Property definitions, getters and setters for every OWL property that has the given class in `owl:domain`. The property cardinality is distinguished using the `owl:Property`, `owl:FunctionalProperty` and `owl:InverseFunctionalProperty` definitions.
- The `addToModel()` and `loadFromModel()` methods that allow loading  and storing the class instatnces from and to a RDF graph represented by the RDF4J `Model` class.

Additionaly, a factory interface is generated for the whole ontology that allows implementing custom factories for creating the object instances.   

* [[Installation guide|Installation-Guide]]
* [[User guide|User-Guide]]
