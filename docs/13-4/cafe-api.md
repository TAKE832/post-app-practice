エンドポイント一覧
| ID | メソッド | エンドポイント | 何をするか | 認証 |
| :----- | :------- | :------------------------------------------ | :------------------------------------------------------- | :--- |
| API-01 | GET | /api/products | その日の商品の一覧を取得する（商品の閲覧のみ） | 不要 |
| API-02 | GET | /api/orders | その日の商品の一覧を取得する | 不要 |
| API-03 | POST | /api/orders | 注文内容を送信する | 不要 |
| API-04 | GET | /api/orders/{order_id}/payment | 注文の合計金額と、使用可能な決済方法を取得する | 不要 |
| API-05 | POST | /api/orders/{order_id}/payments | 決済方法を送信する | 不要 |
| API-06 | GET | /api/orders/{order_id}/payments/confirm | 送信された注文内容と決済方法を取得する | 不要 |
| API-07 | GET | /api/orders/{order_id} | 注文詳細とその日の商品一覧を取得する | 不要 |
| API-08 | PATCH | /api/orders/{order_id} | 注文内容を変更する | 不要 |
| API-09 | POST | /api/orders/{order_id}/payments/confirm | 注文内容と決済方法を送信（確定）する | 不要 |
| API-10 | GET | /api/histories | 注文履歴を取得する | 必要 |
| API-11 | GET | /api/histories/{order_id} | 選択した注文の詳細を取得する | 必要 |
| API-12 | DELETE | /api/histories/{order_id} | 注文を取り消す | 必要 |
| API-13 | GET | /api/cafes/orders | お客様の注文一覧を取得する | 不要 |
| API-14 | GET | /api/cafes/orders/{order_id} | 選択したお客様の注文詳細を取得する | 不要 |
| API-15 | POST | /api/cafes/orders/{order_id} | お客様の注文を確認する | 不要 |
| API-16 | POST | /api/cafes/orders/{order_id}/delivery | お客様に商品の受け渡しを完了する | 不要 |
・API-10~12は、ログイン不要な想定のアプリであるため、APIキーを作成し、各お客様の注文履歴を保管しているものとする。
・API-13~16は、店員が使用するタブレットに管理者権限を付与し、全ての注文履歴を閲覧可能である。

詳細

#### API-03: 注文内容を送信する

- **メソッドとエンドポイント**: POST /api/orders
- **認証**: 不要
- **送るもの**: 本文に商品の番号（必須、注文可能なもの）と個数（必須、

#### API-16: お客様に注文の受け渡しを完了する

- **メソッドとエンドポイント**: POST /api/cafes/orders/{order_id}/delivery
- **認証**: 不要
- **送るもの**: URLに注文の番号。本文で、受け渡しを完了した注文の注文番号、商品名、個数、注文日時、ステータス
- **返すもの（うまくいったとき）**: 200。受け渡しが完了した注文（注文番号・商品名・個数・注文日時・ステータス・受け渡し完了日時）
- **返すもの（うまくいかなかったとき）**: 403（受け取りを完了にする権限が無い時「管理者ではない」）/ 404（その注文内容が見つからなかったとき）
