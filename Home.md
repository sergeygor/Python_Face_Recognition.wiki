                            **Welcome to the Python_Face_Recognition wiki!**
***


**Face Recognition**
Recognize and manipulate faces from Python or from the command line with
the world’s simplest face recognition library.
Built using dlib’s state-of-the-art face recognition
built with deep learning. The model has an accuracy of 99.38% on the
Labeled Faces in the Wild benchmark.

**Preconditions:**
1.	Install CMake. This is an open-source, cross-platform family of tools designed to build, test and package software.
< pip install cmake >

2.	Install Face_recognition
<pip install face_recognition>

**Python files:**
In my example I exercised several .py files:
-	findFaces.py: Recognize the faces and location faces on the image
-	identifyFaces.py: Identify faces and draw boxes around with recognized or unrecognized faces from image with group of faces 
-	matchFaces.py: Compare the images and find if the desired person on the image
-	pullFaces.py: Pull faces from the image with group of faces on the image

Preconditions:
1.	Install CMake. This is an open-source, cross-platform family of tools designed to build, test and package software.
< pip install cmake >

2.	Install Face_recognition
<pip install face_recognition>

**Command line face recognition:**
-	To start form command line in my case run command:  _face_recognition knownFace unknownFace_
The output:
unknownFace/group04.jpeg,unknown_person
unknownFace/group04.jpeg,DonaldTrump
unknownFace/group02.jpeg,no_persons_found
unknownFace/unknown07.jpeg,DwayneTheRockJohnson
unknownFace/group03.jpeg,unknown_person
unknownFace/group03.jpeg,unknown_person
unknownFace/un01.jpg,AlbertEinstein
unknownFace/un02.jpg,unknown_person
unknownFace/group01.jpg,unknown_person
unknownFace/group01.jpg,unknown_person
unknownFace/group01.jpg,AlbertEinstein
unknownFace/group01.jpg,unknown_person
unknownFace/group01.jpg,unknown_person
unknownFace/group01.jpg,AlbertEinstein
unknownFace/un03.jpg,unknown_person
unknownFace/un06.jpg,unknown_person
unknownFace/un05.jpg,unknown_person

-	Get a distance how actually images match has to input tag --show-distance true: _face_recognition --show-distance true knownFace unknownFace_
The output:
unknownFace/group04.jpeg,unknown_person,None
unknownFace/group04.jpeg,DonaldTrump,0.5497696856591784
unknownFace/group02.jpeg,no_persons_found,None
unknownFace/unknown07.jpeg,DwayneTheRockJohnson,0.4217727133503185
unknownFace/group03.jpeg,unknown_person,None
unknownFace/group03.jpeg,unknown_person,None
unknownFace/un01.jpg,AlbertEinstein,0.4094856179472063
unknownFace/un02.jpg,unknown_person,None
unknownFace/group01.jpg,unknown_person,None
unknownFace/group01.jpg,unknown_person,None
unknownFace/group01.jpg,AlbertEinstein,0.5643299992941839
unknownFace/group01.jpg,unknown_person,None
unknownFace/group01.jpg,unknown_person,None
unknownFace/group01.jpg,AlbertEinstein,0.4087474616299073
unknownFace/un03.jpg,unknown_person,None
unknownFace/un06.jpg,unknown_person,None
unknownFace/un05.jpg,unknown_person,None

-	To make face recognition more precisely we can increase tolerance:  _face_recognition --tolerance 0.50 knownFace unknownFace _
The output:
unknownFace/group04.jpeg,unknown_person
unknownFace/group04.jpeg,unknown_person
unknownFace/group02.jpeg,no_persons_found
unknownFace/unknown07.jpeg,DwayneTheRockJohnson
unknownFace/group03.jpeg,unknown_person
unknownFace/group03.jpeg,unknown_person
unknownFace/un01.jpg,AlbertEinstein
unknownFace/un02.jpg,unknown_person
unknownFace/group01.jpg,unknown_person
unknownFace/group01.jpg,unknown_person
unknownFace/group01.jpg,unknown_person
unknownFace/group01.jpg,unknown_person
unknownFace/group01.jpg,unknown_person
unknownFace/group01.jpg,AlbertEinstein
unknownFace/un03.jpg,unknown_person
unknownFace/un06.jpg,unknown_person
unknownFace/un05.jpg,unknown_person

-	If we want just only names: _face_recognition knownFace unknownFace | cut -d ',' -f2 _
The output:
unknown_person
DonaldTrump
no_persons_found
DwayneTheRockJohnson
unknown_person
unknown_person
AlbertEinstein
unknown_person
unknown_person
unknown_person
AlbertEinstein
unknown_person
unknown_person
AlbertEinstein
unknown_person
unknown_person
unknown_person

**Notes:**
When I created the Python file findFaces.py to recognize faces on image.
I called _.load_image_file(path)_ This library is just calling _scipy.misc.imread(path)_ with a mode parameter. _scipy.misc.imread(path)_ read an image from a file as an array. This function is only available if Python Imaging Library (PIL) is installed. I believe we can use _cv2.imread()_ Instead. 

**Resource:**
Face_recognition: https://pypi.org/project/face_recognition/
Face_recognition package: https://face-recognition.readthedocs.io/en/latest/face_recognition.html
CMake: https://pypi.org/project/cmake/
dlib: http://dlib.net/







