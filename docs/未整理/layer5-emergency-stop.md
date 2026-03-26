# Layer 5: 挙動停止

意図しない挙動を停止する。

---

## 5-1. halt flag方式

Layer 4の異常検出が `/tmp/agent-halt` を作成 → PreToolUseフックが存在チェック → 全操作ブロック

```bash
# hooks/pre-tool-use/check-halt-flag.sh
if [ -f /tmp/agent-halt ]; then
  echo "異常検出により操作を停止中。管理者に連絡してください。"
  exit 1
fi
```

---

## 5-2. コンテナ停止

- ホスト側監視プロセスが異常検出 → `docker stop` / ECS StopTask
- EventBridge → Lambda → コンテナ停止の自動化

---

## 5-3. AWS緊急遮断

- AWS SCP（Service Control Policy）でOU単位の即時遮断（Organizations使用時）
- IAMポリシーの即時変更（deny all）
- `make emergency-stop` で手動実行も可能
