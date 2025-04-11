# Segmentation

Segmentation is the base of the entire pipeline. This step extracts your objects of interests from your images. Each building block performs a single segmentation task. You can choose which images and which channels to segment, what method to use, and to add or not some preprocessing on the images. Segmentation can either be done using classical image analysis methods (thresholding, edge based segmentation, etc.) or be trained on your specific images (conv_paint, deep learning). The pipeline supports all of those, but please note that learning based methods require ground truth annotations to be trained. We provide a few models that work well for our usecase but your mileage may vary. 

If you need to annotate images, I warmly recommend you to use the [microsam napari plugin](https://github.com/computational-cell-analytics/micro-sam).

This repository also includes scripts to retrain all of those methods with ease (no need to code or handle boilerplate !).

Here are the most important configuration options for the segmentation block:

* segmentation_method: selects the segmentation method, can be either edge_based, double_threshold, deep_learning, or ilastik.
* segmentation_channels: selects the channel(s) of the images used to perform segmentation, e.g.: **[0]** will only use the first channel, **[0,1]** will use the first and second channel at the same time (e.g. for a special deep learning model). You have to put the channel number into brackets, and remember, Python starts counting at 0.
* model_path: path to the saved deep learning model you want to use.
* batch_size: the amount of images that will be processed at once when using deep learning, please adjust based on your GPU's VRAM and image size.
* ilastik_project_path: path to the ilastik project you want to use.

Here is the configuration that you could you if you wanted to segment the 1st and 2nd channel of your images (when channel 1 is body and channel 2 is pharynx) : 

`building_blocks: ["segmentation", "segmentation"]`

`segmentation_column: ['raw']`

`segmentation_method: ["deep_learning"]`

`segmentation_channels: [[1], [0]]`

`pixelsize: [0.864]`

`# deep learning segmentation parameters`

`model_path: ["pharynx_model.ckpt", "body_model.ckpt"]`

`batch_size: [32]`

This would create 2 new subdirectories in analysis/ and 2 new columns in the experiment's filemap : 

* `analysis/ch2_seg`
* `analysis/ch1_seg`