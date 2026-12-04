# 🖥️ SSConverter GUI

SSConverter GUI は、SpriteStudio のプロジェクトファイル (`.sspj`) を、Player が読み込むバイナリ（アニメーションの `.ssab` とシーケンスの `.ssqb`）に変換するための、クロスプラットフォーム対応の**デスクトップアプリケーション**です。コマンドラインの知識がなくても使えます。

## ✨ 主な機能

- **どの Player とも同じ変換。** SDK の `ssconverter`（`ssconverter-cli` や各 Player のインポーターと同じ変換）にウィンドウを付けたものなので、書き出した `.ssab` と `.ssqb` はどの公式 Player でも読み込めます（[これが何であるか](limitations.md#これが何であるか)）。
- **ファイルでもフォルダでも、ドラッグ＆ドロップで。** `.sspj` を 1 つ、またはフォルダごとドロップすれば、その下のプロジェクトを 1 回でまとめて変換します。コマンドラインは要りません。失敗したプロジェクトはフルパスとコンバーターの理由つきで一覧され、残りの変換は無駄になりません（[一括変換](usage.md#一括変換)）。
- **出力先と画像・サウンドの持ち方を選べる。** embedded（1 つのファイルにまとめる）か reference（差し替えやパック間の共有ができるよう横に残す）かを選び、`.sspj` の隣の `<名前>/`（embedded では `<名前>_emb/`）または任意の出力先フォルダ（次のプロジェクトにも引き継がれます）に書き出せます（[出力先](usage.md#出力先)）。
- **進み具合が見えて、止められる。** プロジェクトを数えるバーの下にコンバーターのログが流れ、**「Stop / Cancel」** は実行中のファイルで止めて、終わった分を残します。**「Copy」** は結果（失敗・警告・バージョン）をクリップボードに入れるので、不具合の報告や AI アシスタントにそのまま貼れます（[実行が終わったら](usage.md#実行が終わったら)、[止めるとき](usage.md#止めるとき)）。
- **履歴からやり直せる。** プロジェクトやフォルダごとに最後に実行したときの設定が残るので、プロジェクトを直したあとの再変換で何も選び直さずに済みます（[変換履歴](usage.md#変換履歴)）。

> [!TIP] SpriteStudio のデータが手元に無くても始められます
>
> [公式のサンプルデータ](https://www.webtech.co.jp/help/ja/spritestudio7/download/sample/)がそのまま使えます。キャラクターなら [Ringo](https://www.webtech.co.jp/help/ja/spritestudio7/download/sample/#ringo) が手頃です。自分のアニメーションを作るには SpriteStudio 本体を使います（[製品サイト](https://www.webtech.co.jp/spritestudio/)）。

## どのコンバーターを使うか

どれも SDK の `ssconverter` を使っており、書き出す `.ssab` と `.ssqb` は同じです。作業スタイルに合わせて選んでください。

| ツール | こんなときに |
|---|---|
| **SSConverter GUI**（本アプリ） | ドラッグ＆ドロップやフォルダ単位の一括変換を、コマンドラインなしで行いたいとき。 |
| [`ssconverter-cli`](https://github.com/cri-middleware/SpriteStudio-SDK/blob/HEAD/cli/README.ja.md) | 変換をスクリプト化したり、CI で実行したいとき。 |
| [`ssconverter-web`](https://cri-middleware.github.io/SSPlayerForWeb/ssconverter/) | インストール不要で、ブラウザから単発の変換を行いたいとき。 |

## 次のステップ

- [インストール](install.md) — アプリケーションのダウンロードと起動。
- [使い方](usage.md) — 最初の `.sspj` ファイルを変換する。
- [プラットフォームの選び方](https://cri-middleware.github.io/SpriteStudio-Docs/ja/overview/choose-your-platform/) — 出力をどこに置くかは、お使いの Player のクイックスタートにあります。
- [制約と適用範囲](limitations.md) — 何を変換し、何を Player に委ねているか。
- [開発者向け](development.md) — ソースコードからビルドする。

## 関連リンク

- [SpriteStudio Docs](https://cri-middleware.github.io/SpriteStudio-Docs/ja/) — SDK と公式 Player のドキュメントポータル。SpriteStudio の用語は [用語集](https://cri-middleware.github.io/SpriteStudio-Docs/ja/sdk/glossary/#-制作---spritestudio-側) に、このドキュメントを AI アシスタントに渡す方法は [アシスタントに渡すドキュメント](https://cri-middleware.github.io/SpriteStudio-Docs/ja/ai/docs/) にあります。
- [SpriteStudio-SDK](https://github.com/cri-middleware/SpriteStudio-SDK) — 本アプリケーションが利用する `ssconverter` クレートを提供する SDK 本体。
