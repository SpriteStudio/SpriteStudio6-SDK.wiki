# はじめに
ここでは　CLI でのビルド手順について記載します。
GUI でのビルド手順については [SDKのビルド方法(GUI編)](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/SDK%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E6%96%B9%E6%B3%95(GUI%E7%B7%A8))を参照してください。

# 環境構築
## Windows

下記をインストールしてください。

- Visual Studio 2022 以上
- PowerShell
- [Qt](https://www.qt.io/download-open-source) (*1)
- [git](https://git-scm.com/downloads)
- [CMake](https://cmake.org/download/)

*1: Qt のバージョンは 6.5.1 を推奨しています。それ以外のバージョンを利用する場合は環境変数 `QT_PREFIX` にて 該当バージョンの Visual Studio の root path を指定してください。(e.g. 6.5.2 を利用する場合は `set QT_PREFIX=C:\Qt\6.5.2\msvc2019_64` か `set QT_PREFIX=C:\Qt\6.5.2\msvc2019_arm64` と設定してください。)


下記はオプショナルになります。
ビルドキャッシュを利用する場合、 Ninja と sccache を導入してください。

- [Ninja](https://ninja-build.org/)
- [sccache](https://github.com/mozilla/sccache)

[Scoop](https://scoop.sh/) を利用すれば下記コマンドでインストール可能です。

```cmd
scoop install ninja sccache
```

## macOS

下記をインストールしてください。

- Xcode
- [Qt](https://www.qt.io/download-open-source) (*1)
- [git](https://git-scm.com/downloads)
- [CMake](https://cmake.org/download/)

Xcode と Qt 以外は [homebrew](https://brew.sh/) を利用すれば下記コマンドでインストール可能です。

```bash
brew install git cmake
```

*1: Ss6Converter-Qt を Universal Binary 2 (x64 と arm64 両方対応)にするには Qt 本家から Qt をダウンロードしてください。Qt のバージョンは 6.5.1 を推奨しています。それ以外のバージョンを利用する場合は環境変数 `QT_PREFIX` にて Qt の root path を指定してください。(e.g. 6.5.2 を利用する場合は `export QT_PREFIX=~/Qt/6.5.2/macos` と設定してください。)

下記はオプショナルになります。
ビルドキャッシュを利用する場合、 sccache を導入してください。

- [sccache](https://github.com/mozilla/sccache)

[homebrew](https://brew.sh/) を利用すれば下記コマンドでインストール可能です。

```bash
brew install sccache
```

# ソース取得

```bash
git clone --recursive https://github.com/SpriteStudio/SpriteStudio6-SDK.git
```

# Ss6Converter ビルド
## Windows
### リリースビルド

Ss6Converter(コマンドライン) と Ss6Converter-Qt をパッケージングした zip アーカイブファイルを作るには `SpriteStudio6-SDK\Scripts\release_converter_win.bat` を実行します。
成果物は `SpriteStudio6-SDK\Tools\Ss6Converter.zip` となります。
デフォルトビルドタイプは Release になります。

```
.\Scripts\release_converter_win.bat
powershell Expand-Archive -Force .\Tools\Ss6Converter.zip .\Tools\
start .\Tools\Ss6Converter
```

### 開発ビルド

Ss6Converter のビルドは `SpriteStudio6-SDK\Scripts\build_converter_win.bat` を実行します。
ビルド作業ディレクトリは `SpriteStudio6-SDK\Build\Converter\build` となります。
デフォルトビルドタイプは Debug になります。

```
.\Scripts\build_converter_win.bat
.\Build\Converter\build\Debug\Ss6Converter.exe -h
```

Ss6Converter-Qt のビルドは `SpriteStudio6-SDK\Scripts\build_convertergui_win.bat` を実行します。
ビルド作業ディレクトリは `SpriteStudio6-SDK\Build\Ss6ConverterGUI\build` となります。
デフォルトビルドタイプは Debug になります。

```
.\Scripts\build_convertergui_win.bat
.\Build\Ss6ConverterGUI\Ss6ConverterGUI\build\Debug\Ss6ConverterGUI.exe # Ss6Converter を同封していないので変換できません。
```

## macOS
### リリースビルド

Ss6Converter(コマンドライン) と Ss6Converter-Qt をパッケージングした zip アーカイブファイルを作るには `SpriteStudio6-SDK/Scripts/release_converter_macos.sh` を実行します。
成果物は `SpriteStudio6-SDK/Tools/Ss6Converter_Mac.zip` となります。
デフォルトビルドタイプは Release になります。

```
./Scripts/release_converter_macos.sh
unzip -o ./Tools/Ss6Converter_Mac.zip -d ./Tools
open ./Tools/Ss6Converter
```

### 開発ビルド

Ss6Converter (コマンドライン)のビルドは`SpriteStudio6-SDK/Scripts/build_converter_macos.sh` を実行します。
ビルド作業ディレクトリは `SpriteStudio6-SDK/Build/Converter/build` となります。
ビルドタイプは Debug になります。

```bash
./Scripts/build_converter_macos.sh
./Build/Converter/build/Ss6Converter -h
```

Ss6Converter-Qt のビルドは `SpriteStudio6-SDK/Scripts/build_convertergui_macos.sh` を実行します。
ビルド作業ディレクトリは `SpriteStudio6-SDK/Build/Ss6ConverterGUI/build` となります。
ビルドタイプは Debug になります。

```bash
./Scripts/build_convertergui_macos.sh
open ./Build/Ss6ConverterGUI/Ss6ConverterGUI/build/Ss6ConverterGUI.app # Ss6Converter を同封していないので変換できません。
```

# Viewer2 ビルド
## Windows
### リリースビルド

### 開発ビルド
`SpriteStudio6-SDK\Scripts\build_viewer2_win.bat` を実行します。
`SpriteStudio6-SDK\Build\Viewer2\cmakeBuild` にてビルドします。

## macOS
### リリースビルド
SSViewer2 をパッケージングした zip アーカイブファイルを作るには `SpriteStudio6-SDK/Scripts/release_viewer2_macos.sh` を実行します。
成果物は `SpriteStudio6-SDK/Tools/viewer_sample_2_Mac.zip` となります。
デフォルトビルドタイプは Release になります。

```bash
./Scripts/release_viewer2_macos.sh
unzip -o ./Tools/viewer_sample_2_Mac.zip -d ./Tools
open ./Tools/viewer_sample_2_Mac
```

### 開発ビルド
`SpriteStudio6-SDK/Scripts/build_viewer2_macos.sh` を実行します。
`SpriteStudio6-SDK/Build/Viewer2/cmakeBuild` にてビルドします。
デフォルトビルドタイプは Debug になります。

```bash
./Scripts/build_viewer2_macos.sh
open Build/Viewer2/cmakeBuild/SSView2_artefacts/Debug/SSViewer2.app
```

# 全リリースビルド
## Windows

`SpriteStudio6-SDK\Scripts\release_win.bat` を実行します。

```
.\Scripts\release_win.bat
```

Ss6Converter, Ss6Converter-Qt と Viewer2 をリリースビルドし、zip 圧縮したファイルを `SpriteStudio6-SDK\Tools` に格納します。

## macOS
`SpriteStudio6-SDK/Scripts/release_macos.sh` を実行します。

```bash
./Scripts/release_macos.sh
```

Ss6Converter, Ss6Converter-Qt と Viewer2 をリリースビルドし、zip 圧縮したファイルを `SpriteStudio6-SDK/Tools` に格納します。