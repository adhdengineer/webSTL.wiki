webSTL is a simple viewer for self hosted archives of STL files.
Basically if you have a directory on your PC or NAS that you use to store ALL the STLs you've downloaded over the years and want a simple way to see what you have then this should do the job.
All you need is python installed and then this repo.
open a command prompt in the directory (Open in Terminal) from the right click popup menu in the folder and then run:

pip install -r .\requirements.txt

python app.py --model-dir "PATH_TO_STL_FILES"

and it should start the server.
then open a browser windows (only tested chrome so far) and navigate to 127.0.0.1:5000 which will point your browser to the server and you should get a list of files on the left, clicking on any STL should show a render in the right pane and left you spin it around to your hearts content.

Note: Still not happy about the lighting in the scene, and might need to increase the render distance for some models but it works with like 99% of the models I have so i'm happy enought.