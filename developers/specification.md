# 設計&方針

## 方針

- Rails一本のモノリスアプリとして作る
- 見た目は凝らない
- テストをできるだけ書く
- Docker（docker-compose）を使って環境をまとめる
- フロントのJSフレームワークにはStimulusJSを使う
- トピックブランチ切って作業してmasterにPR作ってマージする
  - [開発フローについて](https://github.com/czc-dev/Ordering-system/wiki/workflow)を参照

#### Rails一本のモノリスアプリとして作る

- View : slim
- 基本的にRails wayに沿う

#### 見た目は凝らない

- CSSフレームワークのBulmaのスタイルから特に変えない
  - 変えてはいけない、という訳ではない (将来的には改善していきたい)

#### テストをできるだけ書く

- RSpecを用いて書く
- request spec（ `GET /patients` へのアクセス時にどういう挙動をするか）というテストに限って書く

#### Docker（docker-compose）を使って環境をまとめる

- 本番環境および開発環境の構築を省力化する

## 設計（Model）

### `Patient` （患者）

- 患者の情報を持つModel
  - 生年月日 `birth`
  - 性別を表す識別子 `gender_id`
  - 名前 `name`
- `患者 : オーダー` は `1 : 多` の関係にある

年齢は `Patient#age` より `birth` から計算させるようにしている。

性別は `Patient#gender` より `gender_id` から `0 => '他', 1 => '男', 2 => '女'` として返す。
初期値を指定しなかった場合、 `gender_id` は `0` となる。

### `Order` （オーダー）

- オーダーの情報を持つModel
  - キャンセルされているかを表す識別子 `canceled`
  - 予定完了日時 `may_result_at`
  - 状態を表す識別子 `status_id`
- `患者` に従属
- `オーダー : 検査` は `1 : 多` の関係にある

オーダーの状態は `Order#status` より `status_id` から `0 => '未完了', 1 => '完了'` として返す。
初期値を指定しなかった場合、 `status_id` は `0` となる。

### `Exam` （検査）

- オーダーに追加されている検査の情報を持つModel
  - キャンセルされているかを表す識別子 `canceled`
  - 状態を表す識別子 `status_id`
  - 緊急かどうかを表す識別子 `urgent`
  - 検体情報 `sample`
  - 判定結果 `result`
- `検査詳細` `オーダー` に従属

検査の状態は `Exam#status` より `status_id` から `0 => '予約未', 1 => '予約済', 2 => '採取済', 3 => '結果未', 4 => '結果済', 5 => '評価済'` として返す。
初期値を指定しなかった場合、 `status_id` は `0` となる。

### `ExamItem` （検査詳細）

- 検査自体の詳細情報を持つModel
  - 略称 `abbreviation`
  - 正式名称 `formal_name`
- `検査セット` に従属
- `検査詳細 : 検査` は `1 : 多` の関係にある
- `検査詳細 : 検査セット` は `多 : 多` の関係にある

### `ExamSet` （検査セット）

- 検査詳細をグルーピングするためのModel
  - セット名 `set_name`
- `検査詳細` に従属
- `検査セット : 検査詳細` は `多 : 多` の関係にある

`ExamItem` と `ExamSet` は中間テーブル `combinations` により結合している。

### `Employee` （従業員）

- 従業員情報を持つModel
  - 名前 `fullname`
  - ユーザー名（システムにログインするためのもの） `username`
  - パスワード（ハッシュ化） `password_digest`
- `従業員 : ログ` は `1 : 多` の関係にある

