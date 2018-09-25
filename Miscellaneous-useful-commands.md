## FFMPEG
### To combine the generated images into a video file:

#### Example command:
In the directory where image files are saved,
```
ffmpeg -r 24 -i ContinuousInterp_20180904-201110_%05d.png -crf 0 ContinuousInterp_20180904-201110-mode3.mp4
```
ContinuousInterp_20180904-201110-mode3.mp4 is the name of the to-be-outputted mp4 file.

#### The command does:
Generates a mp4 file from images ContinuousInterp_20180904-201110_%05d.png (%05d selects all from 00000->00001->00002... until sequence ends). mp4 will be 24 fps with no compression.
#### -r :
fps number.
#### -i :
Format of input image sequence.
#### -crf :
Compression setting. 0 is lossless, 23 default and 51 is worst quality possible.
## Imagemagick
### Concatenating images
Pix2pix require images in A|B format. While there is [pix2pix-pre-processing-atom](https://github.com/uclaconditional/pix2pix-pre-processing-atom), it can also be done separately if you don't wish to convert it to 20x20 grids.
```
convert <path_to_imageA> <path_to_imageB> +append -quality 100 <path_and_name_of_output>
```
### To batch resize the original image files to a smaller size:
To resize the origial film frames from 720p, 480p to a smaller size that will fit well in GPU memory, use mogrify included in Imagemagick. In the directory where the images are located type for e.g.:
```
mogrify -path ./path/to/output/dir --resize 351x256 -quality 100 -format jpg *.jpg
```
## Python image channel fix
Sometimes pix2pix complains that the input images do not have the correct number of channels.  
For e.g.:
```
tensorflow.python.framework.errors_impl.InvalidArgumentError: assertion failed: [image does not have 3 channels] [Condition x == y did not hold element-wise:] [x (load_images/strided_slice:0) = ] [4] [y (load_images/assert_equal/y:0) = ] [3]
```
The script below is useful in converting 1 channel or 4 channel images (detects automatically) into 3 channels.
### To run:
```
python to3chanImage.py <path_to_dir>
```
### Installing dependencies:
```
pip install scikit-image
```
### to3chanImage.py: 
```python
import sys
from skimage import io
import numpy as np
import os

# This script converts 4 channel or 1 channel image to 3 channel images.

def load_images_from_folder(folder):
    for filename in os.listdir(folder):
        print(filename)
        f2 = os.path.join(folder,filename)
        img = io.imread(f2)
        if len(img.shape) == 3:
                # If image 4 channel
                img2 = img[:,:,:3]
        else:
                # If img 1 channel grayscale
                img = np.expand_dims(img, 2)
                print(str(img.shape))
                img2 = np.concatenate((img, img, img), axis=2)
                print(str(img2.shape))

        io.imsave(f2, img2)
        # io.imsave(os.path.join(folder, 'alt-' + filename), img2)

#load_images_from_folder('./Pix2pix-frames-480p-frames10')
load_images_from_folder(sys.argv[1])
```

## Monitoring CPU, GPU Usage
### CPU
When running CPU intensive tasks it is safer to monitor the CPU usage to avoid overloading the computer for a prolonged amount of time. `mpstat` is a great lightweight tool for linux.
```
mpstat -P ALL 2 5
```
Command above prints the CPU usage 5 times with 2 second intervals. Checking the usage 5 times can be useful for understanding average and peak CPU usage.
### GPU
To read GPU memory usage and other information,
```
nvidia-smi
```

