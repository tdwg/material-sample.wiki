# Material Sample Versus Information Artifact

The Biocollections Ontology (BCO) follows other biomedical ontologies by distinguishing material samples from information artifacts at a high level, asserting that hey are fundamentally different. For example, information can be replicated exactly, but samples cannot.

This diagram illustrates that people go out into the natural world and perform processes on material things (organisms, rock, soil, environment [mixed?]) to produce information artifacts or physical samples. The products shown are just examples for discussion, and may not be correctly named. The list is not complete. 

The principles in designing these hierarchies are: 
* all the leaf nodes must be mutually exclusive, and 
* a node must have (all?) the properties of any parent nodes. 

(Please correct or add if those statements are not true or insufficient.)

Providers should characterize their data as specifically as possible, and leave it to the aggregators and end users to determine how to handle the dataset or determine the fitness of records.

Would our "problem" be solved by a single field populated with the appropriate name of a leaf node?


![](https://github.com/tdwg/material-sample/blob/main/resources/diagrams/material-sample-vs-info-artifact.drawio.png)