# Common Problems

## OOM (Out Of Memory)

Currently, edge based segmentation is very demanding in terms of RAM, especially for empty / blurry images. If the pipeline ever crashes due to a memory problem (look for the keyword OOM in the error file), simply reduce the number of cpus and /or increase the RAM in your config. 