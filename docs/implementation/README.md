# 実装設計

各レイヤーの具体的な実装手段（技術・ツール・構成・検証方法）をまとめる。
前提・目標は [../security-design.md](../security-design.md) を参照。

## レイヤー別

- [Layer 1: 秘密保護](./layer1-secret-protection.md) / [対策](./layer1-countermeasures.md)
- [Layer 2: 権限制御](./layer2-permission-control.md)
- [Layer 3: レート制限](./layer3-rate-limiting.md)
- [Layer 4: 挙動検出](./layer4-anomaly-detection.md)
- [Layer 5: 挙動停止](./layer5-emergency-stop.md)
- [Layer 6: 原因修正](./layer6-incident-response.md)
- [Layer 7: ログ管理](./layer7-logging.md)

## 横断的

- [DevContainer構成](./devcontainer.md)
- [Claude Code固有の対策](./claude-code.md)
- [検証方法](./testing.md)
