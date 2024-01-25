# Building block

A building block represents a single simple task, such as : segment the first channel of those images, straighten the second channel of those images using this set of masks, etc. 

To be efficiently implemented, all workflows need to be divided into single building blocks. As for now, those are the building block types available:

* segmentation : "segmentation" building block
* straightening : "straightening" building block
* volume computation : "volume_computation" building block
* classification : "classification" building block
* molt detection : "molt_detection" building block
* fluorescence quantification : "fluorescence_quantification" building block

More may be added in the future and others might be merged together as to facilitate the creation of more complex and personalized pipelines.

## Block configuration

Everything is centralized in a big YAML configuration file, each configuration option is a list. By default those lists only contain 1 element (either an int, a string or another list). If you have multiple building blocks of the same type in your analysis workflow, configuration options with only one element will be the same for all the building block of this type. For example : you have two segmentation blocks, the segmentation method is set to:

`segmentation_method: ["ilastik"]` 

Both your blocks will thus use ilastik to perform their segmentation. However, by specifying as many options as you have of a building block of a same type, the blocks will use the different options in order. In our last example, if the segmentation method was set to:

`segmentation_method: ["ilastik", "edge_based"]`

The first segmentation block would use ilastik and the second one would use Sobel segmentation.

If you ever want to leave an option empty, use the keyword **null**.

All the results of the block executions will be stored in the experiment's csv file. In it, they will be under the column "analysis/tast_output_name". For example, if you segment do straightening on the first channel of the raw images, the corresponding column would be : analysis/ch1_seg

# Building block types

## Segmentation

Performs a segmentation task, you can choose which images and which channels to segment, what method to use, and to add or not some preprocessing on the images. Here are the most important configuration options:

* **segmentation_method**: selects the segmentation method, can be either **edge_based, deep_learning, or ilastik**.
* **segmentation_channels**: selects the channel(s) of the images used to perform segmentation, eg: [0] will only use the first channel, [0,1] will use the first and second channel **at once** (usefull for deep learning for example). You have to put the channel number into brackets, and remember, Python starts counting at 0.
* **model_path**: path to the saved deep learning model you want to use.
* **ilastik_project_path**: path to the ilastik project you want to use.

## Straightening

* **straightening_source**: The images that will be straightened. The first element of the list is the column of the csv file you want to process, the second element is the channel(s) you want to straighten.
* **straightening_masks**: The masks that will be used to straighten the source image.

### Example

`straightening_source: [['analysis/ch1_seg', null]]`

`straightening_masks: ['analysis/ch1_seg']`

Will straighten the masks of channel 1 using the masks of channel 1.

## Volume computation

* **volume_computation_masks**: The masks used to compute volume assuming rotational symmetry.

### Example

`volume_computation_masks: ['analysis/ch1_seg_str']`

Computes the volume of the straightened masks of channel 1.

## Classification

* **classification_source**: images you want classified. For now, it only works with either one channel or mask images, but this could be changed later.
* **classifier**: path to the XGBoost model used for classification.

### Example

`classification_source: ['analysis/ch1_seg_str']`
`classifier: ["./models/worm_type_classifier.json"]`

## Molt detection

* molt_detection_volume: the column containing the volume computations.
* molt_detection_worm_type: the column containing the worm type classifications.

### Example

`molt_detection_volume: ['ch1_seg_str_volume']`
`molt_detection_worm_type: ['ch1_seg_str_worm_type']`

## Fluorescence quantification

* **fluorescence_quantification_source**: The image column and channel (one channel only) that will be used to measure the fluorescence levels.
* **fluorescence_quantification_masks**: The mask column. The fluorescence will be measure only in the masked parts of each image.
* **fluorescence_quantification_normalization**: How the measurement will be normalized, can be either: **area, mean, max or null**

### Example

`fluorescence_quantification_source: [['raw', 0]]`
`fluorescence_quantification_masks: ['analysis/ch1_seg']`
`fluorescence_quantification_normalization: ['area']`




