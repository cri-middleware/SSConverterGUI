# ⚠️ 制約と適用範囲

このアプリが何をして、何をしないか。

## これが何であるか

SSConverter GUI は **SDK の `ssconverter` に窓を付けたもの**です。各 Player が走らせているのと同じ変換、`ssconverter-cli` が走らせているのと同じ変換を行います。SpriteStudio のプロジェクトを読んで、Player が読み込むバイナリを書き出します。再生はしませんし、書き出したものがこのツール固有ということもありません。**ここでの変換結果、`ssconverter-cli` の結果、Player 自身のインポーターの結果は同じバイト列です。**

これは何かがおかしいときに効いてきます。**ここで変換できたアニメーションが Player で正しく描かれない場合、原因はこのアプリではありません。** Player 自身のインポーターでも同じファイルが書き出されます。各 Player が描けるもの・描けないものはその Player の制限事項ページに、どの Player もまだ描かないものは[共通の制限事項](https://cri-middleware.github.io/SpriteStudio-Docs/ja/sdk/limitations/)にあります。どちらにも無い場合は、**Copy** でクリップボードに入れた結果を添えて [Issue](https://github.com/cri-middleware/SSConverterGUI/issues) を立て、変換の問題であることを書いてください。

## 入力

| | |
|---|---|
| プロジェクトの版 | **SpriteStudio 7.6 以上**に対応します。`.ssab` / `.ssqb` の形式がその版に対して定義されています。 |
| 読み込むもの | `.sspj` と、そこから参照されるすべてのファイル（`.ssae` や `.ssce` から画像・サウンドまで）。指定するのは `.sspj` だけで、残りはそこから辿ります。 |
| 書き出すもの | アニメーションの **`.ssab`**、シーケンスの **`.ssqb`**。1 つの `.sspj` からアニメパックごとに `.ssab` が出ます。 |

**Embedded Assets** は画像とサウンドをバイナリに焼き込みます（既定は隣に置く）。embedded は 1 ファイルで完結し、reference は画像とサウンドを差し替えたり複数パックで共有したりできます。reference はどの Player も読めますが、embedded を読めない Player もあります（[reference と embedded](https://cri-middleware.github.io/SpriteStudio-Docs/ja/overview/conversion/#reference-and-embedded)）。

## 画像とサウンドはプロジェクトのフォルダの中に置く

コンバーターは、プロジェクトの画像とサウンドを `.sspj` のあるフォルダかその下からしか読みません。次のどれかに当たると、そのプロジェクトは失敗します。

- ファイルが見つからない
- そのフォルダの外にある（`../shared/hero.png` など）
- 絶対パスで指定されている

結果にはそのファイルと理由が出ます。一括変換なら、ほかのプロジェクトはそのまま変換されます。

## 対応プラットフォーム

**macOS と Windows のみ。** Linux ビルドはありません。変換自体は SDK が動く環境ならどこでも動くので、Linux では [`ssconverter-cli`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/cli/README.ja.md) をお使いください（窓が無いだけで同じ変換です）。

Windows の実行ファイルは**未署名**のため、初回起動時に SmartScreen の警告が出ます。表示と進め方は[インストール手順](install.md)にあります。

## 一括変換には打ち切りの上限があります

フォルダを投げ込むと `.sspj` を探して走査しますが、この走査には上限があります。**50 万エントリまたは 30 秒**の、先に来たほうです。ここに達するほど大きいフォルダ（ドライブ全体、ホームディレクトリなど）は、たいていフォルダの選び方が広すぎます。

達したときに黙って失敗することはありません。**そこまでに見つかったものを変換したうえで**、上限と件数を明示して知らせます。

> Directory scan stopped at its limit (30 seconds) after 214908 entries; converting the 12 .sspj
> file(s) found so far. Choose a more specific folder to reach the rest.

**この警告は進捗表示ではなく結果として読んでください。** 一覧が不完全なので、あるはずのプロジェクトに単に到達していない可能性があります。フォルダを絞り直して再実行してください。

深さの上限は無いので、階層が深いだけで走査が止まることはありません。

ただし、走査は次のフォルダを何も知らせずに飛ばします。

- 権限が無いなどで読めないフォルダと、その中身
- フォルダの中にマウントされたドライブ、共有フォルダ、ディスクイメージ。走査は選んだフォルダがあるボリュームの中だけを辿ります（`ssconverter-cli` はその先にも入ります）
- 名前が `.git` で始まるフォルダ（`ssconverter-cli` も同じく飛ばします）
- フォルダへのシンボリックリンク（この走査も `ssconverter-cli` もリンクをたどりません）

警告の出なかった一括変換で、あるはずのプロジェクトが抜けている場合は、たいていこのどれかの下にあります。

## 対応範囲外

- **再生・プレビュー。** 変換するだけで、描画はしません。動きを見るには Player か[ブラウザデモ](https://cri-middleware.github.io/SpriteStudio-Docs/ja/overview/try-it/)を使ってください。
- **編集。** `.sspj` を書き換えることはありません。それは SpriteStudio の仕事です。
- **逆変換。** `.ssab` は再生用の形式で、`.sspj` へ戻す経路はありません。
- **フォルダの監視。** 変換は指示したときに走ります。SpriteStudio でプロジェクトを直したあとは、[変換履歴](usage.md#変換履歴)のその件から、同じ設定のままワンクリックで再変換できます。
- **CI。** [`ssconverter-cli`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/cli/README.ja.md) をお使いください。パイプラインに GUI は形が合いませんし、出力は同一です。
