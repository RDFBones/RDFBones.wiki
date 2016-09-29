The descriptor graph : 

![screen shot 2016-09-29 at 17 53 53](https://cloud.githubusercontent.com/assets/7580884/18961566/b61644a4-866d-11e6-884d-63a487932980.png)
**Figure:** Data input procedure definition

The peculiarity of the graph is that however the skeletal inventories are selected on the interface, bone segments will be connected to the ?specimenCollectionProcess instance. This is why the ?boneSegment variable is denoted with blue. It illustrates that this variable has to be evaluated after the submission.

Sp the form generation starts again with the SPARQL query to determine admissible skeletal inventories. Then after the submission of the skeletal inventory, its admissible bone segments are assigned to the ?specimenCollection process as input.

In case of the following example dataset and ontology extension : 

![screen shot 2016-09-29 at 17 59 41](https://cloud.githubusercontent.com/assets/7580884/18961791/864861f2-866e-11e6-9b25-87e31f0affe7.png)

**Figure:** Example dataset and ontology extension

(example dataset about bone organs of skeletal inventories is illustrated in a simplified way)

the following interface appears, and by the selection of the _Skeletal Inventory 1_ the dataset on the right is created :

![screen shot 2016-09-29 at 18 03 30](https://cloud.githubusercontent.com/assets/7580884/18961937/0aa2ceb0-866f-11e6-9ddb-3d64e55236e4.png)
**Figure:** Interface and resulting dataset



