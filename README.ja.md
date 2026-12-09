# 複数チャネルのメディア展開

<!-- product-guide:20261209:start -->

## このワークフローを選ぶ理由

### `multi-channel-media-distribution`

キャンペーン編集者向け。同文の転載に加え、承認済み要件からチャネル別原稿、審査待ち、実際の公開状態を管理します。

**事例の結果と制約.** 匿名化したアウトドア用品の過去例：約18秒の候補素材とチャネル別編集。過去のアカウント確認は3チャネルのみで、7チャネル公開の証明ではありません。操作には各平台の許可が必要です。

[正式な Skill 入口](https://github.com/PDBen-Auto/multi-channel-media-distribution-skill/blob/main/SKILL.md) · [英語の事例](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/en.html) · [中国語の事例](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/zh-CN.html)

<!-- product-guide:20261209:end -->


[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

ユーザーが明示した言語で出力し、指定がなければ依頼文の言語に従います。コマンド、スキル ID、JSON キー、列挙値、単位、引用原文は保持します。翻訳と原文を分け、言語から国・通貨・法域を推定しません。詳細仕様の該当資料を読み、既存の検証と権限確認を適用します。

## 導入と利用

リポジトリを取得し、下記のスキルディレクトリを既存の references、scripts、assets などと一緒にホストのスキル用ディレクトリへコピーします。名前と SKILL.md は変更しません。説明言語を変えるだけなら再導入は不要です。導入用コマンドの掲載は、導入済みや有効化済みを意味しません。

```sh
git clone https://github.com/PDBen-Auto/multi-channel-media-distribution-skill.git
```

## 複数チャネルのメディア展開

`multi-channel-media-distribution`

検証済み企画から Facebook、Reddit、TikTok、YouTube、X、Instagram、LinkedIn 向けに展開し、指定されたチャネルだけを使います。

スキルディレクトリ: `.`

**実装の根拠と依存関係**

Agent、根拠、利用権のある素材、保存権限。補助ツールは Python 3.10+。動画ツール・FFmpeg・最新規則は必要時。公開操作には確認済みアカウント、接続、明示許可が必要です。

**入力**

対象者・目標・言語・CTA・順序付き企画、素材権利、チャネル別編集/提出権限、投稿先・公開範囲・規則・既存台帳。外部書込なしが既定です。

**出力**

input/work/output に共通根拠・実素材、媒体別原稿、レビュー/引継ぎ、実行台帳、移動可能な Markdown と単一 HTML レポート。

[実行手順 · 制約と停止条件 · 依頼例](references/i18n/ja.md)

> 次のスキルを使用してください： `$multi-channel-media-distribution` — 検証済み商品から七媒体の英語パッケージを作り、編集画面を順次準備して最終提出をユーザーに残します。日本語で回答し、根拠、不明点、操作権限を維持してください。

## 言語対応と検証

本書は目的、前提、入出力、手順、例、制約をまとめた日本語運用ガイドです。全参考資料の逐語訳ではありません。詳細技術資料、過去事例、スクリプトのエラー、サンプル画面、画像は原言語のままです。必要に応じて日本語で説明できます。構造・リンク・重要制約を確認していますが、各言語の母語話者による校閲は未実施です。

納品前に入力、根拠、欠損、出力ファイルと元の完了条件を照合します。未実行の工程は未検証とし、終了コードの成功を業務上の検証成功と混同しません。
