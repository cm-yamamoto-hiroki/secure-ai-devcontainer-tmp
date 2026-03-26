# DevContainer構成

```
.devcontainer/
├── devcontainer.json          # メイン設定
├── Dockerfile                 # ベースイメージ + セキュリティ設定
├── docker-compose.yml         # リソース制限 + ネットワーク設定
├── scripts/
│   ├── setup-network.sh       # iptables ホワイトリスト設定
│   ├── setup-aws-creds.sh     # STS一時認証取得・注入
│   └── health-check.sh        # コンテナ状態監視
└── seccomp/
    └── ai-agent-profile.json  # seccompプロファイル
```

---

## devcontainer.json

```jsonc
{
  "name": "Secure AI Dev Environment",
  "dockerComposeFile": "docker-compose.yml",
  "service": "devcontainer",
  "remoteUser": "vscode",
  "features": {
    "ghcr.io/devcontainers/features/git:1": {},
    "ghcr.io/devcontainers/features/aws-cli:1": {},
    "ghcr.io/devcontainers/features/python:1": { "version": "3.12" }
  },
  "postCreateCommand": "bash .devcontainer/scripts/setup-network.sh",
  "runArgs": [
    "--cap-drop=ALL",
    "--security-opt", "seccomp=.devcontainer/seccomp/ai-agent-profile.json"
  ]
}
```

---

## docker-compose.yml

```yaml
services:
  devcontainer:
    build:
      context: .
      dockerfile: Dockerfile
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 4G
          pids: 200
    tmpfs:
      - /tmp:size=1G
```
