リアルタイムデータ活用を体験
# Confluent × watsonx.data ハンズオン　 

**ハンズオン・ガイド**<br>
IBM TechXchange Summit Japan 2026 Winter ハンズオンセッション 2026/12/11開催

## このハンズオンについて

Confluentとwatsonx.dataを組み合わせ、リアルタイムデータ活用の基礎から実践までを体験いただくハンズオンセッションです。ストリーミングデータをConfluentで収集・連携し、Iceberg形式で蓄積されたデータをwatsonx.dataで分析します。AI活用の前提となるデータ基盤をどのように構築するのかを、データレイクハウスとストリーミング基盤の連携を実際に動かしながら学んでいただけます。データ活用基盤の最新アーキテクチャに関心をお持ちの方におすすめの内容です。
<br>&nbsp;<br>


> [!NOTE]
> Kafka → Flink → Tableflow(Iceberg) → watsonx.data までを一通り体験するハンズオンです。<br>
> 画面は Confluent Cloud のアップデートにより多少異なる場合があります。
<br>&nbsp;<br>

---

## 全体の流れ

```
      データ発生（Orders data）
              │
              ▼
        Data Generator
              │
              ▼
       Kafka Raw Topic  [Bronze]
        │             │
        │             └──── Tableflow ─────────┐
        │                     
        ▼                                      │
      Flink  リアルタイム加工                   │
        │                                      ▼
        ▼                            watsonx.data の接続・設定
   Enriched Topic  [Silver]                   │
        │                                      ▼
        ▼                              Iceberg Table 確認
   Lightning Table                             │
   最新データをアプリで活用                     ▼
   （講師Demo中心）                    watsonx.data で SQL 確認
```

### 当日の進め方

Tableflow はテーブルに反映されるまで **約15分** かかります。
Tableflow はバックグラウンドで動くので、**Bronze トピック 2 つを作ったらすぐに両方 Tableflow を有効化し、反映を待つ間に Flink（Step 4〜5）を進めます。**

| Step | 内容 | 形式 | 層 |
|---|---|---|---|
| 0 | 招待メールから初回ログイン（[事前準備ガイド](00_environments_preparation.md)） | **事前準備** | – |
| 1 | Kafka Cluster を作る | ハンズオン | – |
| 2 | Datagen Connector で注文データを作る | ハンズオン | Bronze |
| 3 | Tableflow を有効化する（待ち時間あり） | ハンズオン | Bronze → Iceberg |
| 4 | Flink でデータを加工する | ハンズオン | Silver |
| 5 | Lightning Table を有効化 → 講師Demo | ハンズオン + **講師Demo** | Silver → アプリ / AI |
| 6 | watsonx.data に接続する | ハンズオン | Iceberg |
| 7 | Iceberg Table を確認し SQL を実行する | ハンズオン | Iceberg |

## ガイド一覧

| ファイル | 内容 | Step |
|---|---|---|
| [00_environments_preparation.md](00_environments_preparation.md) | 事前準備：招待メールから Confluent Cloud への初回ログイン（**当日までに各自で実施**） | 0 |
| [01_confluent_handson.md](01_confluent_handson.md) | Confluent ハンズオン：Kafka Cluster / Datagen / Tableflow / Flink / Lightning Table | 1〜5 |
| [02_watsonx_data_handson.md](02_watsonx_data_handson.md) | watsonx.data ハンズオン：カタログ登録 / Iceberg Table の確認と SQL | 6〜7 |

---

## 困ったときは

| 症状 | 確認ポイント |
|---|---|
| Connector が Running にならない | API Key が正しいか / Topic が選択されているか |
| Flink で Topic が見つからない | 右上の Catalog / Database が自分の Environment / Cluster になっているか |
| Temporal Join でエラー | Step 4-2 の Primary Key 設定を実行したか |
| Iceberg テーブルが見えない | Tableflow 有効化から 15 分程度経っているか |
| Connector 作成時に「Schema being registered is incompatible with an earlier schema for the subject」 | 同じ Topic 名で別テンプレート／別フォーマットの Schema が残っている。Topic と Schema（`<topic名>-value`）を削除してやり直す |
