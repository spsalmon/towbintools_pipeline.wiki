# Building block

A building block represents a single simple task, such as : segment the first channel of those images, straighten the second channel of those images using this set of masks, etc. 

To be efficiently implemented, all workflows need to be divided into single building blocks. As for now, those are the building block types available:

* segmentation
* straightening
* volume computation
* classification
* molt detection
* fluorescence quantification

More may be added in the future and others might be merged together as to facilitate the creation of more complex and personalized pipelines.