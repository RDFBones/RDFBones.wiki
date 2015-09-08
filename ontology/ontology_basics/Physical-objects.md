## Addressing objects in collections and other related contexts

The physical objects to be addressed in the context of the ontology fall into two categories:

1. Objects belonging to a skeletal collection (collection objects)
2. All other kinds of objects that are somehow relevant to collection objects

Both these groups can contain objects of various kinds and can be made of various materials. Objects in skeletal collections (category 1) need not be some sort of skeletal material. Collections may also contain copies of skeletal elements (e.g. casts or 3D printouts), photographs, other anatomical specimen, anatomical models and other objects. Collections objects do not even have to be physical objects at all. It is conceivable that a repository for CT or surface scans (cf. [NESPOS](https://www.nespos.org) for example) would use the ontology to document research on their datasets.

[[/ontology/ontology_basics/images/NetworkGraph_ObjectsClasses.png]]

Objects belonging to skeletal collections constitute the class [["Provided Cultural Heritage Object" | ProvidedCHO]] (a term borrowed from the [[EDM | EDM]]). Membership in this class implies that the described object or set of objects is listed as one item in a collection's inventory. It does not make any assumptions about the materiality of the described entities.

Physical objects in general, on the other hand, belong to the class [[Physical Thing | PhysicalThing]]. Membership in this class implies that the described entities are persistent, physical objects that can be kept over larger time spans for later reference. However, it does not make any assumption about the status of an object. Entities described by this class can be part of skeletal collections or not. They can be of scientific value, documents in a body of object doucmentation or tools used in research. Dead tissue is described as a physical thing, while persons or other living organisms do not fall into this category.

Note that there is no semantic relation between the classes [[Physical Thing | PhysicalThing]] and [[Provided Cultural Heritage Object | ProvidedCHO]]. As outlined above, they describe independent concepts, and collection membership and materiality have to be assigned separately. A relation should not be assumed just because most collection objects are physical things.
