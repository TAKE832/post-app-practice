## モバイルオーダーアプリのテーブル定義書

api_keys（APIキー）
| カラム名 | データ型 | 制約 | 説明 |
| :--------- | :----------------------- | :-------------------------- | :------------------------------------------- |
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | APIキーを1つずつ区別する番号 |
| api_token | VARCHAR(64) | UNIQUE, NOT NULL | アプリ使用者の情報を区別する文字列(ハッシュ化して保存) |
| type | ENUM('clerk', 'customer') | NOT NULL, DEFAULT 'customer' | お客様と店員で到達するエンドポイントを変える |
| device_id | VARCHAR(255) | NOT NULL, UNIQUE | アクターの使用するデバイスを区別する |
| active | BOOLEAN | DEFAULT 1 | APIキーを所有するデバイスの操作を管理する |
| created_at | TIMESTAMP | - | 作成した日時 |
| updated_at | TIMESTAMP | - | 更新した日時 |

customers（お客様）
| カラム名 | データ型 | 制約 | 説明 |
| :--------- | :-------- | :-------------------------- | :-------------------------- |
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | お客様を1人ずつ区別する番号 |
| api_key_id | BIGINT | NOT NULL, FOREIGN KEY, UNIQUE | 所有するAPIキーの番号 |
| created_at | TIMESTAMP | - | 作成した日時 |
| updated_at | TIMESTAMP | - | 更新した日時 |

clerks（店員）
| カラム名 | データ型 | 制約 | 説明 |
| :--------- | :-------- | :-------------------------- | :------------------------- |
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 店員（端末）を区別する番号 |
| api_key_id | BIGINT | NOT NULL, FOREIGN KEY, UNIQUE | 所有するAPIキーの番号 |
| created_at | TIMESTAMP | - | 作成した日時 |
| updated_at | TIMESTAMP | - | 更新した日時 |
・端末情報は、api_keysテーブルのdevice_idで管理

orders（注文）
| カラム名 | データ型 | 制約 | 説明 |
| :------------- | :--------------- | :----------------------------------------------------------------------------------------------- | :-------------------------------------------------- |
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 注文を1つずつ区別する番号 |
| clerk_id | BIGINT | NOT NULL, FOREIGN KEY | 注文を管理する店員の番号 |
| customer_id | BIGINT | NOT NULL, FOREIGN KEY | 注文したお客様の番号 |
| transaction_id | BIGINT | NOT NULL, FOREIGN KEY（外部APIから戻ってくる取引ID） | 注文に紐づいた取引の番号 |
| order_code | CHAR(6) | NOT NULL, UNIQUE, CHECK (order_code REGEXP '^[0-9]{6}$') | 注文にランダムに付ける番号 |
| total_price | INT | NOT NULL | 支払った代金「円」（履歴に残す必要があるため） |
| payment_method | ENUM('unpaid', '', '') | NOT NULL, DEFAULT 'unpaid' | 使った決済方法を保存する |
| status | BOOLEAN | DEFAULT 0 (0: 未確認, 1: 確認済み) | 店員が注文を確認したかどうか |
| handover | BOOLEAN | DEFAULT 0 (0: 受け取り前, 1: 受け渡し済み) CHECK (handover = 0 OR (handover = 1 AND status = 1)) | 受け渡しが完了したかどうか |
| created_at | TIMESTAMP | - | 注文作成日時 |
| updated_at | TIMESTAMP | - | 注文更新日時 |
| completed_at | TIMESTAMP | - | 受け渡し完了日時(handoverが「1: 完了」になったとき) |
・payment_methodの候補は確認事項リストにまとめており、確認が取れ次第修正を加える
・completed_atの更新方法は、SQLのトリガーを作り、handover列が更新されたときに時間を書き換えるようにする

products（商品）
| カラム名 | データ型 | 制約 | 説明 |
| :--------- | :----------- | :-------------------------- | :-------------------- |
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 商品1件を区別する番号 |
| name | VARCHAR(30) | NOT NULL, UNIQUE | 商品についている名前 |
| price | INT | NOT NULL | 商品の値段 |
| detail | VARCHAR(255) | NOT NULL | 商品の説明 |
| stock | INT | DEFAULT 0, CHECK (stock >= 0) | 商品の在庫数 |
| created_at | TIMESTAMP | - | データ作成日時 |
| updated_at | TIMESTAMP | - | データ更新日時 |
| deleted_at | TIMESTAMP | - | 商品名を非表示にした日時 |

order_product（注文内容）
| カラム名 | データ型 | 制約 | 説明 |
| :----------------- | :-------- | :-------------------------- | :------------------------ |
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 注文内容を1件ずつ区別する |
| order_id | BIGINT | NOT NULL, FOREIGN KEY | 注文の番号 |
| product_id | BIGINT | NOT NULL, FOREIGN KEY | 注文された商品の番号 |
| quantity | INT | NOT NULL, DEFAULT 1, CHECK (quantity BETWEEN 1 AND 5) | 注文された商品の個数 |
| unit_price | INT | NOT NULL | 注文した時の、その商品1つ分の値段 |
| created_at | TIMESTAMP | - | 注文作成日時 |
| updated_at | TIMESTAMP | - | 注文更新日時 |
| unique_order_product | - | UNIQUE KEY（order_id, product_id） | 同じ注文内で同じ商品が重複して登録されないようにする|
