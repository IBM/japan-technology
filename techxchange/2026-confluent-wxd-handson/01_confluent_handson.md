# TechXchange Confluent Hands-on ｜ Confluent ハンズオン

[← 目次に戻る](README.md) ｜ [← 前へ: 事前準備（Step 0）](00_environments_preparation.md) ｜ [次へ: watsonx.data ハンズオン（Step 6〜7） →](02_watsonx_data_handson.md)

---

## Confluent Cloud へのログイン

1. ブラウザで Confluent Cloud のログイン画面を開く

   👉 https://confluent.cloud/login

2. 招待されたメールアドレスを入力して【Next】を選択
3. 事前準備（Step 0）で設定したパスワードを入力してログイン

   ![](images/step0-login-03.png)

4. Organization が **TXC** になっていることを確認する

   > ⚠️ 別の Organization が表示されている場合は、[事前準備 0-5](00_environments_preparation.md#0-5-organization-を-txc-に切り替える既存アカウントの方のみ) の手順で **TXC** に切り替えてください。

✅ チェック: 「Welcome to Confluent Cloud, ＜名前＞」の Home 画面が表示される

---

## Step 1. Kafka Cluster の作成

1. Home 画面の左メニュー「Environment」の【∨】（プルダウン）を選択

   ![](images/step1-cluster-00.png)

2. プルダウンの下にある【See all environments】を選択

   ![](images/step1-cluster-01.png)

3. Environment 一覧から、自分に割り当てられた Environmentを選ぶ 

   > ⚠️ **Box Note に書いてあるご自身の番号のものを選んでください。** 
   操作できない場合は、他の方のEnvironmentにアクセスしている可能性がありますので、BoxNoteに記載されている番号を再度ご確認ください。

   ![](images/step1-cluster-02.png)

4. Environment の Overview で【Clusters】を選択

   ![](images/step1-cluster-03.png)

5. 「Add your first Confluent Cloud cluster」の【+ Add new cluster】を選択

   ![](images/step1-cluster-04.png)

6. Cluster type で **Basic** を選ぶ（Cluster name はデフォルトの `cluster_0` のままで OK）

   ![](images/step1-cluster-05.png)

   > 💡 **Cluster type の違い（参考）**
   > 本日はWorkshop用なので **Basic** を使いますが、実際の利用では用途や要件に合わせて選びます。
   >
   > | Cluster type | 主な用途・特徴 |
   > |---|---|
   > | **Basic** | 開発・検証や、基本的なユースケース向け（本日使用） |
   > | **Standard** | パブリックネットワークで接続する本番ワークロード向け |
   > | **Enterprise** | プライベートネットワークが必要な本番ワークロード向け |
   > | **Dedicated** | 専有キャパシティで、高スループットやプライベートネットワークが必要なワークロード向け |
   > | **Freight** | データ転送量が多いが、レイテンシ要件がゆるやかなコスト最適化向け　|


7. Provider で **AWS**、Region で **Tokyo (ap-northeast-1)** を選び、【Launch cluster】を選択

   ![](images/step1-cluster-06.png)

8. Cluster が **Running** になったことを確認する

   ![](images/step1-cluster-07.png)


---

## Step 2. Datagen Connector による注文データの作成【Bronze】

Datagen Connector を **2回** 作成し、以下の 2 トピックにサンプルデータを流します。

| # | Topic 名 | テンプレート | Connector 名 |
|---|---|---|---|
| ① | `shoes` | Shoes | `shoes_source` |
| ② | `shoe_orders` | Shoe orders | `shoe_orders_source` |

> ⚠️ Topic 名は後の Flink SQL で使います。**上の表のとおり正確に**入力してください。



### 2-1. ① `shoes` を作る

1. 左メニューの【Connectors】を選択

   ![](images/step2-datagen-shoes-01.png)

2. 【+ Add connector】を選択

   ![](images/step2-datagen-shoes-02.png)

3. 【Sample Data】を選択

   ![](images/step2-datagen-shoes-03.png)

4. 「Launch Sample Data」画面で【Additional configuration】を選択

   ![](images/step2-datagen-shoes-04.png)

5. Topic selection で【+ Add new topic】を選択

   ![](images/step2-datagen-shoes-05.png)

6. Topic name に `shoes` を入力して【Create with defaults】を選択

   ![](images/step2-datagen-shoes-06.png)

7. `shoes` が選択されていることを確認して【Continue】

   ![](images/step2-datagen-shoes-07.png)

8. Kafka access で【My account】を選択し、【Generate API key and download】を選択

   ![](images/step2-datagen-shoes-08.png)

   表示された「Create a Kafka cluster API key」ダイアログで、Name / Description は空欄、Expiration date は **No expiration** のまま【Create and download API key】を選択し、元の画面に戻ったら【Continue】

   > 💡 ダウンロードした API Key / Secret のファイルは、開いたままにしておいてください。後ほど② shoe_orders の作成時に、この API Key を再利用します。

   ![](images/step2-datagen-shoes-08_1.png)

9. Configuration で Output record value format を **【AVRO】** にし、【Show more options】を選択
> ⚠️  Value format は必ず **AVRO** を選んでください（デフォルトは JSON_SR になっています）。

   ![](images/step2-datagen-shoes-09.png)

10. テンプレート一覧から **Shoes** を選択して【Continue】

    ![](images/step2-datagen-shoes-10.png)

11. Sizing はそのまま【Continue】

    ![](images/step2-datagen-shoes-11.png)

12. Connector name に `shoes_source` を入力し、Output message format が **AVRO** になっていることを確認して【Continue】


    ![](images/step2-datagen-shoes-12.png)

   > 💡 ブラウザ通知の許可を求めるダイアログ（Enable browser notifications）が表示された場合は、許可しても閉じても構いません。

   ![](images/step2-datagen-shoes-13.png)

13. 「Connector created」と表示され、しばらくすると「shoes_source is now running.」になる

    ![](images/step2-datagen-shoes-14.png)

    ![](images/step2-datagen-shoes-15.png)

14. ブラウザをリロードし、Connector 一覧で `shoes_source` が **Running** になっていることを確認

    ![](images/step2-datagen-shoes-16.png)

### 2-2. ② `shoe_orders` を作る

①と同じ流れです。**Topic 名・テンプレート・Connector 名** が違うので注意してください。

1. Connectors 画面右上の【+ Add Connector】を選択

   ![](images/step2-datagen-orders-01.png)

2. 【Sample Data】を選択

   ![](images/step2-datagen-orders-02.png)

3. 【Additional configuration】を選択

   ![](images/step2-datagen-orders-03.png)

4. 【+ Add new topic】を選択

   ![](images/step2-datagen-orders-04.png)

5. Topic name に `shoe_orders` を入力して【Create with defaults】

   ![](images/step2-datagen-orders-05.png)

6. `shoe_orders` が選択されていることを確認して【Continue】

   ![](images/step2-datagen-orders-06.png)

7. Kafka access で【Use an existing API key】を選択し、①でダウンロードしたファイルの **API key** と **Secret** を入力して【Continue】

   > ⚠️ ここでは新しい API Key を生成しません。①（`shoes_source`）で作成した API Key を使います。

   ![](images/step2-datagen-orders-07.png)

8. **【AVRO】** を選び、【Show more options】を選択

   ![](images/step2-datagen-orders-08.png)

9. **Shoe orders** を選択して【Continue】

   ![](images/step2-datagen-orders-09.png)

10. Sizing はそのまま【Continue】

    ![](images/step2-datagen-orders-10.png)

11. Connector name に `shoe_orders_source` を入力し、Output message format が **AVRO** になっていることを確認して【Continue】

    ![](images/step2-datagen-orders-11.png)

12. 「shoe_orders_source is now running.」と表示されることを確認（「Connector created」と表示され、しばらくすると「shoe_orders_source is now running.」になる）

    ![](images/step2-datagen-orders-12.png)

### 2-3. 結果を確認する

1. ブラウザをリロードし、Connector 一覧で 2 つとも **Running** になっていることを確認

   ![](images/step2-datagen-check-01.png)

2. 左メニューの【Topics】を選択し、Topic 一覧に戻って、先ほど作成した 2 つの Topic が正常に作成されているか確認する

   ![](images/step2-datagen-check-02.png)

3. `shoes` / `shoe_orders` の 2 トピックがあることを確認、`shoes` を開き、詳細を確認
   ![](images/step2-datagen-check-03.png)

4. 【Messages】タブを選択し、メッセージが継続的に流れ込んでいることを確認する。メッセージを選択すると、Message details で中身（商品 ID・商品名・ブランド・価格など）が確認できる

   ![](images/step2-datagen-check-04.png)

   ![](images/step2-datagen-check-05.png)

✅ チェック: 2 つの Connector が Running、2 つの Topic にデータが流れている

---

## Step 3. Tableflow の有効化

Bronze トピック **2 つとも** Iceberg テーブルとして公開します。

| # | Topic 名 | Tableflow |
|---|---|---|
| ① | `shoes` | ☐ 有効化 |
| ② | `shoe_orders` | ☐ 有効化 |

> ⏱ Tableflow はバックグラウンドで動きます。反映まで少し時間がかかるので、**2 つとも有効化したら完了を待たずに Step 4 に進んでください。**
> Step 7 で watsonx.data から確認する頃には反映されています。

1. Topics から `shoes` を開き、【Enable Tableflow】を選択

   ![](images/step3-tableflow-01.png)

2. **Iceberg** にチェックが入っていることを確認し、【Use Confluent storage】を選択

   ![](images/step3-tableflow-02.png)

3. 「Tableflow was successfully enabled」と表示され、トピック名の下に **Tableflow sync pending - Iceberg**（少し経つと **Tableflow syncing**）と表示されることを確認

   ![](images/step3-tableflow-03.png)

   ![](images/step3-tableflow-04.png)

4. 左メニューの【Topics】に戻り、`shoe_orders` を開く

   ![](images/step3-tableflow-05.png)

5. 同様に【Enable Tableflow】→ **Iceberg** →【Use Confluent storage】。**Tableflow sync pending / syncing - Iceberg** と表示されれば OK

   ![](images/step3-tableflow-06.png)

   ![](images/step3-tableflow-07.png)

   ![](images/step3-tableflow-08.png)

   ![](images/step3-tableflow-09.png)

✅ チェック: 2 つの Topic 両方で Tableflow が有効化されている

👉 **そのまま Step 4（Flink）へ進みます。**

---

## Step 4. Flink によるデータ加工【Silver】

このステップでは、Flink SQL で **注文（`shoe_orders`）に商品情報（`shoes`）を紐付け**、エンリッチ済みの Silver トピック `enriched_shoe_order` を作ります。
`shoe_orders` の `product_id` と `shoes` の `id` が同じものを紐付け、注文に商品名・ブランド・価格・評価を付け足します。

![](images/step4-flink-join-diagram.svg)

### 4-1. SQL Workspace を開く

1. 画面上部のパス表示（Home > Environments > Hands-on1 > …）で、自分の Environment 名（例: `Hands-on1`）を選択して Environment の画面に戻る

   ![](images/step4-flink-01.png)

2. 左メニューの【SQL workspaces】を選択し、【Create new workspace】を選択

   ![](images/step4-flink-02.png)

3. 画面右上の **Use catalog** が自分の Environment（例: `Hands-on1`）、**Use database** が `cluster_0` になっていることを確認

   ![](images/step4-flink-03.png)

4. まずは簡単な SQL を実行して、Flink の動きを試してみましょう。最初から入っているサンプル SQL（`SELECT * FROM (VALUES (0), (1), (2));`）を消して、以下の SQL を入力して【Run】

   ```sql
   SELECT * FROM `shoe_orders`;
   ```

   ![](images/step4-flink-04.png)

5. データが表示されることを確認

   ![](images/step4-flink-05.png)

6. 確認できたら ①【Stop】でクエリを止め、② 左の【+】で新しいセルを追加する

   > 💡 以降の SQL も、1 つ実行するごとに【+】で新しいセルを追加して入力していきます。

   ![](images/step4-flink-06.png)

### 4-2. Primary Key を設定する

このあと 4-4 で使う **Temporal Join** のために、2 つのテーブルに Primary Key を付けます。1 つずつ実行してください。

> 💡 **Temporal Join とは？**
> 注文が入った **その時点** の商品情報を紐付ける Join です。
> 例えば、価格が 5,000 円 → 6,000 円に変わった場合でも、変更前の注文には 5,000 円、変更後の注文には 6,000 円が付きます。
>
> | 時刻 | 出来事 | 紐付く価格 |
> |---|---|---|
> | 10:00 | 商品 A の価格 = 5,000 円 | |
> | 10:05 | 注文 1 | **5,000 円** |
> | 10:10 | 商品 A の価格を 6,000 円に変更 | |
> | 10:15 | 注文 2 | **6,000 円** |
>
> Flink は Primary Key を使って「同じ商品の新しいバージョン」を見分けます。そのため、ここで Primary Key を設定します。


```sql
ALTER TABLE `shoes`
ADD PRIMARY KEY (id) NOT ENFORCED;
```

![](images/step4-flink-07.png)

「Success / Command completed successfully.」と表示されれば OK です。

![](images/step4-flink-08.png)

```sql
ALTER TABLE `shoe_orders`
ADD PRIMARY KEY (order_id) NOT ENFORCED;
```

![](images/step4-flink-09.png)

### 4-3. Silver テーブルを作成する

`shoe_orders` と `shoes` を紐付けた結果を保存するための「入れ物」（enriched_shoe_order）を、先に作成します。

> 💡 このステップでは入れ物を作るだけで、データはまだ入りません。次の 4-4 の `INSERT` でデータを流し込みます。

```sql
CREATE TABLE enriched_shoe_order (
  order_id INT NOT NULL,
  product_id STRING NOT NULL,
  customer_id STRING NOT NULL,
  name STRING,
  brand STRING,
  sale_price INT,
  rating DOUBLE,
  PRIMARY KEY (order_id) NOT ENFORCED
) WITH (
  'key.format' = 'avro-registry',
  'value.format' = 'avro-registry'
);
```

![](images/step4-flink-10.png)

### 4-4. データを投入する（常時実行のジョブになります）

`shoe_orders`（注文）に `shoes`（商品）を紐付けた結果を、4-3 で作成した`enriched_shoe_order`にリアルタイムで書き込みます。

```sql
INSERT INTO `enriched_shoe_order`
SELECT
  o.order_id,
  o.product_id,
  o.customer_id,
  s.name,
  s.brand,
  s.sale_price,
  s.rating
FROM shoe_orders o
LEFT JOIN shoes
  FOR SYSTEM_TIME AS OF o.`$rowtime` AS s
  ON o.product_id = s.id
WHERE s.name IS NOT NULL;
```

![](images/step4-flink-11.png)

> ⚠️ この INSERT は Silver データを作り続けるジョブです。**【Stop】は押さないでください。**



### 4-5. 結果を確認する

1. 左端のアイコンから【Clusters】を選択

   ![](images/step4-flink-12.png)

2. `cluster_0` を選択

   ![](images/step4-flink-13.png)

3. 左メニューの【Topics】を選択

   ![](images/step4-flink-14.png)

4. `enriched_shoe_order` トピックが作成されていることを確認して開く

   ![](images/step4-flink-15.png)

5. 【Messages】タブで、データが流れていることを確認

   ![](images/step4-flink-16.png)

6. メッセージを選択すると、商品名・ブランド・価格などが付与されていることが確認できる

   ![](images/step4-flink-17.png)

✅ チェック: `enriched_shoe_order` トピックにエンリッチ済みデータが流れている

---

## Step 5. Lightning Table による最新データの活用

### Lightning Table とは

Kafka トピックの **最新の状態**を、SQL を使って低レイテンシーで参照できるテーブルです。
別のデータベースにデータをコピーすることなく、アプリケーションや AI エージェントから、トピックの最新データにアクセスできます。

| | Lightning Table | Tableflow |
|---|---|---|
| 主な用途 | 最新状態の高速な参照 | 履歴データを含む分析 |
| 主な利用先 | アプリケーション / API / AI エージェント（MCP） | DWH・レイクハウス（watsonx.data など） |
| 鮮度 | ほぼリアルタイム | 数分単位で反映 |
| 本日のステップ | Step 5 | Step 3・6・7 |

### 5-1. Lightning Table を有効化する（ハンズオン）

1. `enriched_shoe_order` トピックの画面で【Enable Lightning Table】を選択

   ![](images/step5-lightning-01.png)

2. 「Enable a Lightning Table for enriched_shoe_order?」で【Enable】を選択

   ![](images/step5-lightning-02.png)

3. 準備が進みます（数分かかることがあります。）

   ![](images/step5-lightning-03.png)

4. 「Lightning Table is enabled」と表示されれば完了です。

   ![](images/step5-lightning-04.png)

5. SQL タブに表示されているクエリのまま【Run】を選択

   ```sql
   SELECT * FROM `enriched_shoe_order` LIMIT 100;
   ```

   ![](images/step5-lightning-05.png)

6. 「Preview Lightning Table」に結果が表示されることを確認

   ![](images/step5-lightning-06.png)




✅ チェック: Flink で加工した Silver データを、Lightning Table から SQL で即座に参照できる

### 5-2. 講師デモ：Lightning Tableの最新データを活用する（デモ動画）

本日は時間の都合上、MCP 経由でのデータ活用については、 **デモ動画でご紹介** します。

- AI エージェント（IBM Bob）が、MCP 経由で Lightning Table の最新データを取得する様子
- Lightning Table に書き込まれたデータが、ダッシュボードにリアルタイムで反映される様子

<!-- 📷 06-lightning-demo-01 -->

---

[← 目次に戻る](README.md) ｜ [← 前へ: 事前準備（Step 0）](00_environments_preparation.md) ｜ [次へ: watsonx.data ハンズオン（Step 6〜7） →](02_watsonx_data_handson.md)
