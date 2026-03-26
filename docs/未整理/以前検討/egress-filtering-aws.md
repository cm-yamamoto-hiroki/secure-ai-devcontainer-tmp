# AWS向けエグレスフィルタリング設計

## 前提：ドメインWhitelistの限界

AWSドメインをホワイトリストに登録することで外部への漏洩を防げるケースと防げないケースがある。

### 防げるケース

- 攻撃者が管理する非AWSのC2サーバーやデータ受信エンドポイントへの通信
- 一般的な外部サービスへの意図しないデータ送信

### 防げないケース

**根本原因: AWSドメインは共有インフラ**

| 手法 | 説明 |
|------|------|
| S3を使った漏洩 | 攻撃者が自分のAWSアカウントにS3バケットを作成。`s3.amazonaws.com` は許可済みなので通過 |
| SQS/SNS/DynamoDB等 | 攻撃者所有のAWSリソースへのAPI呼び出しも同ドメインを使用 |
| Lambda Function URL | `*.lambda-url.{region}.on.aws` で攻撃者が受信エンドポイントを作れる |
| API Gateway | `*.execute-api.{region}.amazonaws.com` も同様 |

---

## 第1層：リソース固有ドメインのWhitelist

ワイルドカードではなく、作成したリソースのドメインを個別に指定することで精度を上げられる。

### 有効なサービス（リソースごとに固有ドメインがある）

| サービス | ドメイン形式 | 粒度 |
|----------|------------|------|
| S3（仮想ホスト形式） | `{bucket}.s3.{region}.amazonaws.com` | バケット単位 |
| API Gateway | `{api-id}.execute-api.{region}.amazonaws.com` | API単位 |
| Lambda Function URL | `{function-id}.lambda-url.{region}.on.aws` | 関数単位 |
| CloudFront | `{distribution-id}.cloudfront.net` | ディストリビューション単位 |
| AppSync | `{api-id}.appsync-api.{region}.amazonaws.com` | API単位 |
| OpenSearch Service | `{domain}.{region}.es.amazonaws.com` | ドメイン単位 |
| ElastiCache | `{cluster}.{id}.cfg.{region}.cache.amazonaws.com` | クラスター単位 |
| RDS / Aurora | `{instance}.{id}.{region}.rds.amazonaws.com` | インスタンス単位 |
| Redshift | `{cluster}.{id}.{region}.redshift.amazonaws.com` | クラスター単位 |
| ECR | `{account-id}.dkr.ecr.{region}.amazonaws.com` | アカウント単位 |
| Cognito | `{user-pool-id}.auth.{region}.amazoncognito.com` | ユーザープール単位 |
| AppRunner | `{id}.{region}.awsapprunner.com` | サービス単位 |
| IoT Core（データエンドポイント） | `{endpoint-id}.iot.{region}.amazonaws.com` | アカウント単位 |
| CodeArtifact | `{domain}-{account-id}.d.codeartifact.{region}.amazonaws.com` | ドメイン単位 |

ECRはアカウントIDがドメインに含まれるため、他アカウントのレジストリへのアクセスをドメインレベルで遮断できる点で特に有効。

### S3の注意点

S3にはURLの形式が2種類あり、パス形式はバケット単位の制御ができない。

```
# 仮想ホスト形式（バケット単位で制御可能）
my-bucket.s3.ap-northeast-1.amazonaws.com

# パス形式（同じドメインになるので制御不可）
s3.amazonaws.com/my-bucket
s3.amazonaws.com/attacker-bucket  ← 同ドメインで通過してしまう
```

---

## 第2層：TLSインスペクション + リクエストボディ解析

ドメインが共有されているサービスはドメインレベルでは区別できないため、リクエストボディを解析するモジュールを追加する。

**前提条件:** TLSインスペクション（SSL Bump）が必要。

### サービス別の解析ポイント

アカウントIDをリクエスト内から抽出できるかどうかで対処方法が異なる。

#### アカウントIDを抽出できる（クロスアカウント通信を遮断可能）

| サービス | ドメイン | 解析対象フィールド | ARN / URL の形式 |
|----------|---------|-----------------|----------------|
| SQS | `sqs.{region}.amazonaws.com` | `QueueUrl` | `https://sqs.{region}.amazonaws.com/{account-id}/{queue-name}` |
| SNS | `sns.{region}.amazonaws.com` | `TopicArn` | `arn:aws:sns:{region}:{account-id}:{topic-name}` |
| Step Functions | `states.{region}.amazonaws.com` | `stateMachineArn` / `executionArn` | `arn:aws:states:{region}:{account-id}:stateMachine:{name}` |
| Secrets Manager | `secretsmanager.{region}.amazonaws.com` | `SecretId`（ARN形式の場合） | `arn:aws:secretsmanager:{region}:{account-id}:secret:{name}` |
| EventBridge | `events.{region}.amazonaws.com` | `EventBusArn`（ARN形式の場合） | `arn:aws:events:{region}:{account-id}:event-bus/{name}` |
| S3（パス形式） | `s3.amazonaws.com` | リクエストパス + `x-amz-expected-bucket-owner` ヘッダー | ヘッダーにアカウントIDが含まれる |
| Lambda（API経由） | `lambda.{region}.amazonaws.com` | URLパス `/2015-03-31/functions/{function-arn}/` | ARN形式であればアカウントIDを含む |
| Glue | `glue.{region}.amazonaws.com` | `DatabaseArn` / `TableArn`（一部API） | `arn:aws:glue:{region}:{account-id}:...` |

#### アカウントIDを抽出できない（リソース名のWhitelistで対処）

| サービス | ドメイン | 解析対象フィールド | 備考 |
|----------|---------|-----------------|------|
| DynamoDB | `dynamodb.{region}.amazonaws.com` | `TableName` | テーブル名のみ |
| Kinesis Data Streams | `kinesis.{region}.amazonaws.com` | `StreamName` | ストリーム名のみ |
| Kinesis Data Firehose | `firehose.{region}.amazonaws.com` | `DeliveryStreamName` | ストリーム名のみ |
| SageMaker Runtime | `runtime.sagemaker.{region}.amazonaws.com` | URLパスのエンドポイント名 | エンドポイント名のみ |
| Bedrock Runtime | `bedrock-runtime.{region}.amazonaws.com` | URLパスのモデルID | モデルIDのみ（AWSが管理するIDなので漏洩リスクは低い） |
| CloudWatch Logs | `logs.{region}.amazonaws.com` | `logGroupName` / `logStreamName` | グループ名・ストリーム名のみ |
| SSM | `ssm.{region}.amazonaws.com` | `Name`（パラメータ名）| パラメータ名のみ |
| Athena | `athena.{region}.amazonaws.com` | `WorkGroup` / クエリ文字列 | ワークグループ名のみ |
| SES（API） | `email.{region}.amazonaws.com` | `Source` / `Destination` | メールアドレスのみ |

### 実装例：Squid + External ACL Helper

```python
# external_acl_helper.py
import sys
import re

ALLOWED_ACCOUNT_ID = "123456789012"

def check_sqs(body):
    match = re.search(r'sqs\.[^/]+\.amazonaws\.com/(\d{12})/', body)
    if match:
        return match.group(1) == ALLOWED_ACCOUNT_ID
    return False

def check_sns(body):
    match = re.search(r'arn:aws:sns:[^:]+:(\d{12}):', body)
    if match:
        return match.group(1) == ALLOWED_ACCOUNT_ID
    return False

for line in sys.stdin:
    body = line.strip()
    if "QueueUrl" in body and check_sqs(body):
        print("OK")
    elif "TopicArn" in body and check_sns(body):
        print("OK")
    else:
        print("ERR")
    sys.stdout.flush()
```

```
# squid.conf
external_acl_type aws_body_check ttl=0 %METHOD %{Content-type} %BODY /path/to/helper.py
acl valid_aws_api external aws_body_check
http_access deny !valid_aws_api
```

### 実装例：Envoy + Lua Filter

```lua
-- envoy_aws_filter.lua
function envoy_on_request_body(request_handle, end_stream)
  local body = request_handle:body():getBytes(0, request_handle:body():length())
  local body_str = tostring(body)

  local account_id = body_str:match("sqs%.[^/]+%.amazonaws%.com/(%d+)/")
  if account_id and account_id ~= "123456789012" then
    request_handle:respond({[":status"] = "403"}, "Forbidden: cross-account access denied")
  end
end
```

---

## アカウントIDを抽出できないサービスの限界と対処

DynamoDB・Kinesis・CloudWatch Logs・SSMなど、アカウントIDがリクエスト内に存在しないサービスはボディ解析単体では自アカウントかどうか判断できない。

| 対処法 | 適用範囲 | 内容 |
|--------|---------|------|
| リソース名Whitelist | プロキシ層 | 許可するテーブル名・ストリーム名・パラメータ名を列挙する |
| VPCエンドポイントポリシー | AWS制御層 | `aws:ResourceAccount` 条件キーで自アカウントのリソースのみ許可 |
| IAMポリシー条件 | AWS制御層 | `aws:ResourceAccount` をIAMポリシーに付与し、クロスアカウントアクセスを禁止 |

VPCエンドポイントポリシーによる制御の方がプロキシ側での解析よりも確実。リソース名Whitelistはあくまで補助的な手段として位置づける。

---

## 推奨構成（多層防御）

```
[第1層] ドメインWhitelist（リソース固有ドメインを個別指定）
  S3バケット / API Gateway / Lambda Function URL / CloudFront
  AppSync / OpenSearch / RDS / ECR / Cognito / AppRunner / IoT Core など
        ↓
[第2層] TLSインスペクション + ボディ解析
  アカウントID抽出可能: SQS / SNS / Step Functions / Secrets Manager / EventBridge / Lambda(ARN)
    → クロスアカウント通信を拒否
  アカウントID抽出不可: DynamoDB / Kinesis / CloudWatch Logs / SSM / SageMaker
    → リソース名Whitelistで補完
        ↓
[第3層] VPCエンドポイントポリシー + IAMポリシー
  aws:ResourceAccount 条件で自アカウント以外を拒否
  第2層で対処できないサービスの補完として機能
```

ドメインベースのフィルタリングは「外堀」に過ぎず、AWSサービスの悪用には複数レイヤーの組み合わせが必要。

---

## 【要確認】IAM Deny による漏洩防止の有効性

以下の内容について社内有識者への確認を推奨する。

### 前提条件

- devcontainerはVPC外（ローカルPC・GitHub Codespaces等）で動作する可能性がある
- そのためVPCエンドポイントポリシーは使えない環境がある
- devcontainerが使用するIAMロールは1つに絞られる

### IAM Deny の設定内容

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "StringNotEquals": {
      "aws:ResourceAccount": "123456789012"
    }
  }
}
```

このポリシーをdevcontainer用IAMロールに付与することで、自アカウント以外のAWSリソースへの操作を拒否する。

### 確認したい挙動

**Q1. SQS/SNS等でメッセージ本文に秘密情報を含むリクエストが他アカウントに送信された場合、IAM Denyによって止まるか？**

想定: 止まる。`aws:ResourceAccount` 条件はAWS IAMがリクエスト処理前に評価するため、ターゲットアカウントのSQSキューに到達する前にDenyが発動する。

**Q2. IAM DenyされたリクエストのパラメータはターゲットアカウントのCloudTrailに記録されるか？**

想定: 記録されない。CloudTrailはサービスが処理したAPIコールを記録するため、IAM DenyによってサービスがリクエストをProcessingしなければターゲットアカウントのCloudTrailには何も残らない。呼び出し元アカウントのCloudTrailには「Denied」として記録される（メッセージ本文は含まれない）。

**Q3. VPC外からのリクエストであっても IAM/SCP の `aws:ResourceAccount` は有効か？**

想定: 有効。IAM評価はAWSサーバーサイドで行われるため、リクエストの送信元がVPC内かどうかに関係なく適用される。
