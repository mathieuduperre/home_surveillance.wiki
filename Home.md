Welcome to the home_surveillance wiki!


Home_surveillance, forked from Brandon Joffe work for his thesis. Great work from him!!! look it up. 




## Folder structure:

### batch-represent
Forked from openface project
torch folder with lua files. Copied from openface project
Generate representations from a batch of images. i.e. https://gist.github.com/bamos/f03037f5df7e05ad0cc8
https://www.lua.org/start.html

###models
Forked from openface project
model directory for openface and 3rd party libraries

###openface
Forked from openface project
python library code

###rpi-alarm
python files to communicate with external raspberry pi for alarming purpose

###system
core home surveillance system. Subfolders described below.

###root (/)
readme file
requirements.txt for container



##(System subfolders)
###aligned-images
includes subfolder for each trained face. Each folder includes a set of pictures for a given person. 
a file called cache.t7 is there but i'm not sure what it is for.

###cascades
contains classifiers to detect object. comes from OpenCV project, not sure if they are used here.

###generated-embeddings
contains csv files. labels is used to store label number linked to each picture. 
Reps.csv and classified.pkl are important in training, the last one get deleted when running train db process. i'm not sure what they are used for yet. 

###notification
empty folder

###static
UI. AdminLte framework

###templates
Pages template from adminlte framework to display web pages. 

###testing
not used by the software. simply used to upload content by dev.

###training-images
include subfolders to train the system. 

###uploads
used to store images after they are uploaded through the UI, before they get processed. 



## Retrain database:

"""Trainng the classifier begins by aligning any images in the 
training-images directory and putting them into the aligned images
directory. Each of the aligned face images are passed through the 
neural net and the resultant embeddings along with their
labels (names of the people) are used to train the classifier
which is saved to a pickle file as a character stream"""



picture format for training can be jpg or png



