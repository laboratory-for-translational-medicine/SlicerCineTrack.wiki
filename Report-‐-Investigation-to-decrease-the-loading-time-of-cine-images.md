[Improve image loading speed (1).pdf](https://github.com/laboratory-for-translational-medicine/SlicerTrack/files/15001574/Improve.image.loading.speed.1.pdf)


**HaPhan**

Idea: Load using multiple threads at the same time (using different CPU cores to load images at the same time)
For example, a computer has 8 CPU cores, we can split total images into 8 chunks and load each one in a core.
Drawbacks: may be hard to keep the sequence of images, or we need to sort all the images after load, so it takes time to sort the big list.


**Teo**

The only issue with the Parallel Processing module is that it does headless processing (no graphics or GUI). When loading files, we also update the progress dialog, so having headless processing may be an issue since we cannot update the progress dialog. This may result us in using a Python CLI instead, if possible.

[3D Slicer Parallel Processing module](https://github.com/pieper/SlicerParallelProcessing)

[Mention of the Python Parallel Processing extension (links to the old repo, which used to be a module. It is now called Parallel Processing)](https://discourse.slicer.org/t/running-a-module-in-parallel/12641/3)

An important[ point about objects running on a single thread. Another mention of the Python Parallel Processing Extension](https://discourse.slicer.org/t/multiprocessing-is-not-working-when-pyqt-widgets-dataprobe-and-dicomlib-are-used/23595/3)

[About ways to run additional threads. Discusses about the `Parallel Processing` extension. This issue talks about threading in Tensorflow which may help when we do the live tracking](https://discourse.slicer.org/t/running-additional-thread-s-for-tensorflow-predictions-within-slicer/17804/2)

[I had issues when using multithreading and multiprocessing libraries in Python (eg. TheadPoolExecutor). Also talks about the QProcess](https://discourse.slicer.org/t/slicer-crashing-when-using-multiprocessing-or-multi-threading/23095/2)n
[Multithreading in an extension + using CLI module to use parallel processing](https://discourse.slicer.org/t/multithreading-in-extension/6941)
At the end of this thread, it says: [if you must run a time-consuming operation in the Slicer process then you can run it as a CLI module, which can be implemented in Python](https://discourse.slicer.org/t/multithreading-in-extension/6941/9)

The points above only look into the multithreading/parallel processing solution. Maybe we could find a quicker way to load each image node, add each image node to the sequence, and then delete the sequence node. 

Also, what if another user’s 2D cine images take more storage space than the cine images that we have? Would it load slower? If this is the case, how can we make sure it loads optimally for other 2D cine image sizes?

Some people ran powerful computers to load many PNG images quickly and [posted some questions to the forum](https://discourse.slicer.org/t/loading-in-huge-data/14760)

Also linked from the [thread above](https://discourse.slicer.org/t/can-slicer-utilise-multiple-cores-on-linux/9240/6)

Maybe first looking for more forum discussions about loading large images quickly could be more beneficial than looking for multithreading/parallel processing.




Attempting to convert .mha to NIFTI to see how fast/slow the image loads ([[vtkMRMLSegmentationNode] Unable to load .mha file as a segmentation node - Support - 3D Slicer Community](https://discourse.slicer.org/t/vtkmrmlsegmentationnode-unable-to-load-mha-file-as-a-segmentation-node/13742)), however load times are the same.
Current steps I would take: 
Check if there is a faster built-in way with Slicer to load the nodes into the sequence than using `slicer.util.loadVolume()`, adding it to the sequence, and then removing the node, as it takes ~0.03-0.05 seconds (best case scenario) to do it for each image. Checking for a faster Slicer function than loadVolume() can be done with the following:
Determine if we must load images as single files.
What data do we need from the cine images to display them (maybe we are loading extra data that we don’t need, but this is unlikely)
Looking at other 3D Slicer modules/extensions that load Volumes
Search for forums about loading volume speeds, although some are linked on the first page(can be done quickly)
If there is no faster built-in way to load the nodes, and we must use `slicer.util.loadVolume()`, then using a [CLI](https://slicer.readthedocs.io/en/latest/developer_guide/python_faq.html#how-to-run-a-cli-module-from-python) to do multithreading could work.
How the logic of using the CLI should work:
Allow parallel loading of cine images. They will load in the order of the cine images because they will be named in sequential order.
Allow one cine image to be inserted into the sequence at one time (using a semaphore), in an orderly fashion.
After any cine image is inserted into the sequence, remove the node, and update the loading progress bar

Update:

Observation 1: From Loading Images Asynchronously - Load times are the same as loading without defining asynchronous functions
Con: Image loading speed is the same as before, but loading asynchronously results in the loading function being split into 3 smaller asynchronous functions.
Pro: If we ever choose to load images in parallel, the asynchronous functions would help this happen, as the code is well-divided
Observation 2: Importing cine images with the built-in data loader - DICOM and nifty images load very quickly, `.mha` images are not supported. The source code is in C++
Idea: Look into how the built-in Slicer modules load images [[link to slicer docs loading a large set of images of volume](https://slicer.readthedocs.io/en/latest/user_guide/modules/volumes.html#load-a-series-of-png-jpeg-or-tiff-images-as-volume)]. 
Potential issue: An issue may arise if the code cannot be written with Python 
This is because some functionality of the Slicer library exists in C++, but not in Python
Aside: Look at which Image types we want to load because some existing loading methods only load for certain image types
Loading DICOM images seems to have some bugs while playing the sequence to our extension
Still need some more time to investigate the image-loading speed



**Nicholas**

Ways to load images faster in 3D Slicer 
Multithreading/Parallel Processing 
Pros: 
● There’s already a pre-made extension for parallel processing developed for 3D Slicer,; integrating this would be fairly straightforward 
● It would allow the user to input over 500+ images and not have to wait for over a minute on average for them to be uploaded to 3D Slicer 
Cons: 
● The GitHub repository says “This [extension] is designed to work with Python scripts that do headless processing (no graphics or GUI).”, which is not what we have in Track.py ○ Maybe we could move all the code that is responsible for loading the images into a new entire file that does headless processing, and then we keep the rest of Track.py the same 
● The level of complexity that is introduced to the codebase by switching the way we load all of our images from being singularly threaded ➡️ multithreaded 
● Also Teo mentioned before that the images once loaded into 3D Slicer would no longer be in the same order as it is on the user’s computer as this is just a result of sending data using Multithreading 
○ To combat this, we could maybe use some sort of regex to sort the images and just require users to have numbered image names 
Image compression 
Pros: 
● Would allow the uploading speed of the images to increase 
Cons: 
● Loss in the quality of the images is likely to happen, which would be very bad considering the intended use of SlicerTrack


Update:

Test other 3D Slicer extensions with `slicer.util.loadVolume` to see if theirs is any faster
https://slicer.readthedocs.io/en/latest/user_guide/data_loading_and_saving.html
All 3D Slicer extensions that include “slicer.util.loadVolume” are for supporting dicom images, which all of these extensions use Slicer core’s Dicom module for loading in regular .dcm images which is very fast
https://www.youtube.com/watch?v=4hSGdm1tIcw (Skip to 1:02 to see how quickly it can handle 291 .dcm images)
3D Slicer extensions that also support extra files (like .vff in SlicerRT & .vol in SlicerHeart) have the same linear time algorithm as us
Loading 50 .vff images with SlicerRT took approximately 2.2 seconds which is very similar to the 1.7 seconds it takes to load in our current dataset of 71 .mha images using Track.py (both were timed on my Macbook with the following specifications: Operating System: macOS 14.0, Processor: Apple M2 CPU @ 3.00 GHz, 3000 MHz, 8 Core(s) 8 Logical Processor(s), Installed Physical Memory: 16 GB)
Couldn’t find any sample .vol data online to test SlicerHeart’s image-loading performance 


**Venkat**

Stagger the loading of images in a way such that the first 100 images are loaded and then the rest are loaded in the background
If the user wants to jump to a particular frame load 100 frames(50 before and after) around that frame and then move on to the rest
If there are less than 100 images to be loaded, they are all loaded together.

Update:

Native Parallelization (Not using SlicerParallelProcessing)
Attempted to use native Python parallelization using subprocess module
Slicer crashes when image folder is selected - no errors, just seems to not work
SlicerParallelProcessing
Used SlicerParallelProcessing - doesn’t update GUI or sequence.
To update GUI - requires extra work and a separate module - most likely will not result in any speed up since sequencing images has to be done without parallel processing anyway
Asynchronous Loading
Uses async methods to try and load images in batches
Works, but no visible speedup at all



