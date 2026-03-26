# Layer 4: 挙動検出

意図しない挙動を検出する。

---

## 4-1. Claude Code hooks（PostToolUse）による操作ログ

`.claude/hooks/post-tool-use/audit-logger.sh` で全ツール実行をJSON構造化ログとして記録:

```json
{
  "timestamp": "2026-03-24T10:15:30Z",
  "agent_session_id": "session-abc123",
  "tool": "Bash",
  "command": "aws s3 ls --profile dev",
  "exit_code": 0,
  "duration_ms": 1500
}
```

---

## 4-2. 異常パターン検出

`.claude/hooks/post-tool-use/anomaly-detector.sh` で以下を検出:

- 短時間に大量のファイル削除（10件/分以上）
- 許可外ドメインへの通信試行（iptablesのdropログ解析）
- 通常と異なるAWS APIの呼び出しパターン
- 大量のデータ読み取り（S3 GetObjectの急増等）

---

## 4-3. AWS CloudTrail + EventBridge

- CloudTrailで全AWS API呼び出しを記録
- EventBridgeルールで以下を検出してSNS通知:
  - IAM関連の操作（権限昇格の試み）
  - 想定外のリージョンでの操作
  - タグなしリソースの作成
  - 大量のリソース操作（バッチ削除等）
