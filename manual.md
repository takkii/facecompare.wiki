### Getting started

```markdown
The lower the accuracy, the greater the possibility that it is the same person.
```

※ The accuracy will never be 0 even for the same photo.

#### golden-eagle (v1.0.2 ~)

~~This image is of the person himself.~~

> Contents of the output message after face recognition comparison.

※ To avoid confusion, I changed it to ⭕️❎️.

#### golden-eagle (v1.0.3 ~)

```markdown
Which face detection model to use.
“hog” is less accurate but faster on CPUs.
“cnn” is a more accurate deep-learning model,
which is GPU/CUDA accelerated (if available).
The default is “hog”.
```

```python
...
# The default is “hog”.
lo_before = face_recognition.face_locations(my_before, model='cnn')
lo_after = face_recognition.face_locations(my_after, model='cnn')
...
```

[face-recognition_documents](https://face-recognition.readthedocs.io/en/latest/face_recognition.html)

#### How to use

```python
import facecompare as fc
import face_recognition
import gc
import os
import threading

from typing import Optional


class Face(threading.Thread):

    def __init__(self):
        threading.Thread.__init__(self)

    def run(self):
        # Windows Env.
        if os.path.exists(os.path.expanduser('~/images/')):
            # My Face picture in images folder.
            my_before = face_recognition.load_image_file(
                os.path.expanduser('~/images/myself.gif'))
            my_after = face_recognition.load_image_file(
                os.path.expanduser('~/images/myself2.gif'))
            # The default is “hog”.
            lo_before = face_recognition.face_locations(my_before, model='cnn')
            lo_after = face_recognition.face_locations(my_after, model='cnn')
        # WSL2 Env.
        elif os.path.exists(
                os.path.expanduser(
                    '/mnt/c/Users/username/images')):
            my_before = face_recognition.load_image_file(
                os.path.expanduser(
                    '/mnt/c/Users/username/images/myself.gif'))
            my_after = face_recognition.load_image_file(
                os.path.expanduser(
                    '/mnt/c/Users/username/images/myself2.gif'))
            # The default is “hog”.
            lo_before = face_recognition.face_locations(my_before, model='cnn')
            lo_after = face_recognition.face_locations(my_after, model='cnn')
        # Config Folder not found.
        else:
            raise ValueError("None, Please Check the Config Folder")

        # facecompare version.
        print("facecompare_version: " + fc.__version__)

        # Accuracy assessment.
        fc.compare_before_after(my_before, my_after)

        # Face coordinate.
        print("Before Image, Get face coordinates  :" + str(lo_before))
        print("After Image, Get face coordinates :" + str(lo_after))

try:
    thread = Face()
    thread.run()
# Custom Exception.
except ValueError as ext:
    print(ext)
    raise RuntimeError from None

# Once Exec.
finally:
    # GC collection.
    gc.collect()
```

※ Install the library and then create the above python file.

> We scientifically verify whether the two images are of the same person.

### When using facecompare on PyPi, there was a package name collision.

#### This has been refactored.

```python
# import facecompare as fc
import golden_eagle as ga

# print("facecompare_version: " + fc.__version__)
print("golden-eagle_version: " + ga.__version__)

# fc.compare_before_after(my_before, my_after)
ga.compare_before_after(my_before, my_after)
```

※ Please apply the above changes when using the PyPi package.

#### ENV

```markdown
# install
pip3 install golden-eagle

# home directory
cd $HOME

# command line downloads
curl --output requirements.txt https://raw.githubusercontent.com/takkii/facecompare/refs/heads/main/requirements.txt

# resolved dependency
pip3 install -r requirements.txt

# delete it as it is not necessary
rm -rf requirements.txt
```

※ Please also apply requirements.txt, when using pypi packages.