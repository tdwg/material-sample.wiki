# Association of Systematics Collections (ASC) Information Model for Biological Collections (1993).

An entity-relationship diagram (ERD) showing the main concepts in an information model for biological collections.

The ERD uses a common crows-foot (and hatching) notation to show the cardinalities at each end of the relationship.  This diagram also uses the subtyping (subclassing) convention to show, for example, that "bulk-sample", "lot", "specimen", etc. are among the kinds of "collection-object." The benefit of subtyping here is that it enabled all kinds of collection-objects to participate in the same kinds of relationships. Any of these collection-objects could be lent to someone. If a single specimen was removed from a lot and tracked separately, it would get it's own collection-object-id and the derived-from-collection-object would point to the parent object.  

This model worked well for systematics collections as they were viewed then. 

It also accommodated observation data if you swap out (in-situ) observation for collection-object.

It did NOT deal explicitly with living collections (botanical gardens), where samples could be taken from the same specimen at different times.  It could even be transplanted to different locations in the garden.  There was no explicit concept of the organism because in (most) systematics collections the specimen is removed from nature once, so specimen = organism.  The cases of an organism being sampled repeatedly in the field (e.g., repeated blood draws in the recapture of a banded (ringed) bird, or repeated cuttings from one tree to document phenology) by recording organism identifier (e.g., band code) in the sample record.


![](https://github.com/tdwg/material-sample/blob/main/resources/diagrams/asc-1993-main-erd.drawio.png)