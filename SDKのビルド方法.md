SDKをビルドする事によってSS6Converterとビュアーを作製する事ができます。  

本ソースのビルドには以下のライブラリが必要です。  
実行時にも下記DLLが必要な場合がありますので、実行形式と同じフォルダに配置して下さい。  
viewer_sampleでは本体ソースコードのcmake実行よりも先に下記OpenGL系ライブラリの導入が必要となります。  

下記、ライブラリを導入後、SDKを展開してできたフォルダ内にあるBuildフォルダでcmakeの実行を行うと各プラットフォーム毎にビルドが行えるソリューションファイル等が作成されます。  

ただしOPTPiX SpriteStudioのsspj、ssce、ssaeの各XMLファイルの読み込みについては、下記のOpenGL系ライブラリの導入は必要なく、cmakeの実行でビルドが可能です。  


- Windows/MacOSX共通  
  CMake  
  http://www.cmake.org/  
  3.9.0-rc2でビルドを確認しました。  

## Windows  
- VisualStudioのインストール  
  ダウンロードサイト：https://www.visualstudio.com/ja-jp/products/visual-studio-express-vs.aspx  
  Microsoft Visual Studio Community 2017  

- CMakeの導入  
  ダウンロードサイト：http://www.cmake.org/  
  CMakeのリンクをクリック。  
  ダウンロードのリンク画像をクリックするとダウンロードが始まります。  

- プロジェクトファイルの作成  
  フォルダの作成  
  SpriteStudio6-SDKはチェックアウトしたSDKフォルダのパスになります。  
  SpriteStudio6-SDK\Build\project フォルダを作成します。  
  SpriteStudio6-SDK\Build\program フォルダを作成します。  

  - Cmake(cmake-gui)を実行  
    Where is the source code:　に　SpriteStudio6-SDK\Build を設定します。  
    Where to build the binaries: に　SpriteStudio6-SDK\Build\project を設定します。  

  - configureボタンを押す。  
    visual studioのバージョンを選択する画面が表示されるので、  
    Visual Studio 15 2017  
    Use default native compilers  
    を選択し、Finishボタンを押します。  

  - 画面中央に赤字で表示される項目の変更  
    CMAKE_INSTALL_PREFIX　の Valueをクリックし、  
    SpriteStudio6-SDK\Build\program  
    を設定しconfigureボタンを押します。  

  - 赤で表示される項目がなくなったら、Generateボタンを押します。  
    SpriteStudio6-SDK\Build\projectフォルダににVisual Studioのソリューションファイルが作成されます。  

- ライブラリのインストール  
  - Python  
    ダウンロードサイト：http://www.python.jp/  
    動作確認バージョン：Python 2.7.8  
    Windows x86 MSI Installer (2.7.8)をクリックして　python-2.7.8.msi　をダウンロードします。  
    ディフォルトではC:\Python27にインストールが行われます。  

  - Boost C++ Libraries  
    ダウンロードサイト：http://www.boost.org/  
    動作確認バージョン：1.64.0  
    boost_1_64_0.zipをダウンロードし、zipファイルを解凍後、適当なフォルダに移動します。  
    VS2012 の開発者コマンド プロンプトを起動します。資料（http://msdn.microsoft.com/ja-jp/library/ms229859(v=vs.110).aspx）  

  - コマンドプロンプトで次のコマンドを実行します。  
    cd (解凍したディレクトリ)  
    bootstrap.bat  
　  
    b2.exe、bjam.exeが作成されます。  
    ここではC:\boost\フォルダにインストールします。  
    Program Filesのような管理者権限が必要なフォルダは権限がないとインストールに失敗するので避けたほうがよいでしょう。  
　  
    続けて次のコマンドを実行します。  
    b2.exe install -j2 toolset=msvc --prefix=C:\boost\  
    msvc0　が　VisualStudio用ライブラリ作成の設定になります。  

- glew
  ダウンロードサイト：http://glew.sourceforge.net/  
  動作確認バージョン：2.0.0  
  glew-2.0.0.zipをダウンロードし、zipファイルを解凍後、適当なフォルダに移動します。  

  - Cmake(cmake-gui)を実行  
    Where is the source code:　に　glew-2.0.0/build/cmake を設定します。  
    Where to build the binaries: に　glew-2.0.0/build/project を設定します。  

  - configureボタンを押す。  
    visual studioのバージョンを選択する画面が表示されるので、  
    Visual Studio 15 2017  
    Use default native compilers  
    を選択し、Finishボタンを押します。  

  - Generateボタンを押します。  
    SpriteStudio6-SDK\Build\projectフォルダににVisual Studioのソリューションファイルが作成されます。  

  - ビルドします  　  
    C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.10.25017\include に  
  　glew-2.0.0\include\GL フォルダをコピーします。  
    C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.10.25017\lib\x86　に  
    glew-2.0.0\build\project\lib\Debug\glew32d.lib をコピーします。  
    C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.10.25017\lib\x86　に  
    glew-2.0.0\build\project\lib\Release\glew32.lib をコピーします。  

- glfw
  ダウンロードサイト：http://www.glfw.org/download.html  
  動作確認バージョン：Version 3.2.1  
  Source packageをクリックして　glfw-3.2.1.zip　をダウンロードし、zipファイルを解凍後、適当なフォルダに移動します。  

  - Cmake(cmake-gui)を実行  
    Where is the source code:　に　glfw-3.2.1 を設定します。  
    Where to build the binaries: に　glfw-3.2.1\project を設定します。  

  - configureボタンを押す。  
    visual studioのバージョンを選択する画面が表示されるので、  
    Visual Studio 15 2017  
    Use default native compilers  
    を選択し、Finishボタンを押します。  

  - Generateボタンを押します。  
    glfw-3.2.1\projectフォルダににVisual Studioのソリューションファイルが作成されます。  

  - ビルドします  　  
    C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.10.25017\include に  
    glfw-3.2.1\include\GLFW フォルダをコピーします。  
    C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.10.25017\lib\x86　に  
    glfw-3.2.1\project\src\Debug\glfw3.libをglfw3d.lib にリネームしてコピーします。  
    C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.10.25017\lib\x86　に  
    glfw-3.2.1\project\src\Release\glfw3.lib をコピーします。  

- AntTweakBar  
  ダウンロードサイト：http://anttweakbar.sourceforge.net/doc/  
  動作確認バージョン：Version 1.16  
  AntTweakBar_116.zip　をダウンロードしzipファイルを解凍後、適当なフォルダに移動します。  
　  
  C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.10.25017\include に  
  AntTweakBar\include\AntTweakBar.h をコピーします。  
  C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\VC\Tools\MSVC\14.10.25017\lib\x86　に  　
  AntTweakBar\lib\AntTweakBar.lib をコピーします。  

- ソリューションのビルド  
  ライブラリパスの設定  
  sssdk.slnソリューションを開きます。  
  ソリューションエクスプローラーから次のプロジェクトのプロパティを開き設定を変更します。 
  
  - Ss6Converter  
  - viewer_sample_gl  
　  
- プロパティの設定  
  VC++ディレクトリを選択  
  C/C++＞全般  
  追加のインクルードディレクトリに設定されているboostライブラリのパスを変更する。  
  C:\boost\include\boost-1_56　へ変更。  
  Pythonを別のフォルダへインストールした場合は変更を行う。  
　  
  リンカー＞全般  
  追加のライブラリディレクトリに設定されているboostライブラリのパスを変更する。  
  Pythonを別のフォルダへインストールした場合は変更を行う。  
　  
  ALL_BUILDプロジェクトのビルドを行う。  

- 実行  
  SpriteStudio6-SDK\Build\project\Debugフォルダにデバッグ版の実行ファイルが作成されます。  
  SpriteStudio6-SDK\Build\project\Releaseフォルダにリリース版の実行ファイルが作成されます。  
  SS6Converter.exe　の実行には同じフォルダに　AntTweakBar.dll　をコピーする必要があります。  
  viewer_sample_gl.exe　の実行には同じフォルダに　AntTweakBar.dll、glew32.dll　をコピーする必要があります。  

- Viewer2のビルド
    - JUCE5の導入  
    以下のサイトからJUCE5をダウンロードし、C:\以下に解凍します。
        - ダウンロードサイト : [https://shop.juce.com/get-juce](https://shop.juce.com/get-juce)  
        - 解凍先 : C:\JUCE\\...  
    - ソリューションファイルの生成  
    JUCE5にはCMakeに相当するプログラム(Projucer.exe)が付属します。本リポジトリのViewer2.jucerをダブルクリックするとProjucer.exeが起動します。  
    起動したProjuce.exe上で、ソリューションファイル作成ボタン(右上にある丸いVisualStudioのアイコン)を押下します。  
    ソリューションファイル(SSViewer2.sln)が生成されます。
        - Viewer2.jucer : SpriteStudio6-SDK\Build\Viewer2\Viewer2.jucer  
        - Projucer : C:\JUCE\Projucer.exe  
        - SSViewer2.sln : SpriteStudio6-SDK\Build\Viewer2\Builds\VisualStudio2017\SSViewer2.sln
    - ビルド  
    SSViewer2.slnをVisualStuidoで開き、ビルドを実行します。

## MacOSX
- glfw3	 
  http://www.glfw.org/  
  http://www.glfw.org/download.html  

  downloadページでSource archiveからソースをダウンロードして下さい。  
  cmake用のCmakeListがありますので、cmakeを実行してxcodeもしくはgcc用のmakeファイルを作成してください。  
  その後、xcodeであれば、ALLBUILD、Installのプロジェクトを実行してください。  

  gccの場合は、make installを実行ください。  
  MacOS Lion以降では、makeを実行するためには、  
  ”Command Line Tools for Xcode”を導入する必要があります。  

  導入は、XCodeの[Preference] - [Downloads] - [Components] から導入可能です。  

  Installが実行されると、/usr/local/lib /usr/local/includeへコピーがおこなわれます。  

- anttweakbar  
  Macでは、Brewを使うのが手っ取り早いです。  
  下記リポジトリに導入方法がありますのでご参照ください。  
  https://github.com/davidcox/AntTweakBar  
　  
  Mac標準ではwgetができないため、これも先にbrewで導入下さい。  

- Viewer2のビルド
    - JUCE5の導入  
    以下のサイトからJUCE5をダウンロードし、ホームディレクトリに解凍します。
        - ダウンロードサイト : [https://shop.juce.com/get-juce](https://shop.juce.com/get-juce)  
        - 解凍先 : ~/JUCE/...  
    - プロジェクトファイルの生成  
    JUCE5にはCMakeに相当するプログラム(Projucer.app)が付属します。本リポジトリのViewer2.jucerをダブルクリックするとProjucer.appが起動します。  
    起動したProjucer.app上で、プロジェクトファイル作成ボタン(右上にある丸いXCodeのアイコン)を押下します。  
    プロジェクトファイル(SSViewer2.xcodeproj)が生成されます。
        - Viewer2.jucer : SpriteStudio6-SDK/Build/Viewer2/Viewer2.jucer  
        - Projucer : ~/JCUE/Projucer.app  
        - SSViewer2.xcodeproj : SpriteStudio6-SDK/Build/Viewer2/Builds/MacOSX/SSViewer2.xcodeproj
    - ビルド  
    SSViewer2.xcodeprojをXCodeで開き、ビルドを実行します。

## ビルド確認環境
Windows8.1 Pro 64bit　Microsoft Visual Studio Express 2013 for Windows Desktop  
MacOSX 10.9.5 XCode Version 6.1.1  
