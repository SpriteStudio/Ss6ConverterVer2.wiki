> [!IMPORTANT]
> 後継の **SpriteStudio SDK** の `ssconverter-cli` と、**SSConverter GUI** へ移行してください。
>
> - コマンドライン → [`ssconverter-cli`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/cli/README.ja.md)
> - デスクトップアプリ → [SSConverter GUI](https://github.com/cri-middleware/SSConverterGUI)
>
> 出力は `.ssfb2` ではなく `.ssab` で、新しい世代の Player が読みます。変換の手順は [スタンドアロンツールで変換する](https://cri-middleware.github.io/SpriteStudio-Docs/ja/overview/convert-with-a-standalone-tool/) を参照してください。
>
> プラットフォームごとの Player とツールは [SpriteStudio Docs](https://cri-middleware.github.io/SpriteStudio-Docs/ja/) を参照してください。

# Ss6ConverterVer2

## <a name="about">概要

Ss6ConverterVer2 は OPTPiX SpriteStudio 6 で製作したアニメーションデータをランタイム用の形式(ssfb2)に変換するコンバータです。  
このコンバータが出力するデータは汎用目的であり、特定のプレイヤー専用のデータを出力するものではありません。  

### Ss6Converterとの違い

以下の変更によりデータサイズが小さくなっています。

1. 高速に補間計算が可能な線形・加速・減速補間の場合は事前計算を行わず全フレームを展開しません。 
1. ssbp 形式と比較した場合、FlatBuffers の採用により約1/2~1/4程度になります。
1. インスタンスやエフェクトのパーティクルに至るまで事前計算、展開を行わないため、インスタンスが持つパーツ数、エフェクトが発するパーティクル数が多いもの、フレーム尺が長いものほど顕著に削減されます。
1. パーツ数の多いインスタンスや、パーティクル数の多いエフェクトデータにおいては大幅に削減されます。
1. SS6Player for Unity インポータと同様の圧縮ロジック(CPE)を採用し、変化点の少ないフレームのデータが更に縮小されます。

## <a name="license">ライセンス

本プログラムのライセンスについては[LICENSE](https://github.com/SpriteStudio/Ss6ConverterVer2/blob/master/LICENSE)をご覧ください。  
本プログラムが依存しているサードパーティライブラリのライセンスについては[ThirdPartyLicenses](ThirdPartyLicenses)をご覧ください。

## <a name="environment">動作環境

- Windows: 10 (x64)
- macOS: 追って対応する予定です。(2021/03/26時点)

## <a name="download">ダウンロード

[releases](https://github.com/SpriteStudio/Ss6ConverterVer2/releases) からアーカイブ(AssetsのSource code(zip))をダウンロードしてください。

最新版は [こちら](https://github.com/SpriteStudio/Ss6ConverterVer2/releases/latest) です。

## <a name="usage">使用手順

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

## 出力ファイルについて

出力ファイルには、.sspj に登録された全ての *.ssae *.ssce *.ssee *.ssqe ファイルが変換され含まれています。  
参照イメージ(画像ファイル)は含まれませんのでプレイヤー側で利用する際に適切な場所へ配置するようにしてください。  

## <a name="compatibility">互換性

#### SpriteStudio エディタとの互換性

- v1.1.0: SpriteStudio Ver.6.6.0 までの機能に対応しています。

#### SpriteStudio プレイヤーとの互換性

- 2021/03/29：本コンバータが出力するデータに対応するプレイヤーは SS6Player for CPP および SS6Player for Switch です。現在 SS6Player for Web の対応を進めております。

## <a name="inquiry">お問い合わせ

ご質問、ご要望、不具合のご報告は [ヘルプセンター](https://www.webtech.co.jp/help/ja/spritestudio7/inquiries/ssplayer_tool/) よりお寄せください。  
再現データなどの送付が必要な場合も、上記ヘルプセンター経由でファイルを送信してください。

========================================================

株式会社ＣＲＩ・ミドルウェア    
​https://www.cri-mw.co.jp/    
Copyright © CRI Middleware Co., Ltd.

========================================================

* SpriteStudio, Web Technologyは、株式会社ウェブテクノロジの登録商標です。
* その他の商品名は各社の登録商標または商標です。