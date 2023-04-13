<p align="center"><a href="https://github.com/kitadai31/revanced-manager-android6-7#readme">English</a>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<b>日 本 語</b></p>

# YouTube ReVanced for Android 6.0-7.1
YouTube 17.34.36向けの非公式のReVanced Extendedです。  
inotia00氏の ReVanced Extended の [v2.160.1](https://github.com/inotia00/revanced-patches/releases/tag/v2.160.1) に基づいています。

## About
Android6～7で使える最後のYouTubeのバージョンは**17.34.36**ですが、最新のReVancedやReVanced Extendedは17.34.36に対応していません。  
しかし、Extendedの2.160.1までは、正式にサポートされていたわけではないものの、大部分のパッチが機能していました。

そこで私は、YouTube 17.34.36のためにRVXの2.160.1をフォークし、一部の問題を修正し、また、新しいバージョンのパッチから一部の機能をバックポートしました。

また、RVX公式の2.160.1をパッチしようとする場合、ReVanced ManagerやReVanced Builderではパッチの "特定のバージョン" を選択してパッチすることができないので、revanced-cli(高難易度)を使うしかありません。  
一方で、このパッチは独立したGitHubリポジトリに公開されているため、ReVanced ManagerやReVanced Builderでもパッチソースを変更すれば使用できるというメリットもあります。

<img src="https://user-images.githubusercontent.com/90122968/230283820-dd55a454-6267-43dc-a6c0-eb1b6f5f4e15.png" width="240"><br>

さらに、ReVanced ManagerをAndroid6.0～7.1で動かすことにも成功しました。  
そのため、Termuxを使いたくない人でも**古い泥単体**でReVancedをビルドできます。  
https://github.com/kitadai31/revanced-manager-android6-7

(ただし安定性や性能の問題から、他に新しい端末を持っている方はそちらでAPKにパッチすることをお勧めします。  
もし古い泥単体でやりたい場合でも、ReVanced BuilderやRevancifyが分かる方はそちらを使った方が安定すると思います。  
この「revanced-patches-android6-7」については私のメインスマホである富士通 arrows M04（Snapdragon 410、RAM 2GB）で正常にパッチが完走することを確認していますが、推奨パッチで完走までに45分かかります。)

## ビルド方法
[documantationのページ](https://github.com/kitadai31/revanced-patches/wiki/How-to-build)を参照ください。

他の情報も全部[documantation](https://github.com/kitadai31/revanced-patches-android6-7/wiki)にあります。

## 🧩 パッチ一覧

### [📦 `com.google.android.youtube`](https://play.google.com/store/apps/details?id=com.google.android.youtube)
(省略)

## Todo
2.160.1ベースをやめて最新版のRVXをベースに作り直したい。 (メンテナンス性の向上🔧、更新された翻訳🌍、様々な新機能の反映✨のために)

## 後継ソフト歓迎
恥ずかしながら、私はリバースエンジニアリングにあまり詳しくありません。それどころかプログラミングすらあまり詳しくありません。すべての変更はただのコピペです。(でもsmaliは少しわかりますが :D)

そのため、私の力では新しいパッチを自力で作成することができません。
もし、YouTube17.34.36用のReVanced Patchesでもっと優秀な後継プロジェクトが登場したら、私はすぐにやめるつもりです。なのでできる人は遠慮せず作ってください。

## クレジット
[@inotia00](https://github.com/inotia00)  
[@revanced](https://github.com/revanced)