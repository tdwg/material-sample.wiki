# Material Sample Versus Information Artifact

The Biocollections Ontology (BCO) follows other biomedical ontologies by distinguishing material samples from information artifacts at a high level, asserting that hey are fundamentally different. For example, information can be replicated exactly, but samples cannot.

This diagram illustrates that people go out into the natural world and perform processes on material things (organisms, rock, soil, environment [mixed?]) to produce information artifacts or physical samples. The products shown here are just examples for discussion. They may not be correctly named. The list is not complete. For example, tissue-sample could be considered a kind of genetic-resource, and another type of genetic-resource might be DNA-extract.

The principles in designing our class-subclass hierarchy are: 
* a node subclass must have (all?) the properties of its parent node(s);
* a subclass is a subset of its parent class; and
* every branch divides a parent class into two or more mutually exclusive subclasses.

(Please correct or add if those statements are not true or insufficient.)


Providers should characterize their data as specifically as possible, and leave it to the aggregators and end users to determine how to handle the dataset or determine the fitness of records.

Would our "problem" be solved by a single field populated with the appropriate name of a leaf node?


![](https://github.com/tdwg/material-sample/blob/main/resources/diagrams/material-sample-vs-info-artifact.drawio.png)