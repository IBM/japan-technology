# Microsoft Office文書 (Excel, Word, PowerPoint) の読み書き

* Author: Akira Onishi (IBM AI Lab Japan)
* 最終更新日: 2026/12/23

* IBM Bob 2.4から搭載されたBob Desktopでも演習ができます。
* Bob Desktopには、Excel, Word, PowerPoint, PDFのプレビュー機能があるので、便利に使えます。

このハンズオンでは、Bob の `office-insights` スキル（`office_read` / `office_edit`）を使って、Excel（`.xlsx`）・Word（`.docx`）・PowerPoint（`.pptx`）を「読み取り → 新規作成 → 編集」する一連の業務フローを体験します。プログラムコードを書く必要はなく、Bob に日本語でプロンプトを入力して進めます。

[office-insights-handson.zip をダウンロード](https://github.com/IBM/japan-technology/raw/main/ibm-bob/bob-a-thon/office-insights/office-insights-handson.zip)

---

## 学べること

- **Office 文書の読み取りと編集**: `office_read` と `office_edit` を使ったデータ集計、文書作成、スライド作成の流れ。
- **一連の業務連携**: 共通シナリオに基づき、Excel の集計結果をもとに Word レポートや PowerPoint 報告スライドを作成する実践的な操作。
- **安全運用と検証**: 編集後の検証（`validate` / `outline` / `get` / `text`）と、自動バックアップ機能（`restore` / `save_backup` / `delete_backup`）による復元。

---

## 共通シナリオ

架空の飲料チェーン「ことのはドリンクスタンド」の2026年11月第1週（5営業日）の売上データを題材にします。

- **対象店舗**: 駅前店、大学通り店、港南店
- **対象商品**: そよかぜ梅ジンジャー、ぽわり柚子ソーダ、あまね焙じオーレ、ふくら黒蜜ミルクティー

---

## 演習の一覧

| 演習 | タイトル | 概要 |
|------|----------|------|
| 演習1 | 演習1: Excel編（集計・検算・誤入力修正・グラフ作成） | 売上データの読み取り、集計シートの作成、誤入力の発見・修正、縦棒グラフの作成 |
| 演習2 | 演習2: Word編（下書きの把握・見出し/表/箇条書きの追加・表記ゆれ統一・1ページに収める） | レポート下書きの把握、見出し・集計表・箇条書きの追加、表記ゆれの統一、余白調整 |
| 演習3 | 演習3: PowerPoint編（雛形の把握・スライドとグラフの追加・発表者ノート・スライド順の入れ替え） | スライド雛形の読み取り、図形とグラフの追加、発表者ノートの追加、スライド順の入替 |
| 演習4 | 演習4: 検証とバックアップ復元編（自動バックアップ・誤編集の検出・restore・save_backup・delete_backup） | 自動バックアップの確認、誤編集の検知、バックアップからの復元と確定 |

---

## 対象者・事前準備

- Bob が使える環境があること（ファイルの読み書きができる状態）。
- `office-insights` スキルが使えること（`office_read` / `office_edit` が呼び出せる状態）。
- Excel・Word・PowerPoint の基本的な用語（シート、見出し、スライドなど）を理解していること。

---

## 始め方

1. **パッケージのダウンロード**: 上記のリンクから `office-insights-handson.zip` をダウンロードして展開します。
2. **ワークスペースの起動**: 展開した `office-insights-handson` フォルダーを Bob のワークスペースとして開きます。
3. **ガイドの閲覧**: `handson/handson-guide.html` を Web ブラウザーで開きます（プロンプト例には1クリックで入力できるコピーボタンが付いています）。
4. **演習の開始**: ガイドに沿って演習1から順に進めます。作業用ファイルはあらかじめ `handson/work/` に配置済みのため、ファイルの事前コピー作業は不要です。

---

## パッケージの内容

```text
office-insights-handson/
├── README.md                       ハンズオンの概要説明（この文書）
├── AGENTS.md                       Office ファイル操作ルール
└── handson/
    ├── handson-guide.html          全ガイドを1つにまとめた HTML（最初に開くファイル）
    ├── reference/                  参考資料（office_read / office_edit の使い方マニュアル）
    ├── guide/                      手順書（Markdown 形式）
    ├── samples/                    原本（編集しない。やり直し用）
    ├── work/                       作業用ファイル（配置済み。ここを編集する）
    └── answers/                    完成見本
```

---

## 注意事項

- 教材に登場する企業名・商品名・店舗名・売上数値は**すべて架空**であり、実在の企業・商品・店舗とは一切関係ありません。
