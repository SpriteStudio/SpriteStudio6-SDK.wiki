# はじめに
ここでは　CLI でのビルド手順について記載します。
GUI でのビルド手順については [SDKのビルド方法(GUI編)](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/SDK%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E6%96%B9%E6%B3%95(GUI%E7%B7%A8))を参照してください。

# 環境構築
## Windows

1. 下記をインストールしてください。
    - Visual Studio 2017 以上
    - [chocolatey](https://chocolatey.org/)
    - Qt (*1)
    - git

*1: Qt のバージョンは 5.11.2 を推奨しています。それ以外のバージョンを利用する場合は環境変数 `QT_PREFIX` にて 該当バージョンの Visual Studio の root path を指定してください。(e.g. 5.10.1 を利用する場合は `set QT_PREFIX=C:\Qt\5.10.1\msvc2017_64` と設定してください。)

## macOS

1. 下記をインストールしてください。
    - Xcode
    - [Homebrew](https://brew.sh)


# ソース取得

```bash
git clone --recursive https://github.com/SpriteStudio/SpriteStudio6-SDK.git
```

# ライブラリのインストール・ダウンロード

リポジトリ管理外のライブラリをシステムにインストール、またはソースディレクトリにダウンロードします。
コマンドラインプロンプトからの実行もしくは、エクスプローラー/Finder上からbatファイルをダブルクリックしてください。

## Windows
1. `SpriteStudio6-SDK\Build\Depends\prepare.bat` を**管理者権限**で実行してください。ビルドに必要なソフトウェアを chocolatey を利用してインストールします。
2. `SpriteStudio6-SDK\Build\Depends\allDownload.bat` を一般ユーザーで実行してください。ビルドに必要なライブラリをダウンロードし展開します。

## MacOS
1. `SpriteStudio6-SDK/Build/Dependsprepare_macos.sh` を一般ユーザーで実行してください。ビルドに必要なソフトウェアを homebrew を利用してインストールします。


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

# Viewer ビルド
## Windows
`SpriteStudio6-SDK\Scripts\build_viewer_win.bat` を実行します。
`SpriteStudio6-SDK\Build\Viewer\build` にてビルドします。

## macOS
`SpriteStudio6-SDK/Scripts/build_viewer_macos.sh` を実行します。
`SpriteStudio6-SDK/Build/Viewer/build` にてビルドします。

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

Ss6Converter, Ss6Converter-Qt と Viewer, Viewer2 をリリースビルドし、zip 圧縮したファイルを `SpriteStudio6-SDK\Tools` に格納します。

## macOS
`SpriteStudio6-SDK/Scripts/release_macos.sh` を実行します。

Ss6Converter, Ss6Converter-Qt と Viewer, Viewer2 をリリースビルドし、dmg や zip 圧縮したファイルを `SpriteStudio6-SDK/Tools` に格納します。
