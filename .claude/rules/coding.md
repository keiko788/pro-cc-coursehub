---
paths:
  - "app/**/*.php"
---

# コーディング規約

詳細は README.md の「コーディング規約」「設計方針」セクションを参照。

## 既存コードとの関係

既存コードには規約から外れた箇所がある（`$request->validate()` の直書き、`CoachCourseController::store` などの Fat Controller）。
**新規コード・修正箇所では既存の書き方を真似ず、以下の規約に従う。** 依頼範囲外の既存コードは勝手にリファクタリングしない。

## 命名

- 変数名・メソッド名は camelCase、テーブル名・カラム名は snake_case
- Controller 名は単数形 + Controller（例: CourseController）

## バリデーション

- Controller ではバリデーションに Form Request（`app/Http/Requests/`）を使用する。`$request->validate()` は使わない

## Controller / Service

- Controller は薄く保ち、リクエスト受付・認可・レスポンス返却に専念する
- 複数モデルにまたがる処理や複雑なビジネスロジックは `app/Services/` の Service クラスに切り出す（例: EnrollmentService）

## 認可

- リソースのアクセス制御は Policy で実装し、Controller で `$this->authorize()` を呼ぶ
- 新しい Policy は `AuthServiceProvider` に登録する

## モデル

- モデルのリレーションは戻り値の型を付けて明示的に定義する

## エラーハンドリング

- Blade 画面ではリダイレクトでエラーを返し、結果はフラッシュメッセージで通知する

## イベント

- 重要なドメインイベントは Event/Listener パターンで実装し、`EventServiceProvider` に登録する

## テスト

- 新機能には Feature テスト（`tests/Feature/`）を書く。テストの規約は `.claude/rules/testing.md` を参照
