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
## Bash scripts
### Run multiple processing sketches one after another automatically
```bash
#! /bin/bash

appPath="<path_to_pde>"

echo "Start:"
for i in `seq 1 50`; do
        # ${appPath}
        processing-java --sketch=${appPath} --run

        echo "Run num ${i} done."
done

echo "All done!"
```
Please be sure to replace the `appPath` in the script. It should also be made sure that the processing script exits on its own.
### Dependencies:
On MacOS: Processing -> Tools -> Install "processing-java"  
On Ubuntu, processing-java is included in tar file. To match, the `processing-java --sketch=${appPath} --run` should be changed to reflect the location of processing-java file. Make sure to avoid using `~` and write the full path. For e.g. on Alienware it would be `/home/conditionalstudio/processing-3.3.7/processing-java --sketch=${appPath} --run`.


## Bash commands
When working with a huge number of images, usual commands like `ls` takes a loooong time to return or outright refuse to run. Here are some handy commands that work and take considerably less amount of time.
### To get the number of files that are in a folder:
```
ls -f | wc -l
```
The number of files is the number printed - 3. For e.g. if output is 2463, the number of files in the directory is 2460. Depending on the number of images, it can be quite slow to run. -f option makes `ls` not sort the files.
### To get the info on the first few files:
```
ls -la | head -<number_of_lines>
```
This command is useful for getting the naming convention of the image files in a directory. For e.g. with Persona it will list "Persona-01-00000.jpg Persona-01-00001.jpg Persona-01-00002.jpg ..."
### To get the info on the last few files:
```
ls -la | tail -<number_of_lines>
```
Combined with `ls -la | wc -l` this command is useful for checking for missing images.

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

