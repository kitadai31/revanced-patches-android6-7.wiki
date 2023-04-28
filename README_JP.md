<p align="center"><a href="https://github.com/kitadai31/revanced-patches-android6-7#readme">English</a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>日　本　語</b></p>

(Android6.0でクラッシュする不具合は2.160.3で修正されました。)

---

# YouTube ReVanced for Android 6.0-7.1
Android 6.0～7.1ユーザー向けの、YouTube 17.34.36用の非公式のYouTube ReVancedです。  
inotia00氏の ReVanced Extended の [v2.160.1](https://github.com/inotia00/revanced-patches/releases/tag/v2.160.1) に基づいています。

## 概要
Android6～7で使える最後のYouTubeアプリは**17.34.36**ですが、最新のReVancedやReVanced Extendedは17.34.36に対応していません。  
しかし、Extendedの**2.160.1**までは、正式にサポートされていたわけではないものの、大部分のパッチが機能していました。

そこで私は、YouTube 17.34.36のためにRVXの2.160.1をフォークし、非公式の別の(Yet another)パッチを公開しました。  
2.160.1の一部の問題を修正し、新しいバージョンから一部の機能(protobuf-spoofなど)をバックポートしています。

さらに、私はReVanced ManagerをAndroid7.xで動作させることに成功しました。(Android6.0は無理です)  
そのため、Android7でもTermux要らずで普通のReVancedと同じくらい簡単にビルドできます！  
https://github.com/kitadai31/revanced-manager-android6-7  
(Android6.0の方は他の方法でビルドできます。)

> ただし、安定性や性能の問題から、他に新しい端末を持っている方はそちらでパッチをした方がいいかもしれません。
>
> 一応この「revanced-patches-android6-7」については私のメインスマホである 富士通 arrowsM04（Snapdragon410、RAM2GB、Android7.1.1）で正常にパッチが完走することを確認していますが、推奨パッチで完走までに**45分**かかります。
>
> もしくはRevancifyもおすすめです。Revancifyなら10分で終わりました。

## ビルド方法
[documantationのページ](https://github.com/kitadai31/revanced-patches/wiki/How-to-build)を参照ください。(英語だけどGoogle翻訳で読めます)

他にも情報が[documantation](https://github.com/kitadai31/revanced-patches-android6-7/wiki)にあります。

<!--
## 特長
### ビルドが簡単
inotia公式の2.160.1を17.34.36にパッチするとなると、ReVanced ManagerやReVanced Builderにはパッチの「特定のバージョン」を選択してパッチする機能が存在しないので、難易度が高いrevanced-cliを使うしかありません。

一方で、このパッチは独立したGitHubリポジトリに公開されているため、ReVanced ManagerやReVanced Builderでもパッチソースを変更すれば使用できるというメリットがあります。

<img src="https://user-images.githubusercontent.com/90122968/230283820-dd55a454-6267-43dc-a6c0-eb1b6f5f4e15.png" width="240"><br>


【英語】
Because I released this on the GitHub repository, which means that you can use ReVanced Manager to build YT ReVanced for Android 6.0-7.1!  
(but it requires other Android 8.0+ device)

<img src="https://user-images.githubusercontent.com/90122968/226170799-f265a265-6ddf-4143-b27c-7dcec45f26bf.png" width="240">

This is not able in the original RVX patches, as ReVanced Manager cannot select versions of patches/integrations.




さらに、私はReVanced ManagerをAndroid6.0～7.1で動作させることにも成功しました。  
そのため、Termux要らずで古いAndroid **「単体」** でReVancedをビルドできます！  
https://github.com/kitadai31/revanced-manager-android6-7

> ただし、安定性や性能の問題から、他に新しい端末を持っている方はそちらでパッチをした方がいいかもしれません。
>
> 一応この「revanced-patches-android6-7」については私のメインスマホである 富士通 arrowsM04（Snapdragon410、RAM2GB、Android7.1.1）で正常にパッチが完走することを確認していますが、推奨パッチで完走までに**45分**かかります。
-->

## 🧩 パッチ一覧

### [📦 `com.google.android.youtube`](https://play.google.com/store/apps/details?id=com.google.android.youtube)
(英語版にあるので省略)

## Todo
2.160.1ベースをやめて最新版のRVXをベースに作り直したい。 (メンテナンス性の向上🔧、更新された翻訳🌍、様々な新機能の反映✨のために)

## 後継ソフト求む
恥ずかしながら、私はリバースエンジニアリングにあまり詳しくありません。それどころか、プログラミングすらあまり詳しくありません。すべての変更は単なるコピペに過ぎません。  
そのため、私の力では新しいパッチを自力で作成することができません。

もし私の他にYouTube17.34.36用にReVancedパッチを作成して公開しようと思っている人がいる場合は、遠慮しないで公開してください！  
もしこれの他にもっと優秀なYouTube17.34.36用のReVancedパッチが登場したら、私はすぐにこれの公開をやめ、それに誘導させていただきます。

## クレジット
[@inotia00](https://github.com/inotia00)  
[@revanced](https://github.com/revanced)