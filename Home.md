# Ss6ConverterVer2

## <a name="about">概要

Ss6ConverterVer2 は OPTPiX SpriteStudio 6 で製作したアニメーションデータをランタイム用の形式(ssfb2)に変換するコンバータです。  
このコンバータが出力するデータは汎用目的であり、特定のプレイヤー専用のデータを出力するものではありません。  
2021/03/26時点では SS6Player for CPP が対応しています。

### Ss6Converterとの違い

以下の変更によりデータサイズが小さくなっています。

1. 高速に補間計算が可能な線形・加速・減速補間の場合は事前計算を行わず全フレームを展開しません。 
1. ssbp 形式と比較した場合、FlatBuffers の採用により約1/2~1/4程度になります。
1. インスタンスやエフェクトのパーティクルに至るまで事前計算、展開を行わないため、インスタンスが持つパーツ数、エフェクトが発するパーティクル数が多いもの、フレーム尺が長いものほど顕著に削減されます。
1. パーツ数の多いインスタンスや、パーティクル数の多いエフェクトデータにおいては大幅に削減されます。
1. SS6Player for Unity インポータと同様の圧縮ロジック(CPE)を採用し、変化点の少ないフレームのデータが更に縮小されます。

## <a name="license">ライセンス

本プログラムのライセンスは [LISENCE](../../LICENSE) です。  
本プログラムが依存しているサードパーティライブラリのライセンスは [ThirdPartyLicenses.md](../../ThirdPartyLicenses.md) を参照してください。

## <a name="environment">動作環境

- Windows: 10 (x64)
- macOS: 現在対応していません。(2021/03/26時点)

## <a name="download">ダウンロード

[releases](https://github.com/SpriteStudio/Ss6ConverterVer2/releases) からアーカイブをダウンロードしてください。

最新版は [こちらに](https://github.com/SpriteStudio/Ss6ConverterVer2/releases/latest) になります。

## <a name="use">使用手順

コマンドプロンプトを起動し、以下の様に入力し実行します。  

```
SS6ConverterVer2_CUI -i (入力sspjファイル名) -o (出力ssfb2ファイル名)
```

#### オプション

- -i 入力ファイルパス
  入力ファイルパスを指定します（拡張子「.sspj」まで指定してください）。  
- -o 出力ファイルパス  
  出力ファイルパスを指定します（拡張子「.ssfb2」まで指定してください）。  
- -ih  
  テスト用の拡張デコードで、通常は指定しないでください（特殊用途です）。
  本指定を行うことで、パーツの優先度を親子間で継承しますが、SpriteStudio6の出力結果と異なる出力になります。  
- -s シグナル定義ファイルパス  
  シグナルの定義ファイルのパスを指定します。
  シグナルを使用している場合に、本オプションが必要になりますが、近い将来で廃止オプションとなります（シグナルのデータ化にシグナル定義ファイルが必要なくなり、指定の必要がなくなるためです）。  

## 出力ファイルについて

出力ファイルには、.sspj に登録された全ての *.ssae *.ssce *.ssee *.ssqe ファイルが変換され含まれています。  
参照イメージ(画像ファイル)は含まれませんのでプレイヤー側で利用する際に適切な場所へ配置するようにしてください。  

## <a name="compatibility">互換性

#### SpriteStudio エディタとの互換性

- v1.0: SpriteStudio Ver.6.6.0 までの機能に対応しています。

#### SpriteStudio プレイヤーとの互換性

2021/03/29時点で対応するプレイヤーは SS6Player for CPP および SS6Player for Switch のみです。  
現在 SS6Player for Web の対応を進めております。

## <a name="inquiry">お問い合わせ

### <a href="https://github.com/SpriteStudio/Ss6ConverterVer2/issues" target="_blank">まずこちらのリンクからIssuesページを開き過去に投稿されたFAQをご確認ください。</a>
<a href="https://github.com/SpriteStudio/Ss6ConverterVer2/labels/question" target="_blank">Issuesページの質問だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/Ss6ConverterVer2/labels/bug" target="_blank">Issuesページの不具合だけ表示する場合はこちら</a>  
<a href="https://github.com/SpriteStudio/Ss6ConverterVer2/labels/request" target="_blank">Issuesページの要望だけ表示する場合はこちら</a>  
同じ内容の質問があった場合、何か追加情報がある場合はコメントに書いて下さい。  

### 質問、不具合、要望を投稿する方法
- **投稿前に必ずお読みください**  
  - (重要)投稿した内容について  
投稿した内容は全て一般に公開されますので個人情報や機密情報を記載しないようにご注意ください。  
  - 質問をIssueへの書き込むにはGitHubのアカウントが必要です。  
アカウントをお持ちでない場合、[こちらのGitHubチュートリアル](https://git-scm.com/book/ja/v2/GitHub-%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%BA%96%E5%82%99%E3%81%A8%E8%A8%AD%E5%AE%9A)を参考にアカウントを作成してください。
  - 本コンバータとは異なるツールの質問は<a href="http://www.webtech.co.jp/help/ja/spritestudio/inquiries/" target="_blank">それぞれのページ</a>へ投稿してください。

- 投稿する  
Title欄に先頭にバージョン番号をvX.X.Xとつけて概要を記入し、Leave a comment に詳細を記入します。  
[Submit new issue] ボタンを押して完了です。後ほど担当者が確認しコメントいたします。  
  - <a href="https://github.com/SpriteStudio/Ss6ConverterVer2/issues/" target="_blank">こちらのリンクからIssuesページを開き</a>緑の[New Issue]ボタンを押すと投稿フォームが開きます。  
![New Issueボタン](https://raw.githubusercontent.com/wiki/SpriteStudio/SpriteStudio5-SDK/image/newissue.png)

- 再現データの添付が必要な場合  
  - ウェブテクノロジの専用メールアドレス `github-spritestudio@webtech.co.jp` に添付して送付してください。  
  - <a href="mailto:github-spritestudio@webtech.co.jp?subject=[Ss6ConverterVer2]Inquiry&body=Issue%20のURL:%0d%0a※issue投稿後のURLをコピーペーストして下さい。">クリックするとメーラーが起動します。</a>  
  - **※送信する前に宛先が上記アドレスと相違ないかご確認ください。**
  - **※重要なデータを含んでいる場合は、.zip を暗号化し、パスワードは別途お知らせください。**

========================================================

株式会社ウェブテクノロジ  
http://www.webtech.co.jp/  
Copyright(C) Web Technology Corp.  

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。