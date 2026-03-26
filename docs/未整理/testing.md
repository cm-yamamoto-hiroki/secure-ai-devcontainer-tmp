# 検証方法

各レイヤーの制御をMakefileから実行可能なテストで確認する。

```makefile
# Layer 0: 基盤
test-user:            ## whoami != root を確認
test-capabilities:    ## capsh --print で不要なcapabilitiesがないことを確認
test-resources:       ## stress-ng でCPU/Memory上限到達を確認

# Layer 1: 秘密保護
test-egress-block:    ## 許可外ドメインへのcurlがブロックされることを確認
test-secret-files:    ## .env, ~/.aws/credentials が存在しないことを確認
test-pre-commit:      ## 秘密情報入りファイルのコミットがブロックされることを確認

# Layer 2: 権限
test-seccomp:         ## 禁止syscallがブロックされることを確認
test-aws-dev-only:    ## 本番タグのリソースへの操作がAccessDeniedになることを確認
test-aws-tag:         ## タグなしリソース作成がブロックされることを確認

# Layer 3: レート
test-rate-limit:      ## 高頻度API呼び出しがブロックされることを確認
test-budget:          ## Budget設定が有効であることを確認

# Layer 4: 検出
test-anomaly:         ## 既知の異常パターン（大量削除等）が検出されることを確認
test-log-format:      ## ログがJSON構造化形式であることを確認

# Layer 5: 停止
test-halt:            ## halt flagファイル作成後に操作がブロックされることを確認

# Layer 7: ログ
test-log-fields:      ## 必須フィールド（timestamp, agent_session_id等）が記録されていることを確認
```
