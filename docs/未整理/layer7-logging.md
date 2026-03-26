# Layer 7: ログ管理

ログを残し、後から追跡できるようにする。

---

## 7-1. エージェントセッションID

コンテナ起動時に環境変数 `AGENT_SESSION_ID` を生成。全ログにこのIDを付加。

```bash
export AGENT_SESSION_ID="agent-$(date +%Y%m%d-%H%M%S)-$(head -c 4 /dev/urandom | xxd -p)"
```

---

## 7-2. 構造化ログ

全ログをJSON形式で統一。必須フィールド:

| フィールド | 内容 |
|---|---|
| `timestamp` | ISO 8601 |
| `agent_session_id` | セッションID |
| `layer` | 生成元レイヤー（L1〜L7） |
| `action` | 実行されたアクション |
| `target` | 対象リソース |
| `result` | 成功/失敗/ブロック |
| `detail` | 追加情報 |

---

## 7-3. ログ保管

- ローカル: `logs/` ディレクトリ（Git管理外）
- リモート: S3 + Object Lock（WORM）で改ざん不可能な保管
- 検索: CloudWatch Logs Insights でリアルタイム検索
- 保持期間: 90日（要検討）

---

## 7-4. Claude Code履歴連携

```bash
# hooks/stop/session-archive.sh
# セッション終了時にログをS3にアップロード
```
