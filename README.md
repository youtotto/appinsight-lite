# AppInsight Lite

## [v1.3.4 のダウンロード](https://github.com/youtotto/appinsight-lite/releases/tag/v1.3.4)

初回設定ガイドを追加しました。フィールドの検索や絞り込み、メモの設定を案内します。周りの設定を見ながら、枠で示された項目を操作できます。途中で閉じた場合も、設定画面の「設定ガイドを表示」から手順1に戻れます。

**このフィールド、どこで使っている？ アプリの設定とJavaScriptから確認できます。**

1つのkintoneアプリのフィールドを、プラグイン設定画面で点検する無料ツールです。項目を探し、使用箇所や参照候補を確認して、メモやCSVで残せます。レコードの値は変更しません。

[無料で入手する](https://github.com/youtotto/appinsight-lite/releases/latest) · [機能の早見表](#features) · [実機で見る使い方](#example) · [導入する](#install)

公開版：**1.3.4** ／ 無料・MIT License ／ PC版kintone向け

## 実機で見る使い方

<a id="example"></a>

![AppInsight Liteの設定画面。sample_ownerを検索し、PC用とモバイル用JavaScriptの参照候補・行番号・抜粋を表示しています。](docs/images/js-candidates.png)

*検証用JavaScriptを使った実機画面（2026年10月15日、1.3.0開発時に撮影）。1.3.2とはヘッダーの説明表示が異なります。画像をクリックすると拡大できます。*

この例では「担当」のコード `sample_owner` で絞り込み、PC用・モバイル用それぞれのファイル名、行・列、コードの抜粋を確認しています。取得できた範囲や解析できない指定も、画面上部に表示します。

画像の適用範囲は `NONE` です。登録されたファイルを解析した例であり、候補が見つかったことは、そのコードが実行されている証明ではありません。

<a id="features"></a>

## 機能の早見表

以下の機能はすべて無料です。AI接続やライセンス登録は不要です。

| やりたいこと | できること | 確認のポイント |
|---|---|---|
| フィールドを一覧で見る | 名前・コード・種類・必須・重複禁止・初期値をフォーム順に表示 | テーブル内の項目やシステムフィールドも確認 |
| 設定での使用箇所を調べる | 計算式・一覧・通知・プロセス・グラフ・アクセス権などの使用箇所を表示 | 種類と設定名のバッジで確認 |
| JavaScriptの参照候補を調べる | 公開済み設定のアップロードJSから、ファイル・行・列・抜粋・理由を表示 | PC用・モバイル用を対象に解析。コードは実行しない |
| 必要な項目だけ探す | 名前・コード、使用箇所の有無、型・配置で絞り込み | 「未検出」は未使用の断定ではない |
| 点検メモを残す | フィールドごとのメモをプラグイン設定に保存 | レコードには保存しない |
| 結果を共有する | 表示中のフィールド／使用箇所を2種類のCSVで出力 | 取得範囲と時刻も記録 |
| 詳細画面でコードを確認する | フィールドラベルの横にコードを表示するオプション | APIで要素を取得できる項目のみ対象 |

[検出する設定とJavaScript解析の詳しい範囲](docs/features.md)

<a id="install"></a>

## 導入は3ステップ

1. [最新Release](https://github.com/youtotto/appinsight-lite/releases/latest)の「Assets」から **`appinsight-lite-1.3.4-free-bundle.zip`** をダウンロードし、展開します。
2. kintoneシステム管理 →「プラグイン」→「読み込む」で、中の **`appinsight-lite-1.3.4-free-plugin.zip`** をZIPのまま読み込み、対象アプリに追加します。**bundleを直接読み込まないでください。**
3. アプリの設定 →「プラグイン」→「AppInsight Lite」の設定を開くと、フィールド一覧と使用箇所が表示されます。

メモを残す場合は設定を保存します。詳細画面のコード表示を使う場合はオプションをオンにして保存し、アプリを更新します。アプリ更新前に、他の未反映変更も確認してください。

| 配布ファイル | 用途 |
|---|---|
| [appinsight-lite-1.3.4-free-bundle.zip](https://github.com/youtotto/appinsight-lite/releases/download/v1.3.4/appinsight-lite-1.3.4-free-bundle.zip) | プラグインと説明書をまとめたZIP。初めての方におすすめ |
| [appinsight-lite-1.3.4-free-plugin.zip](https://github.com/youtotto/appinsight-lite/releases/download/v1.3.4/appinsight-lite-1.3.4-free-plugin.zip) | kintoneへ直接読み込むプラグイン。bundle内と同じファイル |
| [SHA256SUMS.txt](https://github.com/youtotto/appinsight-lite/releases/download/v1.3.4/SHA256SUMS.txt) | 上記ZIPのSHA-256一覧 |

## 使う前に知っておきたいこと

- **「未検出」でも、削除して安全とは限りません。** 他アプリからの参照、外部連携、プラグイン内部、URL指定・動的読込のJS、CSS、カスタムビューのHTMLなどは対象外です。
- **取得失敗や解析できない範囲を確認してください。** 権限不足・構文エラー・上限超過などは画面に表示します。JavaScriptの候補は実行時の使用を断定しません。
- **解析は公開済み設定を使います。** フォームに未反映変更がある場合は、反映後に設定画面を開き直してください。
- **設定画面を使うにはアプリの管理権限が必要です。** kintone PC版・ゲストスペースのアプリに対応しています。モバイル画面は非対応です。モバイル用JSの解析はPCの設定画面から行えます。

## AppInsightシリーズでの役割

| 製品 | 主な用途 |
|---|---|
| **AppInsight Lite（このツール）** | 1アプリ内の設定・アップロードJSを手早く点検 |
| [AppInsight for kintone](https://www.nestrec.com/appinsight) | 他アプリとのつながりも含めて調べ、必要な情報をパーツで配置 |

## 詳しく調べる

- [機能・検出対象・制限](docs/features.md)
- [更新履歴](docs/features.md#history)
- [ダウンロード](https://github.com/youtotto/appinsight-lite/releases/latest)
- [問い合わせ・不具合報告](https://github.com/youtotto/appinsight-lite/issues) — 版、操作、期待結果と実際の結果をお知らせください。認証情報・テナント名・個人情報・業務データは載せないでください。

## ライセンス

[MIT License](LICENSE)。商用利用・改変・再配布が可能です。Cybozuのプラグイン用スタイルシートとAcornも、それぞれMIT Licenseに従って同梱しています。

開発： [Nest Rec](https://www.nestrec.com/)
