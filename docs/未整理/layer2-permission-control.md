# Layer 2: 権限制御

意図しない操作をさせない。

---

## 2-1. コンテナレベルの権限制限

- **非rootユーザー**: `remoteUser: vscode`
- **cap-drop ALL**: Linux capabilitiesを全削除
- **seccompプロファイル**: 危険なsyscall（mount, ptrace, reboot等）をブロック
  - `.devcontainer/seccomp/ai-agent-profile.json`

---

## 2-2. Claude Code permissions

`.claude/settings.json`（プロジェクト固有）:

```json
{
  "permissions": {
    "deny": [
      "Bash(rm -rf /)",
      "Bash(chmod 777 *)",
      "Bash(curl * | bash)",
      "Bash(aws * --profile prd*)",
      "Bash(git push * main)",
      "Bash(git push * master)"
    ],
    "ask": [
      "Bash(aws * delete*)",
      "Bash(aws * remove*)",
      "Bash(aws * terminate*)",
      "Bash(git push *)"
    ]
  }
}
```

---

## 2-3. AWS IAM権限制御

- **STS一時認証情報**: 有効期限1時間、定期ローテーション
- **Permission Boundaries**: エージェント用IAMロールに付与
- **タグベース制御**: `aws:ResourceTag/env = dev` 条件
- **リージョン制限**: `aws:RequestedRegion = ap-northeast-1`

```json
// Permission Boundary（例）
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDevResourcesOnly",
      "Effect": "Allow",
      "Action": ["ec2:*", "s3:*", "lambda:*", "cloudformation:*"],
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:ResourceTag/env": "dev",
          "aws:RequestedRegion": "ap-northeast-1"
        }
      }
    },
    {
      "Sid": "DenyDangerousActions",
      "Effect": "Deny",
      "Action": [
        "iam:CreateUser", "iam:CreateRole", "iam:AttachRolePolicy",
        "organizations:*",
        "sts:AssumeRole"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:ResourceTag/env": "dev"
        }
      }
    }
  ]
}
```

---

## 2-4. Claude Code hooks（PreToolUse）

`.claude/hooks/pre-tool-use/` にフックスクリプトを配置:

- `block-dangerous-commands.sh`: `rm -rf /`, `chmod 777`, `curl | bash` 等をブロック
- `aws-action-validator.sh`: プロファイル指定チェック、本番リソース操作ブロック
