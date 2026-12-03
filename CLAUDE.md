# CourseHub

オンライン学習プラットフォーム。コーチがコースを作成し、受講生が学習・進捗管理する。

## 技術スタック

- PHP 8.2（Sail runtime。composer.json の制約は ^8.1）
- Laravel 10
- MySQL 8.0
- Laravel Sail（Docker 開発環境）
- Blade + Tailwind CSS

## 開発環境

コマンドはすべて Sail 経由で実行する（ホストの `php` / `composer` を直接使わない）。

```bash
./vendor/bin/sail up -d              # 起動
./vendor/bin/sail artisan migrate    # マイグレーション
./vendor/bin/sail artisan db:seed    # シーディング
./vendor/bin/sail test               # テスト
```

## ユーザーロール

`users.role`（enum）で管理する。

- admin: 管理者
- coach: コーチ（コース作成）
- student: 受講生

## コース構造

```
Course > Chapter > Lesson > Quiz > Question > Option
```

- Course 1—n Chapter 1—n Lesson 1—1 Quiz 1—n Question 1—n Option
- Lesson → Quiz はモデル上 `HasOne` だが、`quizzes.lesson_id` に unique 制約はなく、DB 側では 1 対 1 が保証されていない（アプリ側で担保する）
- Chapter / Lesson / Question は `order` カラムで並び順を管理
- 親を削除すると子も cascade 削除される
- 受講関連: Enrollment（受講登録）、LessonProgress（レッスン進捗）、Submission（クイズ提出）

## コーディング規約・設計方針

README.md の「コーディング規約」「設計方針」を参照。
Claude 向けの補足ルールは `.claude/rules/` にある（coding.md / testing.md / git.md）。

## テスト

新機能の実装には Feature テストを追加する。詳細は `.claude/rules/testing.md` を参照。
