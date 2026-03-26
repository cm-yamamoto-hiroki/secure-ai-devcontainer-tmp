# Layer 3: レート制限

意図した操作をさせすぎない。

---

## 3-1. コンテナリソース制限

```yaml
# docker-compose.yml
services:
  devcontainer:
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 4G
          pids: 200
    tmpfs:
      - /tmp:size=1G
```

---

## 3-2. APIコール制限

Claude Code PreToolUseフックでAPIコール頻度を記録・制限:

```bash
# hooks/pre-tool-use/rate-limit-check.sh
# /tmp/api-call-log にタイムスタンプを記録
# 直近N分間のコール数が閾値を超えたらブロック
```

**検討ポイント**:
- 閾値の設定: 通常の開発作業でのAPI呼び出し頻度をベースラインとして測定する必要がある
- サービス別の制限: AWSのサービスAPIスロットリングとは別に、エージェント側でも制限をかけるか

---

## 3-3. AWS コスト制限

- AWS Budgets でアラート設定（日次/月次）
- 閾値超過時に SNS → Lambda → IAMポリシー変更（deny all）で自動停止
- `make aws-budget-check` でコスト状況を確認可能にする
