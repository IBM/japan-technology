# TechXchange Confluent Hands-on ｜ watsonx.data ハンズオン

[← 目次に戻る](README.md) ｜ [← 前へ: Confluent ハンズオン（Step 1〜5）](01_confluent_handson.md)

---
#  watsonx.data ハンズオン（Step 6〜7）

Step 6〜7でtableflowでIceberg形式で書き出した2つのトピックを、watsonx.dataのpretoエンジンを使って、SQLで照会してみます。

- Step6でwatsonx.dataからConfluent Tableflow Icbergへの接続設定を実施します。
- Step7で接続したデータを確認して、SQL照会を実施します。

![](images/step6-tableflow_Iceberg_Presto.png)



## Step 6. watsonx.dataから　Tableflow Icbergへの接続設定

Tableflow が公開する **Iceberg REST Catalog** を watsonx.data に登録します。




### 6-1. Tableflow の API key 作成 (Confluent Cloud で実施)
#### 1. 左メニューの【Tableflow】をクリック
   ![](images/step6-wxd-tableflow-01.png)
      <br><br>

#### 2. 「Tableflow Iceberg REST Catalog access」の【Manage API keys】をクリック
   ![](images/step6-wxd-tableflow-02.png)
   <br><br>

#### 3. 右上の【+ Add API key】をクリック
   ![](images/step6-wxd-tableflow-03.png)
   <br><br>

#### 4. Create API keyの画面で以下をセットし【Create API key】をクリック

   - Name: `tableflow`
   - Select account: `My account` を選択
   - Select key scope: ドロップダウンリストから `Tableflow`を選択
   <br>&nbsp;<br>
   ![](images/step6-wxd-tableflow-04.png)
   <br><br>

#### 5. 作成されたKeyとSecretが表示されます。【Download API key】をクリックして保存します。
   ![](images/step6-wxd-tableflow-05.png)
   <br><br>

#### 6. API keyを保存後、【Finish】をクリックして「API key Created」の画面を閉じます。
   作成したAPI keyが表示されます。
   <br>&nbsp;<br>
   ![](images/step6-wxd-tableflow-06.png)
   <br><br>

### 6-2. Tableflow の接続情報を取得する (Confluent Cloud で実施)
#### 1. 左メニューの【Clusters】をクリック
   ![](images/step6-wxd-tableflow-07.png)
   <br><br>

#### 2. 左メニューの【cluster_0】をクリック
   ![](images/step6-wxd-tableflow-08.png)
   <br><br>

#### 3. 左メニューの【Tableflow】をクリック
   ![](images/step6-wxd-tableflow-09.png)
   <br><br>

#### 4. 「Tableflow Iceberg REST Catalog access」の【REST Catalog Endpoint】の右側にある <img src="images/step6-wxd-tableflow-copy.png" width="18"> アイコンをクリックし、REST Catalog Endpointをコピーします。コピーした値は後の手順で使用するため、テキストエディターなどに貼り付けて保存しておいてください。
   ![](images/step6-wxd-tableflow-10.png)
   <br><br>


### 6-3. TechZone IBM Cloud ダッシュボードへのアクセス
当日案内のあった　「Confluent x watsonx.data Hands-on情報」に記載された<br>
`watonx.data ログインURL`<br>
にWebブラウザーでアクセスします。<br>
Username、Passwordを入力し、「Sign in」をクリックしてサインインてください。<br>
Username、Passwordは「Confluent x watsonx.data Hands-on情報」に記載さたご自分にアサインされたものをお使いください。

> [!IMPORTANT]
> 当日何らかのIBMIDログインをしているWebブラウザーの場合は、シークレット(プライベート)ウィンドウで開いてください

   ![](images/step6-wxd-access-00.png)



### 6-4. watsonx.data へのアクセス

#### 1. 左上のハンバーガーメニューをクリックし、「リソースリスト」をクリックします。
   ![](images/step6-wxd-access-01.png)
   <br><br>

#### 2. リソースリストが表示されるので、「データベース」の先頭の` ∨ `をクリックして展開し、製品名「watsonx.data」の行にある名前(下の画像では`wxd-2700029rtw`)をクリックします。
   ![](images/step6-wxd-access-02.png)
   <br><br>
   
#### 3. 「Webコンソールを開く」をクリックします。
   ![](images/step6-wxd-access-03.png)
   <br><br>

#### 4. 「watsonx.dataへようこそ」が表示された場合は、右上の`×`をクリックして、そのウィンドウを閉じます。

   ![](images/step6-wxd-access-04.png)
   <br><br>

> [!NOTE]
>　watsonx.dataにおいて、時々以下のエラーメッセージが表示されることがありますが、右上の「x」で閉じで問題ありません。
> ![](images/step6-wxd-access-04-1.png)

#### 5. 「watsonx.data assistant」が右側に表示された場合は、右上の`ー`をクリックして、そのウィンドウを最小化します。
   ![](images/step6-wxd-access-05.png)
   <br><br>

### 6-5. watsonx.data でのデータソースの追加
#### 1. 左上のグローバル・ナビゲーションをクリック後、「インフラストラクチャー・マネージャー」をクリックし、インフラストラクチャー・マネージャーを開きます。
   ![](images/step6-wxd-ds-01.png)
   <br><br>

#### 2. 右上の「コンポーネントの追加」をクリックします。
   ![](images/step6-wxd-ds-02.png)
   <br><br>

#### 3. 「コンポーネントの追加」画面で下にスクロールし、「データ・ソース」セクションの「Confluent」を選択、「次へ」をクリックします。
   ![](images/step6-wxd-ds-03.png)
   <br><br>

#### 4. 「Confluent データ・ソース」画面で、必要な情報を入力後、最後に「次へ」をクリックします。
   |項目名|値|
   |-----|------|
   |表示名| confl`NN`<br>`NN`は自分のハンズオン環境の番号を入れてください。<br> 例: Hands‑on**01**の場合は `confl01` |
   |Confluent URL| 6-2の4でコピーした【REST Catalog Endpoint】の値 <br> 例: `https://tableflow.ap-northeast-1.aws.confluent.cloud/iceberg/catalog/organizations/xxxxxx-xxxx--xxxx-xxxxxxxxxxxx/environments/env-xxxxxx` |
   |クライアント ID|6-1の5で保存したAPI keyの`API key`(Key ID)の値<br>例: `A4BCDEF4GHKLMN6P` |
   |クライアント・シークレット|6-1の5で保存したAPI keyの`API secret`の値|
   |カタログ名|表示名と同じ値<br>例: `confl01` |

   

   ![](images/step6-wxd-ds-04.png)
   <br><br>

#### 5. 「データ・ソースの構成」画面で「データ・オブジェクトの編集」をクリックします。
   ![](images/step6-wxd-ds-05.png)
   <br><br>

#### 6. 「データ・オブジェクトの編集」画面で「カタログ」のチェックボックスを選択し、「保存」をクリックします。
   ![](images/step6-wxd-ds-06.png)
   <br><br>

#### 7. 「データ・ソースの構成」画面で「完了」をクリックします。
   ![](images/step6-wxd-ds-07.png)
   <br><br>

   「インフラストラクチャー・マネージャー」の画面に戻ります。
    <br>&nbsp;<br>
   ![](images/step6-wxd-ds-08.png)
   <br><br>

#### 8. カタログとエンジンを関連付けします。
   「Confluent x watsonx.data Hands-on情報」に記載された自分にアサインされたprestoエンジン presto`XX`(`XX`は番号)の上にマウスを当てると、管理メニューのアイコンが表示されます。<br>
   そのアイコンから、一番左の「関連付けの管理」をクリックしてください。<br>
   <strong>必ず自分にアサインされたprestoエンジンをクリックしてください</strong> <br>
   ![](images/step6-wxd-ds-09.png)
   <br><br>


#### 9. 「関連付けの管理」のウィンドウで、先ほど自分が作成したカタログ confl`XX`(`XX`は自分の番号)にチェックを入れ、「保存してエンジンを再起動する」をクリックします。<br>
      <strong>必ず自分の作成したカタログをクリックしてください。</strong> <br>
   ![](images/step6-wxd-ds-10.png)
   <br><br>

   エンジンとカタログが線で結ばれたことを確認します。
   <br>&nbsp;<br>
   ![](images/step6-wxd-ds-11.png)
   <br><br>

---

## Step 7. Iceberg Table の確認と SQL の実行
### 7-1. Iceberg Table の確認
#### 1. 左上のグローバル・ナビゲーションをクリック後、「データ・マネージャー」をクリックし、データ・マネージャーを開きます。
   ![](images/step7-wxd-qery-01.png)
   <br><br>

#### 2. 左上の「エンジン」のドロップダウンをクリックし、自分にアサインされたprestoエンジン presto`XX`(`XX`は番号)を選択します。
   ![](images/step7-wxd-qery-02.png) ![](images/step7-wxd-qery-03.png)
   <br><br>
 
#### 3. 左の「関連付けられたカタログ」のセクションに自分の登録したカタログ confl`XX`(`XX`は自分の番号)が表示されます。<br>
   先頭の▶︎をクリックします。
   <br>&nbsp;<br>
   ![](images/step7-wxd-qery-04.png)
   <br><br>

#### 4. 自分の登録したカタログ confl`XX`(`XX`は自分の番号)の下にconfluentのCluster IDが表示されます(`information_schema`ではない方)。<br>
   その先頭の▶︎をクリックします。
   <br>&nbsp;<br>
   ![](images/step7-wxd-qery-05.png)
   <br><br>

   Tableflowの設定したトピック `shoes` / `shoe_orders` の 2 テーブルが表示されます。
   <br>&nbsp;<br>
   ![](images/step7-wxd-qery-06.png)
   <br><br>  

#### 5. `shoe_orders` をクリックし、列情報が見えることを確認します。
   ![](images/step7-wxd-qery-07.png)
   <br><br> 

#### 6. 中央の「shoe_orders」タブの「データ・サンプル」をクリックして、トピック shoe_ordersのデータが見えることを確認します。
   ![](images/step7-wxd-qery-08.png)
   <br><br> 

#### 7. 時間があれば `shoes` の方も同様に確認してみてください(オプション)
   ![](images/step7-wxd-qery-09.png)
    <br>&nbsp;<br>
   ![](images/step7-wxd-qery-10.png)
   <br><br> 

### 7-2. SQLの実行
#### 1. 左上のグローバル・ナビゲーションをクリック後、「照会ワークスペース」をクリックし、照会ワークスペースを開きます。
   ![](images/step7-wxd-qery-11.png)
   <br><br>

#### 2. 左側の「関連付けられたカタログ」の Cluster IDの下にある`shoe_orders`の右の`</>`をクリックし、「SELECTの生成」をクリックします。
   ![](images/step7-wxd-qery-12.png)
   <br><br>
   以下のようなSQLが生成されます。Cluster IDがスキーマ名、トピック名がテーブル名になります。
   ```sql
   SELECT * FROM <カタログ名>."<Cluster ID>".shoe_orders LIMIT 10;
   ```
#### 3. 右上の「prestoXXで実行」(XXは自分の番号)をクリックし、SQLを実行します。
   ![](images/step7-wxd-qery-13.png)
   <br><br>
   結果セットに照会結果が表示されます。
   &nbsp;<br>
   ![](images/step7-wxd-qery-14.png)
   <br><br>   

#### 4. (オプション 時間があれば) 2つのテーブルのJOIN <br>
   以下のSQLも同様に実行してみましょう。<br>
   これは先ほどLightning TableとしてJOINしたSQLと、同じ項目、JOINのキーでJOINしています。
   現在のSQLのタブ`Untitles 1`の左の` + `マークをクリックして、新規ワークシートを開き、そこにSQLを入れます。<br>
   ![](images/step7-wxd-qery-15.png) <br>
   <br><br>
   `<カタログ名>."<Cluster ID>"`は先ほどのSQLで指定したものに置き換えて実行してください。

   ```sql
   SELECT
      o.order_id,
      o.product_id,  
      o.customer_id,
      s.name,
      s.brand,
      s.sale_price,
      s.rating
   FROM <カタログ名>."<Cluster ID>".shoe_orders o
   LEFT JOIN <カタログ名>."<Cluster ID>".shoes s
   ON o.product_id = s.id
   LIMIT 10;
   ```

&nbsp;<br>
> [!TIP]
> Flink SQLでJOINした`enriched_shoe_order`トピックにもTableflowを設定しておけば、今回watsonx.data側で行ったJOINは不要になります。Tableflowが加工済みのデータをIcebergテーブルとして公開するため、watsonx.dataからそのまま分析に使えます。<br>
> これが「シフトレフト」の考え方です。生データをレイクハウスで加工するのではなく、Kafka側（ストリーム処理）で先に加工しておくことで、分析側の手間を減らし、注文時点の商品情報を正しく反映したデータを共通で利用できます。

&nbsp;<br>
:white_check_mark: チェック: Kafka に流したデータが、watsonx.data から SQL で参照できる
<br>&nbsp;<br>
これで本日のハンズオンは終了です! お疲れ様でした。

---

[← 目次に戻る](README.md) ｜ [← 前へ: Confluent ハンズオン（Step 1〜5）](01_confluent_handson.md)
