# お菓子神社管理App

## 実装したい機能

- 会計管理
  - 支出と収入を入力したら、自動でRocket Chatに通知する
- 当番管理
  - 当番表の管理ができ、一周したら自動でスケジュール登録する
  - 会計報告時に次の人にメンションできると良さそう

## DB設計

### 会計管理 account_statement

- id
- deposit
- withdrawal
- description
- created_at
- updated_at

### 会計報告 account_report

- id
- reporter
- reported_at

### お菓子当番 duty_roster

- id
- employee_id
- display_name
- sort
