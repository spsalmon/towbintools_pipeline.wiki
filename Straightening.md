# Straightening

Once your images are segmented, you might want to computationally straighten your objects of interest (worms, pharynxes, etc.). This will down the line greatly simplify the morphology analysis, by for example allowing you to compute the volume of the worm by assuming rotational symmetry. To get a good straigthened image, the first step it to get very good segmentation masks (refer to [segmentation](https://github.com/spsalmon/towbintools_pipeline/wiki/Segmentation)).

Straightening options:

* straightening_source: The images that will be straightened. The first element of the list is the column of the csv file you want to process, the second element is the channel(s) you want to straighten. This image can be your raw image but could also be the segmentation masks themselves.
* straightening_masks: The masks that will be used to straighten the source image.

Let's say that in previous blocks we segmented the first and second channel of our images. This would create two new columns in the experiment's filemap : 

* `analysis/ch1_seg`
* `analysis/ch2_seg`

If you wanted to straighten those masks (i.e. for studying morphology) and the raw images (i.e. for visualization), here is a configuration you could use : 

`building_blocks: ["straightening", "straightening", "straightening", "straightening"]`

`straightening_source: [['analysis/ch2_seg', null], ['analysis/ch1_seg', null], ['raw', [1]], ['raw', [0]]]`

`straightening_masks: ['analysis/ch2_seg', 'analysis/ch1_seg', "analysis/ch2_seg", "analysis/ch1_seg"]`

As you can see, you would need 4 straightening blocks as those are 4 different atomic straightening tasks. The mask images contain no channels, so the second part of straightening_source can be **null**.

This would create 4 new sub directories in analysis/ and 4 new columns in your filemap : 

* `analysis/ch2_seg_str`
* `analysis/ch1_seg_str`
* `analysis/ch2_raw_str`
* `analysis/ch1_raw_str`

