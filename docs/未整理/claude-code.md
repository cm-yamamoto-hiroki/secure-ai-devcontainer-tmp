# Claude Code固有の対策

---

## プロジェクト固有 settings.json

`.claude/settings.json` でsandbox・permissionsを強化:
- `permissions.deny`: 本番AWS操作、破壊的コマンド
- `permissions.ask`: AWS削除操作、git push
- sandbox filesystem/network制限

---

## hooks設計

```
.claude/hooks/
├── pre-tool-use/
│   ├── block-dangerous-commands.sh   # 破壊的コマンドのブロック
│   ├── check-halt-flag.sh            # 異常検出時の全操作停止
│   ├── rate-limit-check.sh           # APIコール頻度チェック
│   └── aws-action-validator.sh       # AWS操作の事前検証
├── post-tool-use/
│   ├── audit-logger.sh               # 全操作のJSON構造化ログ
│   └── anomaly-detector.sh           # 異常パターン検出
└── stop/
    └── session-archive.sh            # セッションログアーカイブ
```

---

## CLAUDE.md（プロジェクト固有）

以下のルールを記述:
- AWSは必ずdevプロファイルを使用
- リソース作成時は必ずタグを付与
- 本番環境のリソースには触れない
- 破壊的操作（delete, terminate）は実行前に確認
