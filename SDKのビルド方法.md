# はじめに
ここでは　CLI でのビルド手順について記載します。
GUI でのビルド手順については [SDKのビルド方法(GUI編)](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/SDK%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E6%96%B9%E6%B3%95(GUI%E7%B7%A8))を参照してください。

# 環境構築
## Windows

下記をインストールしてください。

- Visual Studio 2017 以上
- PowerShell
- [Qt](https://www.qt.io/download-open-source) (*1)
- [git](https://git-scm.com/downloads)
- [CMake](https://cmake.org/download/)

*1: Qt のバージョンは 5.11.2 を推奨しています。それ以外のバージョンを利用する場合は環境変数 `QT_PREFIX` にて 該当バージョンの Visual Studio の root path を指定してください。(e.g. 5.10.1 を利用する場合は `set QT_PREFIX=C:\Qt\5.10.1\msvc2017_64` と設定してください。)

## macOS

下記をインストールしてください。

- Xcode
- [Qt](https://www.qt.io/download-open-source)
- [git](https://git-scm.com/downloads)
- [CMake](https://cmake.org/download/)

Xcode 以外は [homebrew](https://brew.sh/) を利用すれば下記コマンドでインストール可能です。

```bash
brew install qt@5 git cmake
```

# ソース取得

```bash
git clone --recursive https://github.com/SpriteStudio/SpriteStudio6-SDK.git
```

# Ss6Converter ビルド
## Windows

Ss6Converter (コマンドライン)のビルドは`SpriteStudio6-SDK\Scripts\build_converter_win.bat` を実行します。
ビルド作業ディレクトリは `SpriteStudio6-SDK\Build\Converter\build` となります。

Ss6Converter-Qt のビルドは `SpriteStudio6-SDK\Scripts\build_convertergui_win.bat` を実行します。
ビルド作業ディレクトリは `SpriteStudio6-SDK\Build\Ss6ConverterGUI\` となります。

## macOS

Ss6Converter (コマンドライン)のビルドは`SpriteStudio6-SDK/Scripts/build_converter_macos.sh` を実行します。
ビルド作業ディレクトリは `SpriteStudio6-SDK/Build/Converter/build` となります。

Ss6Converter-Qt のビルドは `SpriteStudio6-SDK/Scripts/build_convertergui_macos.sh` を実行します。
ビルド作業ディレクトリは `SpriteStudio6-SDK/Build/Ss6ConverterGUI` となります。

# Viewer2 ビルド
## Windows
`SpriteStudio6-SDK\Scripts\prepare_build_viewer2_win.bat` を実行し、ビルド前の準備をします。
`SpriteStudio6-SDK\Scripts\build_viewer2_win.bat` を実行します。
`SpriteStudio6-SDK\Build\Viewer2\cmakeBuild` にてビルドします。

## macOS
`SpriteStudio6-SDK/Scripts/prepare_build_viewer2_macos.sh` を実行し、ビルド前の準備をします。
`SpriteStudio6-SDK/Scripts/build_viewer2_macos.sh` を実行します。
`SpriteStudio6-SDK/Build/Viewer2/cmakeBuild` にてビルドします。

# リリースビルド
## Windows

`SpriteStudio6-SDK\Scripts\release_win.bat` を実行します。

Ss6Converter, Ss6Converter-Qt と Viewer2 をリリースビルドし、zip 圧縮したファイルを `SpriteStudio6-SDK\Tools` に格納します。

## macOS
`SpriteStudio6-SDK/Scripts/release_macos.sh` を実行します。

Ss6Converter, Ss6Converter-Qt と Viewer2 をリリースビルドし、zip 圧縮したファイルを `SpriteStudio6-SDK/Tools` に格納します。