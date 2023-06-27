===============================================================

# SpriteStudio 6 SDK

  Copyright © CRI Middleware Co., Ltd.

===============================================================

## <a name="about">概要  
本SDKは、[OPTPiX SpriteStudio 6以降](http://www.webtech.co.jp/spritestudio/)で製作されたデータ(sspj,ssce,ssae,ssee)をユーザーの皆様の再生環境に応じて柔軟にご利用いただくためのライブラリ、およびツール群で構成されます。  

- sspjLib :SpriteStudioのプロジェクトファイルsspjを解析するためのライブラリです。  
  - ローダー：SpriteStudio 6 形式のファイル(sspj,ssce,ssae,ssee）の読み込みモジュール  
  - アニメータ：座標変換、補間計算などを行うアニメーションモジュール  
  - ドローワー：OpenGL を利用した描画モジュール
- Tools：ライブラリを使用して作成されたツールです。  
  - ビューアー：Windows/Mac 用ビューアーサンプル  
  - コンバータ：sspjファイルから再生プログラム用のファイル(.ssbp .json等)へ変換します。  

### 想定する用途
本SDKの用途は、sspjを解析して新たなプラットフォーム用プレイヤーを作成したり、別のフォーマットにデータを加工、変換するツールの作成となります。  
ゲームやアプリで使用する場合は、アニメーション制御に特化したプレイヤープログラムを公開しています。  
またアニメーション編集に役立つ外部ツールも公開していますので、以下のリンクを参照してみてください。  
- [OPTPiX ヘルプセンター](http://www.webtech.co.jp/help/ja/spritestudio/download/forprogrammer/)  
- [GitHubのSpriteStudioリポジトリ](https://github.com/SpriteStudio?tab=repositories)  

### 免責事項  
本SDKは**リファレンス実装**を目指してメンテナンスされています。  
特定のプラットフォームを意識した最適化は行わず、ある程度の冗長性を維持しています。  
develop ブランチは最新の開発版のため、何らかの不具合が含まれている可能性があります。  
安定版が必要な場合[Releases](https://github.com/SpriteStudio/SpriteStudio6-SDK/releases)から取得してください。

## 対応する SpriteStudio のバージョン

**SDKバージョン_SpriteStudioバージョン** の形式 (例: 2.2.0_SS7.1.0) でリリースが作られています。  
詳しくは[Releases](https://github.com/SpriteStudio/SpriteStudio6-SDK/releases) をご覧ください。

## SDKのビルド方法
- [SDKのビルド方法](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/SDK%E3%81%AE%E3%83%93%E3%83%AB%E3%83%89%E6%96%B9%E6%B3%95)  
- [(参考) SS6Converter、ビューアーをビルドする方法](http://www.webtech.co.jp/help/ja/spritestudio/guide/output6/sdk/#viewer_build)<br />*※ヘルプセンターのページにジャンプします。*

## ssbpファイルを利用する場合の注意点
ssbpファイルにはフォーマットバージョンが存在し、ご利用の再生プログラム(SS6Player for Cocos2d-x および ssbpLib)のバージョンに応じて対応したフォーマットのファイルを出力するコンバータ(本SDK同梱)を利用する必要があります。  
下記の対応表を確認の上、該当するバージョンのコンバータを使用してください。  
[各バージョンの対応表はこちら](https://github.com/SpriteStudio/SpriteStudio6-SDK/wiki/%E3%82%B3%E3%83%B3%E3%83%90%E3%83%BC%E3%82%BF%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9#%E3%83%97%E3%83%AC%E3%82%A4%E3%83%A4%E3%83%BC%E3%81%A8%E3%81%AE%E4%BA%92%E6%8F%9B%E6%80%A7%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)  

## データ構造とクラスリファレンス
[SpriteStudio5 SDK Document](http://spritestudio.github.io/SpriteStudio5-SDK/SDK/index.html)   
ご注意：SpriteStudio 6 以降の追加情報は反映されていません。


## ブランチルール
SpriteStudioSDKにはmasterとdevelopがあり、プレイヤーを含む最新のコードはdevelopにコミットされます。  
安定版と判断した段階で、developからmasterへマージしてバージョン番号を付与しています。

## Pull Request
Pull Request は大歓迎です！  
リクエスト送信前にIssue化しておく必要はありません。  
変更内容はコミット時のコメントに記入していただければ十分です。  

## 使用しているオープンソースライブラリ

SDKでは以下のライブラリを使用しています。  
各ライブラリのライセンス等については下記リンクよりご確認ください。  

- ローダー
  - [TinyXML2](http://www.grinninglizard.com/tinyxml/)
  - [Babel](http://tricklib.com/cxx/ex/babel/)
- レンダラー
  - [OpenGL](http://www.opengl.org/)
  - [glew ( Windows )](http://glew.sourceforge.net/)
- ビューアーサンプルのGUI
  - [glfw3](http://www.glfw.org/)
  - [anttweakbar](http://anttweakbar.sourceforge.net/doc/tools:anttweakbar:download)
  - [JUCE 5](https://shop.juce.com/get-juce)

## <a name="3rdParty">SpriteStudio 5 3rdParty  
ご好意で提供していただいたプログラムを公開しています。  
ご使用の前にこちらをお読みください。[SpriteStudio 5 3rdParty](http://spritestudio3rdparty.github.io/)  

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/SpriteStudio6-SDK/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/SpriteStudio6-SDK/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SpriteStudio6-SDK/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/SpriteStudio6-SDK/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 別のプレイヤー、別のツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/SpriteStudio6-SDK/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
 - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[SpriteStudio6-SDK]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
 - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
 - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

===============================================================

株式会社ＣＲＩ・ミドルウェア  
https://www.cri-mw.co.jp/  
Copyright © CRI Middleware Co., Ltd.  

===============================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。