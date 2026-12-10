# HYBRIZ UDhゴシック / HYBRIZ UDh Gothic

BIZ UDゴシックとBIZ UDPゴシックのOFL版を元にした非公式の派生フォントです．日本語と英数字が混在する技術文書や資料での利用を想定しています．

## 開発背景

BIZ UDゴシックは文字幅が一定で，日本語の字間や文字位置を揃えやすい書体です．一方，半角英数字は全角文字の1/2幅に収まる設計のため，文字によっては横方向に詰まった印象になる場合があります．

BIZ UDPゴシックは文字ごとに送り幅が調整されており，英数字などを自然な間隔で組むことができます．一方，括弧や数字など，一部の文字では全角と半角の形状や幅が近く，見た目から区別しにくい場合があります．また，文書を別の環境で開いた際にフォントが代替されると，全角・半角の幅の違いによって文字位置や改行位置が変化する場合があります．

日本語と英数字が混在する技術文書やプレゼンテーション資料では，全角文字の幅を一定に保ちながら，半角英数字・記号には文字ごとに適した幅を用いたい場合があります．従来の2書体を使い分けることで実現できますが，文字種に応じてフォントを切り替える必要があります．

HYBRIZ UDhゴシックは，両書体の特徴を一つのフォントにまとめることで，フォントの切り替えを必要とせず，日本語の文字位置の揃いやすさと英数字の自然な文字間隔を両立することを目的としています．全角文字の幅を一定に保つことで，半角文字との視覚的な区別や，全角等幅の代替フォントに切り替わった際の日本語部分の文字位置の維持を図っています．また，半角スペースを全角文字の1/2幅とすることで，空白の幅を揃えやすくしています．ただし，代替フォントの半角文字幅などによっては，レイアウトが変化することがあります．

帳票 UDhゴシックでは，さらに半角数字の送り幅を統一しています．数字列の桁位置を揃えやすくし，表や帳票，数値データの表示に適した仕様としています．

| 書体 | 全角文字 | 半角英数字 | 半角数字の送り幅 |
| --- | --- | --- | --- |
| BIZ UDゴシック | 等幅 | 等幅 | 等幅 |
| BIZ UDPゴシック | プロポーショナル | プロポーショナル | 1のみ異なる |
| HYBRIZ UDhゴシック | 等幅 | プロポーショナル | 1のみ異なる |
| 帳票 UDhゴシック | 等幅 | プロポーショナル | 等幅 |

## 特徴

- 全角文字：等幅
- 半角英数字・記号：プロポーショナル
- 半角スペース：全角幅の1/2
- 帳票 UDhゴシック（FORM UDhGothic）：半角数字0–9の送り幅を統一
- Regular / Bold の2ウェイト

## インストール

必要なTTFファイルをダウンロードし，OSのフォントインストール機能でインストールしてください．

## English

An unofficial hybrid derivative of the OFL versions of BIZ UDGothic and BIZ UDPGothic. Full-width characters retain fixed widths, half-width Latin characters and symbols use proportional widths, and the space is half an em. The FORM UDhGothic variant has tabular digits.

Fixed-width BIZ UDGothic can make some Latin characters appear narrow, while BIZ UDPGothic can make some full-width and half-width characters difficult to distinguish visually. Font substitution may also change document layout. The hybrid design combines consistent full-width character spacing with proportional Latin typography without switching between font families. It can reduce layout changes in the full-width portions when a fixed-width fallback is used, but does not guarantee identical layout. The FORM variant additionally supports digit alignment in tables and numerical data.

## License and attribution

Original project: [BIZ UD Gothic](https://github.com/googlefonts/morisawa-biz-ud-gothic).

帳票版の数字の等幅化は，jz5氏による[帳票 UDPゴシック（FORM UDPGothic）](https://github.com/jz5/FORM-UDPGothic)を参考にしています．

The tabular-digit variant was inspired by [FORM UDPGothic by jz5](https://github.com/jz5/FORM-UDPGothic).

Copyright 2022 The BIZ UDGothic Project Authors. Licensed under the SIL Open Font License 1.1; see [OFL.txt](OFL.txt).

BIZ UDGothic is a trademark of Morisawa Inc. This independent derivative is not affiliated with or endorsed by Morisawa Inc., Google, or jz5.

Initial public version: 1.000.
