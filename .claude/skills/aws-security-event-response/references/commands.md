# コマンド集

`${...}` は実際の値に置き換える。**[変更]** の付いたものは、承認を得てから実行する。

目次: 1. 証拠保全 / 2. CloudTrail の検索 / 3. 封じ込め / 4. ログの状態 / 5. 影響調査 / 6. KMS の復旧

## 1. 証拠保全

```bash
# 保存先(Git リポジトリの外)
umask 077
EVIDENCE_DIR="${HOME}/aws-incident-$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "${EVIDENCE_DIR}" && echo "${EVIDENCE_DIR}"

# IAM の全体像(ユーザー、ロール、ポリシー)
aws iam get-account-authorization-details > "${EVIDENCE_DIR}/iam.json"

# 認証情報レポート(生成に数秒かかる。State が COMPLETE になってから取得する)
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text \
  | python3 -c 'import base64, sys; sys.stdout.buffer.write(base64.b64decode(sys.stdin.read()))' \
  > "${EVIDENCE_DIR}/credential-report.csv"

# インスタンスの設定
aws ec2 describe-instances --region "${REGION}" --instance-ids "${INSTANCE_ID}" \
  > "${EVIDENCE_DIR}/${INSTANCE_ID}.json"
```

シェル変数は別のシェルに引き継がれない。コマンドごとにシェルが変わる環境では、表示された保存先のパスを直接書く。

```bash
# [変更] アタッチされた全 EBS ボリュームのスナップショット
aws ec2 create-snapshots --region "${REGION}" \
  --instance-specification "InstanceId=${INSTANCE_ID}" \
  --description "incident evidence"
```

## 2. CloudTrail の検索

`lookup-events` の制約:

- 直近 90 日の管理イベントだけが対象。S3 オブジェクトの読み取りなどのデータイベントは出ない
- リージョンごとに検索する。IAM などのグローバルサービスは `us-east-1` に記録される
- 検索条件は 1 回に 1 つだけ

証跡が S3 や CloudTrail Lake にあるなら、期間の長い調査にはそちらを使う。証跡がなく、イベント履歴全体を保存するときは、下の例から `--lookup-attributes` の行を外す(件数が多いと時間がかかる)。

```bash
# 有効な全リージョンで検索する
# KEY は AccessKeyId / Username / EventName / ResourceName など
for r in $(aws ec2 describe-regions --query 'Regions[].RegionName' --output text); do
  aws cloudtrail lookup-events --region "$r" \
    --lookup-attributes "AttributeKey=${KEY},AttributeValue=${VALUE}" \
    --start-time "${START_TIME}" \
    --output json > "${EVIDENCE_DIR}/cloudtrail-${VALUE}-$r.json" \
    || echo "$r: 取得に失敗(未確認として扱う)"
done
```

各イベントの `CloudTrailEvent` は JSON 文字列で、`sourceIPAddress`、`userAgent`、`errorCode`、`userIdentity` を含む。`errorCode` があるものは失敗した試行なので、成功した操作と分けて報告する。

| 目的 | EventName |
| --- | --- |
| ログの妨害 | `StopLogging` `DeleteTrail` `UpdateTrail` `PutEventSelectors` `DeleteFlowLogs` `DeleteDetector` `UpdateDetector` |
| 永続化 | `CreateUser` `CreateAccessKey` `CreateLoginProfile` `UpdateLoginProfile` `CreateRole` `UpdateAssumeRolePolicy` `AttachUserPolicy` `AttachRolePolicy` `PutUserPolicy` `PutRolePolicy` `CreateSAMLProvider` `CreateOpenIDConnectProvider` `PutRule` |
| 横展開 | `AssumeRole` `GetSessionToken` `GetFederationToken` `ConsoleLogin` |
| シークレットの読み取り | `GetSecretValue` `BatchGetSecretValue` `GetParameter` `GetParameters` `GetParametersByPath` |
| KMS | `ScheduleKeyDeletion` `DisableKey` |
| リソースの作成と設定変更 | `RunInstances` `ModifyInstanceMetadataOptions` |
| 外部への権限付与 | `PutBucketPolicy` `PutKeyPolicy` `CreateGrant` `ModifySnapshotAttribute` `ModifyImageAttribute` |
| EKS のアクセス | `CreateAccessEntry` `UpdateAccessEntry` `AssociateAccessPolicy` |

Lambda のイベント名には `CreateFunction20150331` のように日付が付くため、`EventName` ではなく `AttributeKey=EventSource,AttributeValue=lambda.amazonaws.com` で探す。

## 3. 封じ込め

AWS の封じ込めランブックを使う場合は、パラメーターを確認してから組み立てる。

```bash
# RUNBOOK は AWSSupport-ContainIAMPrincipal / AWSSupport-ContainEC2Instance / AWSSupport-ContainS3Resource
aws ssm describe-document --region "${REGION}" --name "${RUNBOOK}" \
  --query 'Document.Parameters[].[Name,DefaultValue,Description]'

# [変更] 実行(DryRun=true で結果を確認し、承認後に false にする)
aws ssm start-automation-execution --region "${REGION}" \
  --document-name "${RUNBOOK}" --parameters "file://${PARAMETERS_JSON}"
aws ssm get-automation-execution --region "${REGION}" \
  --automation-execution-id "${EXECUTION_ID}"
```

手動で行う場合:

```bash
# キーの所有者、状態、最終利用を確認
aws iam get-access-key-last-used --access-key-id "${ACCESS_KEY_ID}"
aws iam list-access-keys --user-name "${USER_NAME}"

# サービス固有の認証情報(Bedrock の長期 API キーなど)の確認
aws iam list-service-specific-credentials --user-name "${USER_NAME}"

# [変更] サービス固有の認証情報の無効化(戻し方: --status Active)
aws iam update-service-specific-credential --user-name "${USER_NAME}" \
  --service-specific-credential-id "${CREDENTIAL_ID}" --status Inactive

# [変更] アクセスキーの無効化(戻し方: --status Active)
aws iam update-access-key --user-name "${USER_NAME}" \
  --access-key-id "${ACCESS_KEY_ID}" --status Inactive

# [変更] ユーザーの全操作を拒否(戻し方: detach-user-policy)
# GetSessionToken で発行済みの一時認証情報にも効く
aws iam attach-user-policy --user-name "${USER_NAME}" \
  --policy-arn arn:aws:iam::aws:policy/AWSDenyAll
```

ロールのセッションの取り消しでは、実行時点より前に発行されたセッションをすべて拒否する。コンソールの「アクティブなセッションを取り消す」と同じ方式。

```bash
# 同名のポリシーがあると上書きされるため、先に確認する
aws iam list-role-policies --role-name "${ROLE_NAME}"

# [変更] ロールのセッションの取り消し(戻し方: delete-role-policy)
NOW="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
aws iam put-role-policy --role-name "${ROLE_NAME}" \
  --policy-name AWSRevokeOlderSessions \
  --policy-document "{
    \"Version\": \"2012-10-17\",
    \"Statement\": [{
      \"Effect\": \"Deny\",
      \"Action\": \"*\",
      \"Resource\": \"*\",
      \"Condition\": {\"DateLessThan\": {\"aws:TokenIssueTime\": \"${NOW}\"}}
    }]
  }"
```

- 取り消し後に引き受け直したセッションには効かない。攻撃者がまだロールを引き受けられるなら、信頼ポリシーか引き受け元も塞ぐ
- サービスにリンクされたロールのセッションは取り消せない
- IAM Identity Center の許可セットから作られたロールは、Identity Center 側で取り消す

```bash
# 隔離前のセキュリティグループを記録(戻すときに使う)
aws ec2 describe-instances --region "${REGION}" --instance-ids "${INSTANCE_ID}" \
  --query 'Reservations[].Instances[].NetworkInterfaces[].[NetworkInterfaceId,Groups[].GroupId]'

# [変更] ルールを持たない隔離用セキュリティグループに付け替え(ENI ごとに実行)
aws ec2 modify-network-interface-attribute --region "${REGION}" \
  --network-interface-id "${ENI_ID}" --groups "${ISOLATION_SG_ID}"
```

- 新しいセキュリティグループには全許可のアウトバウンドルールが付くため、隔離用では削除しておく
- 追跡中の既存の接続は、付け替えても切れないことがある。止めるには下のネットワーク ACL を使う
- Auto Scaling グループに属する場合は、異常と判定されて終了されないよう、先にグループから切り離す

```bash
# 現在のルールを記録し、空いている最小の番号を選ぶ(番号の小さいルールが優先)
aws ec2 describe-network-acls --region "${REGION}" \
  --filters "Name=association.subnet-id,Values=${SUBNET_ID}"

# [変更] サブネットに出入りする IPv4 通信を拒否(戻し方: delete-network-acl-entry)
# 同じ ACL を使う全サブネットの全インスタンスに影響する
# IPv6 を使うサブネットでは、別の番号で --ipv6-cidr-block ::/0 のルールも加える
for direction in --ingress --egress; do
  aws ec2 create-network-acl-entry --region "${REGION}" --network-acl-id "${NACL_ID}" \
    "$direction" --rule-number "${RULE_NUMBER}" --protocol=-1 \
    --rule-action deny --cidr-block 0.0.0.0/0
done
```

## 4. ログの状態

```bash
# 証跡の一覧と、記録中かどうか
aws cloudtrail describe-trails
aws cloudtrail get-trail-status --region "${TRAIL_HOME_REGION}" --name "${TRAIL_NAME}" \
  --query '{IsLogging:IsLogging,LatestDeliveryTime:LatestDeliveryTime,Error:LatestDeliveryError}'

# GuardDuty の状態(全リージョン)
for r in $(aws ec2 describe-regions --query 'Regions[].RegionName' --output text); do
  if ! ids="$(aws guardduty list-detectors --region "$r" --query 'DetectorIds[]' --output text)"; then
    echo "$r: 確認に失敗"
  elif [ -z "$ids" ]; then
    echo "$r: 無効(ディテクターなし)"
  else
    echo "$r:"
    # Features で保護プランごとの有効・無効も確認する
    aws guardduty get-detector --region "$r" --detector-id "$ids" \
      --query '{Status:Status,Features:Features[].[Name,Status]}' --output json
  fi
done

# 証跡がデータイベントを記録しているか
aws cloudtrail get-event-selectors --region "${TRAIL_HOME_REGION}" --trail-name "${TRAIL_NAME}"

# VPC フローログの一覧
aws ec2 describe-flow-logs --region "${REGION}"

# [変更] 停止された証跡の再開
aws cloudtrail start-logging --region "${TRAIL_HOME_REGION}" --name "${TRAIL_NAME}"
```

## 5. 影響調査

```bash
# サービス別の日次コスト(API 呼び出しは有料。End の日付は含まれない)
aws ce get-cost-and-usage --region us-east-1 \
  --time-period "Start=${START_DATE},End=${END_DATE}" \
  --granularity DAILY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE Type=DIMENSION,Key=REGION

# バケットのバージョニング、サーバーアクセスログ、バックアップの復旧ポイント
aws s3api get-bucket-versioning --bucket "${BUCKET_NAME}"
aws s3api get-bucket-logging --bucket "${BUCKET_NAME}"
aws backup list-recovery-points-by-resource --region "${REGION}" \
  --resource-arn "${RESOURCE_ARN}"

# 全リージョンの EC2 インスタンス
for r in $(aws ec2 describe-regions --query 'Regions[].RegionName' --output text); do
  echo "== $r"
  aws ec2 describe-instances --region "$r" \
    --query 'Reservations[].Instances[].[InstanceId,InstanceType,State.Name,LaunchTime]' \
    --output text
done

# IAM Access Analyzer(アナライザーがなければ、外部アクセスの検出結果も出ない)
aws accessanalyzer list-analyzers --region "${REGION}"
aws accessanalyzer list-findings-v2 --region "${REGION}" --analyzer-arn "${ANALYZER_ARN}"
```

## 6. KMS の復旧

```bash
# 状態の確認(PendingDeletion なら DeletionDate までに取り消す)
aws kms describe-key --region "${REGION}" --key-id "${KEY_ID}" \
  --query 'KeyMetadata.{State:KeyState,DeletionDate:DeletionDate}'

# [変更] 削除予約の取り消し。キーは無効のままなので、続けて有効化する
aws kms cancel-key-deletion --region "${REGION}" --key-id "${KEY_ID}"
aws kms enable-key --region "${REGION}" --key-id "${KEY_ID}"
```
