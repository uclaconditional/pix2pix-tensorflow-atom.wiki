# Bash scripts and commands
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
