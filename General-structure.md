One problem that every data standard faces is that it has to be conservative, i. e. stable, and flexible at the same time. On the one hand, information coded according to the standard should remain readable for software applications and avoid incompatibilities between different software versions. On the other hand, standards should adapt to new developments and easily incorporate new concepts. As a consequence, the scope of things that need to be addressed by a standard is constantly widened, calling for up-to date versions.

[[/ontology/ontology_basics/images/Ontology_BasicStructure_CoreExtension.svg]]

[[/ontology/ontology_basics/images/Ontology_BasicStructure_CoreExtension.png]]

[[/images/Ontology_BasicStructure_CoreExtension.svg]]

[[/images/Ontology_BasicStructure_CoreExtension.png]]

Our ontology addresses this dilemma by adopting a modular structure. The stable [[core ontology | Core-ontology]] is complemented by an infinite number of extensions that can be substituted by new versions or alternative extensions at any time. While the [[core ontology | Core-ontology]] provides a framework for addressing collections, objects, their provenance and anatomy and contextual information resources, research methodology is implemented solely by extensions. They define research protocols, detailing data items and a sequence of procedures to obtain them. Because of the modular structure, there can be several competing extensions serving the same purpose.

Research protocol extensions have to use classes from the [[core ontology | Core-ontology]] or extend certain classes by introducing new subclasses. These restrictions ensure that data from all extensions remain compatible. Also, the [[core ontology | Core-ontology]] can easily be merged with any selection of extensions in order to form one concise ontology. This can be helpful to build research specifications for some specific domain or to use it as a basis for software applications.

The [[core ontology | Core-ontology]] is composed of several internal modules that describe different aspects of the research data to be stored and provide a framework for the formulation of extensions.
