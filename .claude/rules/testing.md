---
paths:
  - "tests/**/*.php"
---

# テスト規約

詳細は README.md の「コーディング規約 > テスト」セクションを参照。

- 新機能には Feature テスト（`tests/Feature/`）を書く
- テストメソッド名は `test_` プレフィックスを付けた snake_case（例: `test_coach_can_create_course`）
- テスト実行は `./vendor/bin/sail test`（Sail 経由）
