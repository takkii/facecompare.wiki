<div align="right">
    <a href="https://github.com/takkii/facecompare/wiki/manual">原文(英語)</a> / 日本語
    <p> ※ 原文(英語)を加筆し、日本語化しました。</p>
</div>

### イヌワシ

- 顔認識システムを細分化しました。

※ 更新履歴: [2025/07/14]

#### 始めに

```markdown
精度が低いほど同一人物である可能性が高くなります。
```

※ 同じ写真でも精度が0になることはありません。

> 私自身が20代～40代前半の就職活動で使った履歴書写真をもとに顔写真を比較してみました。 

> 精度が0.31以下に保つように比較します。同じ条件の顔写真でも別人として認識されてしまうことがわかりました。

※ ただし、これは私の個人的な意見です。

#### v1.0.2

~~この画像は本人です。(v1.0.0 ~ v1.0.1)~~

> 顔認識比較後の出力メッセージの内容を変更しました。

※ メッセージによる混乱を避けるため⭕️❎️に変更しました。

#### v1.0.3

```markdown
使用する顔検出モデル。
「hog」は精度は劣りますが、CPU では高速です。
「cnn」はより正確なディープラーニングモデルであり、
GPU/CUDA アクセラレーション (利用可能な場合)。
初期値は「hog」です。
```

```python
...
# 初期値は「hog」です。
lo_before = face_recognition.face_locations(my_before, model='cnn')
lo_after = face_recognition.face_locations(my_after, model='cnn')
...
```

[face-recognition ドキュメント](https://face-recognition.readthedocs.io/en/latest/face_recognition.html)

#### 変更履歴: 2025年七夕, v1.0.4

> 内包している機能を分離しました。

#### v1.0.5 ~ v1.0.5.1

- 精度評価: 精度が 0.32 より大きい場合は例外がスローされます。

- デバッグ出力、⭕️❎️ が削除されました。

- インストール中に依存するライブラリを解決します。

- 内部構造がリファクタリングされました。

※ 顔写真の精度評価や信頼性の担保のためなどにご利用ください。

> 動作しない場合は、Pythonコードを自分で修正してください。

※ WSL2でユーザテスト済み、run.py。(確認したバージョン: v1.0.0 ~ v1.0.5.1)

#### v1.0.5.1 (固定)

```markdown
例えば、ユニットテストに使用できます。
用途、現在作業している人物が同一人物であるかどうかを確認するために使います。
```

> unit/facecompare.py

```python
import face_recognition
import golden_eagle as ga
import gc
import os
import threading


# face class
class Face(threading.Thread):

    # use thread
    def __init__(self):
        threading.Thread.__init__(self)

    # run method
    def run(self):
        # Windows Env.
        if os.path.exists(os.path.expanduser('~/images/')):
            # My Face picture in images folder.
            my_before = face_recognition.load_image_file(
                os.path.expanduser('~/images/myself.gif'))
            my_after = face_recognition.load_image_file(
                os.path.expanduser('~/images/myself2.gif'))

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

        # Image Folder not found.
        else:
            raise ValueError("None, Please Check the image Folder")

        # golden-eagle version.
        print(
            '-----------------------------------------------------------------'
        )
        print('\n')
        print("golden-eagle_version: " + ga.__version__)

        # Guarantee of reliability.
        ga.compare_before_after(my_before, my_after)


# try ~ except ~ finally.
try:
    thread = Face()
    thread.run()
# Custom Exception, raise throw.
except ValueError as ext:
    print(ext)
    raise RuntimeError from None

# Once Exec.
finally:
    # GC collection.
    gc.collect()
```

- これをユニットテストフォルダーに追加します(例: unit/facecompare.py を作成します)。

※ Pythonプロジェクト内、GitHub ActionsなどのCIで使用することを目的としています。

#### 通常は動作検証に使用します(run.py)。

```python
import cv2
import golden_eagle as ga
import face_recognition
import japanize_matplotlib
import gc
import matplotlib.pyplot as plt
import numpy as np
import os
import threading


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

            # A list of dicts of face feature locations (eyes, nose, etc)
            # model – Optional - which model to use.
            # “large” (default) or “small”.
            around_the_face_b = face_recognition.face_landmarks(my_before,
                                                                lo_before,
                                                                model='small')
            around_the_face_a = face_recognition.face_landmarks(my_after,
                                                                lo_after,
                                                                model='small')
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

            # A list of dicts of face feature locations (eyes, nose, etc)
            # model – Optional - which model to use.
            # “large” (default) or “small”.
            around_the_face_b = face_recognition.face_landmarks(
                my_before, lo_before)
            around_the_face_a = face_recognition.face_landmarks(
                my_after, lo_after)

        # Config Folder not found.
        else:
            raise ValueError("None, Please Check the Config Folder")

        # golden-eagle version.
        print("golden-eagle_version: " + ga.__version__)

        # Guarantee of reliability.
        ga.compare_before_after(my_before, my_after)

        # The data is processed as a feature quantity.
        en_b = face_recognition.face_encodings(my_before)[0]
        en_a = face_recognition.face_encodings(my_after)[0]
        face_d: npt.NDArray = face_recognition.face_distance([en_b], en_a)
        hyoka: npt.DTypeLike = (np.floor(face_d * 1000).astype(int) / 1000)

        # Accuracy evaluation, no face photo editing.
        accuracy = "accuracy:" + str(hyoka)
        print(accuracy)

        # Face coordinate.
        print("Before Image, Get face coordinates  :" + str(lo_before))
        print("After Image, Get face coordinates :" + str(lo_after))

        # Get around the face
        print("Before Image, Get around the face :" + str(around_the_face_b))
        # print("After Image, Get around the face :" + str(around_the_face_a))

        # Use dlib, face recognition.
        cv2.startWindowThread()
        # Use face recognition my_after/my_before.
        cv2.imshow('Yourself before picture image.', my_before)
        cv2.imshow('Yourself after picture image.', my_after)
        # Window closes in 8 seconds
        cv2.waitKey(15000)
        cv2.waitKey(1)
        cv2.destroyAllWindows()
        cv2.waitKey(1)

        # 日本語訳
        jp_names = {
            'nose_bridge': '鼻筋',
            'nose_tip': '鼻先',
            'top_lip': '上唇',
            'bottom_lip': '下唇',
            'left_eye': '左目',
            'right_eye': '左目',
            'left_eyebrow': '左眉毛',
            'right_eyebrow': '右眉毛',
            'chin': '下顎'
        }

        # my_before load image, Plotting face recognition with matplotlib.
        fig = plt.figure('Yourself before picture image.',
                         figsize=(7, 7),
                         facecolor='lightskyblue',
                         layout='constrained')
        bx = fig.add_subplot()
        bx.imshow(my_before)
        bx.set_axis_off()
        for face in around_the_face_b:
            for name, points in face.items():
                points = np.array(points)

                bx.plot(points[:, 0],
                        points[:, 1],
                        'o-',
                        ms=3,
                        label=jp_names[name])
                bx.legend(fontsize=14)
                bx.set_title('Face Recognition Range')

        plt.show()

        # my_after load images, Plotting face recognition with matplotlib.
        fig = plt.figure('Yourself after picture image.',
                         figsize=(7, 7),
                         facecolor='deeppink',
                         layout='constrained')
        ax = fig.add_subplot()
        ax.imshow(my_after)
        ax.set_axis_off()
        for face in around_the_face_a:
            for name, points in face.items():
                points = np.array(points)
                ax.plot(points[:, 0],
                        points[:, 1],
                        'o-',
                        ms=3,
                        label=jp_names[name])
                ax.legend(fontsize=14)
                ax.set_title('Face Recognition Range')

        plt.show()

# try ~ except ~ finally.
try:
    thread = Face()
    thread.run()
# Custom Exception, raise throw.
except ValueError as ext:
    print(ext)
    raise RuntimeError from None

# Once Exec.
finally:
    # GC collection.
    gc.collect()
```

> python run.py

※ ライブラリをインストールしてから、上記のpythonファイルを作成してください。

> 2枚の画像が同一人物のものであるかどうかをデータ科学的に検証します。

### PyPiでfacecompareを登録しようとすると、パッケージ名の衝突が発生しました。

#### 環境構築

```markdown
# pypiからインストールします
pip3 install golden-eagle

# ホームディレクトリに移動
cd $HOME

# ダウンロード
curl --output requirements.txt https://raw.githubusercontent.com/takkii/facecompare/refs/heads/main/requirements.txt

# 依存ライブラリ解消
pip3 install -r requirements.txt

# 不要なので削除してください
rm -rf requirements.txt
```

> pypiパッケージを使用していて動作しない場合は、

※ requirements.txt 内の依存ライブラリを解決してみてください。