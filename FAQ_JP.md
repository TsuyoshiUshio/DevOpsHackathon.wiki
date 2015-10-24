DevOpsハッカソン FAQ
===

1. Azure
---
### 1.1. Azure Passを使ってAzureをアクティベートするには？

こちらのガイドをご覧ください　[Visual Studio Online & Azure設定編](https://onedrive.live.com/view.aspx?cid=286f38e26945ae87&page=view&resid=286F38E26945AE87!3057&parId=286F38E26945AE87!2820&authkey=!AF94yD02BzMuf9g&app=PowerPoint)

### 1.2. New Portalとは何ですか？

Microsoft Azureは現在２つのポータルを持っています。一つ目が従来からのポータルで、二つ目はプレビューポータルです。これがNew Portalといわれているものです。
従来からのポータル [Azure Portal](https://azure.microsoft.com/)にログインして、ご自分のe-mailアドレスをクリックしてください。そうすれば、プレビューポータルへのリンクを見つけることができるでしょう。

[Resource Group](https://azure.microsoft.com/en-us/documentation/articles/resource-group-portal/)を使いたい場合はプレビューポータルに行く必要があります。

2. クライアント
---
### 2.1. Gitの使い方がわかりません

[Gitを使ってみよう](http://wp.yat-net.com/?p=3874)

[DevOps Hackathon GitHub intrduction](https://onedrive.live.com/view.aspx?cid=286f38e26945ae87&page=view&resid=286F38E26945AE87!2853&parId=286F38E26945AE87!2820&authkey=!AF94yD02BzMuf9g&app=Word)
### 2.2. Visual Studio 2015でPartsUnlimitedを動かすには何が必要ですか？

Visual Studio 2015と、Azure SDK 2.7. が必要になります。また、PartsUnlimitedのaspnet45ブランチを使う方がスムーズだと思います。

### 2.3. Azure SDK(xPlat) の使い方がわかりません

このドキュメントを参考にしてください[Azure CLIとChefを始めるためのSubscription関係まとめ](http://qiita.com/TsuyoshiUshio@github/items/27bc5e9d7e93214c01f0). このドキュメントで、必要な手順を開設しています。Chefの部分は不要ならやる必要はありません。

### 2.4. Azure SDK(xPlat)がエラーになります

 Azure SDKは、現在のバージョンでは、組織アカウント(Organization account)が必要です。現在不要になったというアナウンスもありますが現在のところ手元で試せていません。
このあたりの内容も [Azure CLIとChefを始めるためのSubscription関係まとめ](http://qiita.com/TsuyoshiUshio@github/items/27bc5e9d7e93214c01f0). This document explains about how to start Azure CLI include setting of your Subscription)
をご参照ください。

### 2.5. Visual StudioがLocalDB.を必要とするようなエラーを吐きます。何が必要でしょうか？

Local DBをインストールする必要があります。次のリンクをクリックして、LocalDB 64BIT\SqlLocalDB.msiをロードしてください。

[Microsoft® SQL Server® 2014 Express](https://www.microsoft.com/en-US/download/details.aspx?id=42299)
[Microsoft® SQL Server® 2012 Express](https://www.microsoft.com/en-us/download/details.aspx?id=29062)

Windows10でaspnet45ブランチを使っているときは2012 Expressをダウンロードしてください。その際、ENU\x64\SqlLocalDB.MSI.をダウンロードする必要があります。

2.6. PartsUnlimitedのApplication Insightを使ったテレメトリがうまく取得できません。

最初に、PartsUnlimitedのプロジェクトにApplication Insightを追加する必要があります。PartsUnlimitedWebsiteを右クリックして、Application Insightを追加する
を選びます。その後、Visual StudioはWeb.config / ApplicationInsights.configに設定を追加します。そうすれば、テレメトリデータの収集を開始します。

3. Visual Studio Online
---
### 3.1. ６人目のメンバーを追加したいのですが、Starndard Planを要求されます

Windows Azureにログインして、Visual Studio Onlineをクリックします。そして、Visual Studio Onlineにアカウントを追加します。
この手順にすると、すべてのVisual Studio OnlineのアカウントのサブスクリプションはWindows Azureのサブスクリプションと同じになるので、Azure Passの無料枠で対応できるようになります。

### 3.2. User/Projectにメンバーを追加してもメンバーがプロジェクトを参照できません。

VSOの画面にあるRecent projects & teamsのBrowseを選択していくと自身が所属しているプロジェクトが表示されますので追加的なボタンを押します。

### 3.2. Ubuntuでのビルドがうまく動きません

このドキュメントを参照しましょう。
[HOL - Parts Unlimited MRP App Continuous Integration with Visual Studio Online Build](https://github.com/Microsoft/PartsUnlimitedMRP/blob/master/docs/HOL_Continuous-Integration-with-Visual-Studio-Online-Build/HOL_Continuous-Integration-with-Visual-Studio-Online-Build.md)

もしくは、次のようなポイントを確認してみましょう。

* UbuntuのBuildサーバを作りましたか？
* UbuntuのBuildサーバ状でVSO Agentを動かしましたか？
* VSO > Build Definitions > Edit > General > Default queue の設定がちゃんとUbuntuのサーバを指していますか？
* Control panel > Agent pools を見てください。それがちゃんと緑色になっていますか？
* Agent Poolの名前がVSO >Build Definitions > Edit > General > Default queueと同じになっていますか？
* VSO > Build Definitions > Edit > Variables が設定されていますか？次のドキュメントを参照しましょう。[HOL - Parts Unlimited MRP App Continuous Integration with Visual Studio Online Build](https://github.com/Microsoft/PartsUnlimitedMRP/blob/master/docs/HOL_Continuous-Integration-with-Visual-Studio-Online-Build/HOL_Continuous-Integration-with-Visual-Studio-Online-Build.md)

4. Buildサーバ
---
### 4.1. `node agent/vsoagent`コマンドをバックエンドで動かせませんか?

残念ながら現状はできません。サービスエージェントと、DockerでのVSO Agentサポートを対応中です。[GitHub: Microsoft/vso-agent](https://github.com/Microsoft/vso-agent)

5. Productionサーバ
---