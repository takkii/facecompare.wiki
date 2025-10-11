<div align="right">
    English (origin) / English (<a href="https://github.com/takkii/facecompare/blob/main/wiki/manual.md">HEAD</a>) / <a href="https://github.com/takkii/facecompare/wiki/manual_ja">Japanese</a>
</div>

### Golden-Eagle

- We have subdivided the face recognition system.

※ Change_history: [2025/07/14]🆙

#### Getting started

```markdown
The lower the accuracy, the greater the possibility that it is the same person.
```

※ The accuracy will never be 0 even for the same photo.

> I did a face comparison based on the resume photos used in job hunting for people in their 20s to early 40s. 

> If the accuracy was not kept below 0.31, the results would look like someone else's face,

> even if it was my own face. However, this is my personal opinion.

#### v1.0.2

~~This image is of the person himself. (v1.0.0 ~ v1.0.1)~~

> Contents of the output message after face recognition comparison.

※ To avoid confusion, I changed it to ⭕️❎️.

#### v1.0.3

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

#### ChangeLog: 2025/07/07(七夕), v1.0.4

> The functions have been separated.

#### v1.0.5 ~ v1.0.5.1

- Accuracy evaluation: An exception will be thrown if the accuracy is greater than 0.32.

- print debug, ⭕️❎️ has been removed.

- Resolve, Dependent libraries during installation.

- The internal structure has been refactored.

※ Please use this library to evaluate the accuracy of facial photos and ensure their reliability.

> If it doesn't work, please fix the python code yourself.

※ Tested, run.py on WSL2. (check: v1.0.0 ~ v1.0.5.1)

#### v1.0.5.1 (Leave it in place)

```markdown
It can be used for unit testing.
Purpose, You can check if the person working on it is the same person.
```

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

> If you are using a pypi package and it doesn't work,

※ Try resolving the dependent libraries in requirements.txt.