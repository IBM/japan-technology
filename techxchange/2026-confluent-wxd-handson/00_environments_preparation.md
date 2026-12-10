# TechXchange Confluent Hands-on ｜ 事前準備ガイド

> このガイドは、ハンズオン用の Confluent Cloud へのログイン手順です。
> 同じ手順は **ハンズオン当日の冒頭でも実施します** が、当日すぐにハンズオンを始められるよう、**できるだけ事前にログイン確認まで済ませておいてください。**

---

## 事前準備の概要

| 項目 | 内容 |
|---|---|
| 実施タイミング | **ハンズオン当日までに実施をおすすめします**（当日の冒頭でも実施できます） |
| 所要時間 | 約 5〜10 分 |
| やること | 招待メールから Confluent Cloud のアカウントを作成し、ログインできることを確認する |
| 費用 | 不要（事務局が用意した Organization を使います） |

### 準備していただくもの

- ハンズオン当日に使用する PC
- Web ブラウザ（**Google Chrome 推奨**）
- 事務局から招待メールが届いたメールアドレス

> ⚠️ **招待メールには有効期限があります。** 期限が切れた場合は招待メールを再送しますので、最新のメールからアカウントを作成してください。メールが届いたら、早めにアカウント作成まで済ませておいてください。
> ⚠️ 社内ネットワークやプロキシの制限で Confluent Cloud（`confluent.cloud`）にアクセスできない場合があります。**当日使う PC・ネットワークで** ログイン確認をしておくと安心です。

---

## Step 0. 招待メールから Confluent Cloud への初回ログイン

ハンズオン用の Confluent Cloud Organization（**TXC**）に、事務局から皆さんのメールアドレスを招待しています。

### 0-1. 招待メールを開く

1. Confluent から届いた「Welcome to Confluent Cloud!」というメールを開く
   - 届いていない場合は、**迷惑メールフォルダ** も確認してください
2. 【Accept invitation】を選択
   - ボタンが表示されない場合は、メール下部の【Click here】から開けます

   ![](images/step0-login-01.png)

### 0-2. アカウントを作成する

1. 「Accept your invite to join TXC.」画面で、**Full name** と **Password** を入力
   - メールアドレスは、招待されたものが自動で入っています
2. 【SUBMIT】を選択

   ![](images/step0-login-02.png)

> 💡 すでに Confluent Cloud のアカウントを持っている場合は、既存アカウントでログインすると TXC Organization が追加されます。
> ログイン後、別の Organization が表示されている場合は、[0-5](#0-5-organization-を-txc-に切り替える既存アカウントの方のみ) の手順で **TXC** に切り替えてください。

> 🔐 設定したパスワードは当日も使います。忘れないように控えておいてください。

### 0-3. ログインする

1. ログイン画面で、招待されたメールアドレスを入力して【Next】
2. 0-2 で設定したパスワードを入力してログイン

   ![](images/step0-login-03.png)

> 🔐 パスワードを忘れた場合は、【Forgot password】から再設定してください。

### 0-4. 初回アンケートに回答する

初回ログイン時のみ、「Welcome to Confluent Cloud!」のアンケートが表示されます。

![](images/step0-login-04.png)

各項目に回答して【Continue】を選択します（回答内容はハンズオンに影響しません）。

| 質問 | 回答例 |
|---|---|
| How familiar are you with Kafka? | New |
| What brings you to Confluent Cloud? | Exploring for personal learning |
| Do you need private networking? | No |
| Do you have data ready to connect to Confluent Cloud? | No |
| Do you have an existing Kafka workload to migrate to Confluent Cloud? | No |

![](images/step0-login-05.png)

✅ チェック: 「Welcome to Confluent Cloud, ＜名前＞」の Home 画面が表示される

### 0-5. Organization を TXC に切り替える（既存アカウントの方のみ）

すでに Confluent Cloud のアカウントを持っていて、複数の Organization に所属している場合は、ログイン直後に TXC 以外の Organization が開くことがあります。
その場合は、以下の手順で **TXC** に切り替えてください。（初めて Confluent Cloud を使う方は、この手順は不要です）

1. 画面右上のメニューを開き、【Switch org】を選択

   ![](images/step0-login-06.png)

2. 「Organizations」の一覧から **TXC** を選択

   ![](images/step0-login-07.png)

3. **TXC** の横に「Current」と表示されていることを確認

   ![](images/step0-login-08.png)

✅ チェック: Organization が **TXC**（Current）になっている

---

## 事前準備はここまでです

Home 画面が表示されたら、事前準備は完了です。**そのままログアウトして構いません。**

ログアウトするには、画面右上のメニューを開き【Log out】を選択します。

![](images/step0-login-09.png)

> ⚠️ **Environment や Cluster などのリソースは、事前に作成しないでください。**
> Kafka Cluster の作成などは、当日ハンズオンの中で講師と一緒に行います。

### 完了チェックリスト

- [ ] 招待メールから【Accept invitation】を選択した
- [ ] Full name とパスワードを設定して、アカウントを作成した
- [ ] 招待されたメールアドレスとパスワードでログインできた
- [ ] 初回アンケートに回答し、Home 画面が表示された
- [ ] （既存アカウントの方）Organization が **TXC** になっている
- [ ] 当日使う PC・ネットワークからアクセスできることを確認した

### うまくいかないときは

| 症状 | 対処 |
|---|---|
| 招待メールが届かない | 迷惑メールフォルダを確認してください |
| パスワードを忘れた | ログイン画面の【Forgot password】から再設定してください |
| ログイン後に TXC Organization が見当たらない | [0-5](#0-5-organization-を-txc-に切り替える既存アカウントの方のみ) の手順で Organization を **TXC** に切り替えてください |
| Confluent Cloud の画面が開けない | 社内ネットワークやプロキシの制限の可能性があります。別のネットワークで試してください |

> 💡 事前にうまくいかなかった場合も心配いりません。**ハンズオン当日の冒頭でもログイン手順を実施します**ので、そのままご参加ください。

---
