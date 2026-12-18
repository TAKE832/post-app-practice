## テーブル定義書

posts（投稿）
| カラム名 | データ型 | 制約 | 説明 |
| :---------- | :----------- | :-------------------------- | :-------------------------- |
| id | BIGINT | PRIMARY KEY, AUTO_INCREMENT | 投稿を1件ずつ区別するの番号 |
| user_id | BIGINT | NOT NULL, FOREIGN KEY | 誰の投稿か |
| category_id | BIGINT | NOT NULL, FOREIGN KEY | 投稿が属するカテゴリ |
| title | VARCHAR(255) | NOT NULL | 投稿の題名 |
| content | TEXT | NOT NULL | 投稿の本文 |
| created_at | TIMESTAMP | - | 投稿が作成された日時 |
| updated_at | TIMESTAMP | - | 投稿が更新された日時 |
