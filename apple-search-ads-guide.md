# 解くロック: Apple Ads Basic 出稿ガイド（iOS・約2,000円）

Apple の検索広告は、現在の正式名称が **Apple Ads** です（旧 Apple Search Ads）。画面には Apple Ads と出ます。

> この手順は、Apple の公式ヘルプ（2026年12月に確認）に沿って書いています。ボタン名や画面の並びは Apple の更新で変わることがあります。違う画面が出たら、近い名前のボタンを選んでください。分からなくなったら、画面の文字を教えてください。

---

## 0. 先に知っておくこと（必読）

1. **新規アカウントには 100ドル分の無料クレジットが付きます。** 条件は、App Store Connect の登録アカウントホルダーで、App Store で販売中のアプリが1つ以上あることです。付与されれば、2,000円の広告費は、実質無料で試せる可能性があります。クレジットは、設定中の「請求（Billing）」画面の上部に出ます。
2. **通貨と時間帯は、設定後に変えられません。** 通貨は必ず **日本円（JPY）** を選んでください。
3. **月間予算は、毎月くり返されます。** 「今月2,000円」と入れると、翌月も同じ予算で配信が続きます。終わらせるには、**自分で一時停止** する必要があります（手順は 6 章）。
4. **予算を下げる変更は、翌月から反映されます。** 増やす変更は、すぐ反映されます。最初に大きな額を入れてしまうと、今月は下げられません。**最初から 2,000円 を入れてください。**
5. 月間予算に達すると、その月は広告が出なくなります。
6. 使えるカードは、Visa、Mastercard、American Express の **クレジットカードまたはデビットカード** です。プリペイドカード、ギフトカード、PayPal は使えません。
7. Basic の画面で見られるのは、総支出、インストール数、平均 CPI、最大 CPI、月間予算、ステータスだけです。タップ数は出ません。

## 1. 事前に準備するもの

- [ ] Apple Account（Apple Developer Program に登録しているもの。App Store Connect に入れる Apple ID です）
- [ ] 「解くロック」が App Store で販売中（公開中）であること
- [ ] クレジットカードまたはデビットカード（Visa、Mastercard、American Express）
- [ ] 納税情報の準備
  - 個人事業主・個人の場合: 住所と氏名が分かればよいです。
  - 法人の場合: 法人名と、登録している税番号。
- [ ] ストアページの確認
  - 広告は、アプリ名、サブタイトル、説明文、プレビュー動画、**最初の3枚のスクリーンショット** から自動で作られます。
  - 何のアプリかが、一目で分かる内容にしておいてください。
  - ストアの内容を変えた場合、広告に反映されるまで、最大2時間かかります。

## 2. アカウントを作る

1. ブラウザで **https://ads.apple.com/app-store/basic** を開きます。
2. **「Start now」**（今すぐ始める）を押します。
3. **Apple Account でサインイン** します。
4. **言語と、日付・時刻の形式** を選びます。
5. **アカウントの設定とビジネス情報** を入力します。

   | 項目 | 入力する内容 |
   |---|---|
   | アカウント名 | 自由（例: 解くロック） |
   | 国または地域 | 日本 |
   | 支払い通貨 | **日本円（JPY）**（後から変更不可） |
   | タイムゾーン | 日本標準時（東京）（後から変更不可） |
   | 法人名 | 個人なら、自分の氏名 |
   | 代理店として操作しているか | **いいえ** |
   | 主な連絡先 | 自分の名前とメールアドレス |
   | メール通知の設定 | お好みで |

6. **Apple Advertising Services 利用規約** に同意します。
7. **Business Details（事業者情報）** の画面で、税情報を入力します。
   - 「事業体（business entity）ですか？」は、会社・団体・組合などなら **Yes**、個人事業主・個人なら **No** です。
   - 住所は、実際に住んでいる（登録している）住所を入力します。
8. **支払い方法** を設定します（次の章）。

> もし Advanced の作成画面に進んでしまった場合: Advanced のアカウント作成を最後まで終えて、App Store Connect と連携してから、Basic に切り替える必要があります（途中で切り替えるとエラーになります）。

## 3. 支払い方法を登録する

1. 設定の流れで、**「Billing（請求）」** の画面が出たら、**カード情報** を入力します。
2. あとから変えるときは、次の順に操作します。
   1. 画面右上の **アカウント名** を押す
   2. **Settings** を押す
   3. **Billing** タブを押す
   4. **Payment Method** を押して、カードを追加または置き換える
3. **Billing 画面の上部に「Promo Credit（プロモクレジット）」が出ていれば、無料クレジットが付いています。** 出ない場合は、アプリが販売中か、App Store Connect と連携しているかを確認してください。

> 支払い方法を登録した状態で広告を作ると、**作った直後に配信が始まります。** 準備ができてから、5 章に進んでください。

## 4. App Store Connect と連携する

- 広告に出せるのは、連携している App Store Connect のアカウントに関連付いたアプリだけです。
- 「解くロック」が選択肢に出ない場合は、アカウント設定から App Store Connect との連携を確認してください。Apple の「アプリが表示されない理由」のヘルプも参考にしてください。

## 5. 広告（App promotion）を作る

ダッシュボードの画面で、次の順に操作します。

1. **広告するアプリを選ぶ**
   - ダッシュボードのメニューから、**解くロック** を選びます。
2. **国と地域を選ぶ**
   - **日本のみ** を選びます。「すべての国と地域」にすると、日本以外にも配信されます。
3. **Monthly Budget（月間予算）を入力する**
   - **2,000** と入力します（通貨は日本円）。
   - 入力できる最低額があり、2,000円で通らないことがあります。通らない場合は、表示された下限額を入れる前に、私に教えてください。
4. **Max CPI（最大インストール単価）を入力する**
   - 画面に Apple の **おすすめの最大 CPI（Suggested max CPI）** が出ます。**まずは、おすすめの額をそのまま使ってください。** Apple は、おすすめ額を使うと、広告が表示される可能性が高まると案内しています。
   - 自分で決めたい場合の参考: 日本の検索結果広告の CPI 中央値は約 $2.57（約390円）です。
   - 低すぎると、ほとんど配信されません。
5. 内容を確認して、**作成（Create など）** を押します。
   - 支払い方法を登録済みなら、**この時点で配信が始まります。**

## 6. 配信を止める（重要）

- **止めるのを忘れると、翌月も配信が続きます。** 試しだけの場合は、必ず止めてください。
- 手順
  1. Basic のダッシュボードを開く
  2. 「解くロック」の広告の行で、**Status（ステータス）** のメニューを開く
  3. **Pause（一時停止）** を選ぶ
- 一時停止すると、広告は出なくなり、課金も止まります。カード情報は残ります。
- 一時停止後も、30日以内に広告を見た人のインストールが、追加で数えられることがあります。
- 月間予算に達した場合も、その月は配信されなくなります。ステータスは「Running」のままでも、広告は出ません。
- **おすすめの止め時:** 広告を始めて、**1〜2日後に、予算の使われ方を見て、一時停止** します。

## 7. 結果を見る

- 見られる項目（Basic のダッシュボード）
  - Spend（支出）
  - Installs（インストール数）
  - Average CPI（平均インストール単価）
  - Max CPI（最大インストール単価）
  - Monthly Budget（月間予算）
  - Status（ステータス）
- 表示期間は、今月、先月、過去3か月から選べます。
- 「Results by countries and regions」のリンクから、CSV でも保存できます。
- 請求書は、右上の **アカウント名 → Settings → Billing → Invoices** で見られます。Basic の請求書には、インストール数と金額が出ます。
- 目安（日本の中央値）: 1インストールあたり約390円。2,000円だと、**5件前後** です。

## 8. 設定を変えたいとき

| 変えたいもの | 手順 | 反映 |
|---|---|---|
| 月間予算 | ダッシュボードで **Monthly Budget** の欄に、新しい額を入力 | 増額はすぐ、減額は翌月から |
| 最大 CPI | ダッシュボードで広告を選び、**Max CPI** の欄を変更 | すぐ |
| 国・地域 | 広告を選び、国・地域の数の横にある **Edit** を押して選び直す | |

配信が少ない場合は、Apple のおすすめ額まで **Max CPI を上げる** と、表示される可能性が高まります。

## 9. 出稿前の最終チェック

- [ ] 通貨を **日本円（JPY）** にした
- [ ] 国と地域を **日本のみ** にした
- [ ] 月間予算を **2,000** にした（最初から。あとから下げられないため）
- [ ] 最大 CPI は、Apple のおすすめ額を使った
- [ ] ストアページのスクリーンショット（最初の3枚）とアイコンを確認した
- [ ] 止め方（6 章）を理解した
- [ ] 止める日を決めた（開始から1〜2日後）

## 10. 参考: Basic と Advanced の単価

- 計算式: **CPI ＝ CPT ÷ コンバージョン率**（タップのうち、インストールになった割合）
- 日本の検索結果広告の中央値（AppTweak、2025年）: CPT 約 $1.11、コンバージョン率 約 46%、CPI 約 $2.57
- Basic にはタップ数が表示されないので、Basic だけでは CPT とコンバージョン率を求められません。

## 出典

- [Promote an app with Basic](https://ads.apple.com/app-store/help/apple-ads-basic/0039-promote-an-app-with-basic)
- [Make changes to Basic app promotions](https://ads.apple.com/app-store/help/apple-ads-basic/0068-make-changes-to-basic-app-promotions)
- [View Basic app promotion performance](https://ads.apple.com/app-store/help/apple-ads-basic/0044-view-basic-app-promotion-performance)
- [Improve Basic app promotion results](https://ads.apple.com/app-store/help/apple-ads-basic/0045-improve-basic-app-promotion-results)
- [Compare Apple Ads solutions](https://ads.apple.com/app-store/help/apple-ads-basic/0001-compare-apple-ads-solutions)
- [Set up an account](https://ads.apple.com/app-store/help/get-started/0004-set-up-an-account)
- [Set your payment method](https://ads.apple.com/app-store/help/get-started/0030-set-your-payment-method)
- [Understand the billing cycle](https://ads.apple.com/app-store/help/billing/0040-understand-the-billing-cycle)
- [Apple Ads promo credit](https://ads.apple.com/app-store/help/billing/0032-apple-ads-promo-credit)
- [AppTweak: Apple Ads ベンチマーク](https://www.apptweak.com/ja/aso-blog/apple-ads-benchmarks)
