<!-- TOC -->

- [Mac + OpenCV + Realsense + Python環境のインストール](#mac--opencv--realsense--python%E7%92%B0%E5%A2%83%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
    - [Realsense のインストール](#realsense-%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
        - [参考にしたサイト](#%E5%8F%82%E8%80%83%E3%81%AB%E3%81%97%E3%81%9F%E3%82%B5%E3%82%A4%E3%83%88)
        - [Note✍️](#note%EF%B8%8F)
    - [OpenCVのインストール](#opencv%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)
        - [⚠️注意！⚠️](#%E6%B3%A8%E6%84%8F)
- [その他参考サイト](#%E3%81%9D%E3%81%AE%E4%BB%96%E5%8F%82%E8%80%83%E3%82%B5%E3%82%A4%E3%83%88)

<!-- /TOC -->

# Mac + OpenCV + Realsense + Python環境のインストール

## Realsense のインストール

pythonでrealsenseを使用するには、Realsense SDKとpythonで使えるようにするwrapperというのが必要

### 参考にしたサイト
https://qiita.com/mizumasa/items/c6ca2c73fa86c9a5a39c

いくつかのパッケージをインストール
`$brew install python`はpyenvで既にインストールしてるからいらないかも

```
$brew install python
$brew install libusb pkg-config
$brew install homebrew/core/glfw3
$brew install cmake
```

自分の場合はWorkspaceディレクトリ内にLibralyディレクトリを作り、そこで作業をはじめました。

ソースコードのClone

```
$git clone https://github.com/IntelRealSense/librealsense.git
```

Cloneしたディレクトリに移動

```
$cd librealsense
```

buildディレクトリを作り、そこでrealsense SDKをインストールしていく

```
$mkdir build && cd build
```

cmakeを使ってビルドの下準備
ここで、`-DBUILD_PYTHON_BINDINGS=true`と設定することで、python用のモジュールもビルドしてくれる

```
cmake ../ -DBUILD_EXAMPLES=true -DBUILD_GRAPHICAL_EXAMPLES=true -DBUILD_PYTHON_BINDINGS=bool:true -DPYTHON_EXECUTABLE=$(which python3)
```

---

### Note✍️

参考したサイトではこのようにしていた

```
cmake .. -DBUILD_EXAMPLES=true -DBUILD_WITH_OPENMP=false -DHWM_OVER_XU=false -DBUILD_PYTHON_BINDINGS=true -DPYTHON_EXECUTABLE:FILEPATH=/usr/local/bin/python  -G "Unix Makefiles"
```

記憶が曖昧だけど、cmakeで`-DPYTHON_EXECUTABLE=$(which python3)`の設定も必要らしい？
historyを載せておきます

```
 1175  cmake ../ -DBUILD_EXAMPLES=true -DBUILD_GRAPHICAL_EXAMPLES=true -DBUILD_PYTHON_BINDINGS=bool:true
 1176  ls
 1177  make -j4
 1178  sudo make install
 1179  pip3 install opencv-python
 1180  python3
 1181  cmake .. -DBUILD_PYTHON_BINDINGS=bool:true -DPYTHON_EXECUTABLE=$(which python3)
 1182  make -j4
 1183  sudo make install
```

最終的には、

```
cmake ../ -DBUILD_EXAMPLES=true -DBUILD_GRAPHICAL_EXAMPLES=true -DBUILD_PYTHON_BINDINGS=bool:true -DPYTHON_EXECUTABLE=$(which python3)
```

でいいと思う。できなかったらhistory通りに実行してみるといいかも

---

ビルドする。時間かかるから気長に待とう。 `-j4`オプションで4つのスレッドを使用して処理できる

```
make -j4
sudo make install
```

インストールできたか確認 errorが出なければOK

```
-> % python3
Python 3.7.6 (default, Feb  8 2020, 03:44:04)
[Clang 11.0.0 (clang-1100.0.33.17)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import pyrealsense2
>>>
```

`$realsense-viewer`で簡単にどういう画像が取れているか確認できる

## OpenCVのインストール

pipを使う

### ⚠️注意！⚠️

普通に`pip3 install opencv-python`でやろうとすると、`OpenCVのcv2.imshow()`のコードでエラーが起きてしまう
こんな感じ↓

```
qt.qpa.plugin: Could not find the Qt platform plugin "cocoa" in ""
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

[1]    50219 abort      QT_DEBUG_PLUGINS=1 python3 showimg.py
```

バージョンを下げてインストールしてみたら、うまくいった
[参考](https://stackoverflow.com/questions/60032540/opencv-cv2-imshow-is-not-working-because-of-the-qt)

---

ということで、バージョンを指定してインストール

```
pip3 install opencv-python==4.1.0.25
```

`import cv2` をやってエラーが起きなければOK

# その他参考サイト

[RealSence D435をPythonで使う【とりあえず表示編】（Windows10）](https://qiita.com/tom_eng_ltd/items/ae5f27b2d17edb1d47e5)

[Pythonではじめる3Dセンシング!!](http://mirai-tec.hatenablog.com/entry/2018/07/29/150902)
