## FFMPEG
## Imagemagick
### Concatenating images
Pix2pix require images in A|B format. While there is [pix2pix-pre-processing-atom](https://github.com/uclaconditional/pix2pix-pre-processing-atom), it can also be done separately if you don't wish to convert it to 20x20 grids.
```
convert <path_to_imageA> <path_to_imageB> +append -quality 100 <path_and_name_of_output>
```

## Python image channel fix
Sometimes pix2pix complains that the input images do not have the correct number of channels. The script below is useful in converting the images into 3 channels.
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
On Ubuntu, processing-java is included in tar file. To mactch, the `processing-java --sketch=${appPath} --run` should be changed to reflect the location of processing-java file. Make sure to avoid using `~` and write the full path. For e.g. on Alienware it would be `/home/conditionalstudio/processing-3.3.7/processing-java --sketch=${appPath} --run`.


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
