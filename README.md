# 公開用 Web アプリケーション構築手引書

このディレクトリは、[frontend](../../../frontend) と [backend](../../../backend) で構成されるWebアプリケーションを AWS 上へデプロイするための CloudFormation 一式です。
この手引書では、frontend と backend を ECS Fargate 上で 1 つの Web アプリケーションとして公開する手順を説明します。
CloudFormation の `FrontendSourceRepositoryUrl` / `BackendSourceRepositoryUrl` には、CodeBuild が参照するソースコードの GitHub リポジトリ URL を指定します。

> frontend と backend は別のサービスを立ち上げる前提となっています。frontend と backend を 1 つのサービスで実現する構成は、single_service ブランチを参照してください。

## このテンプレートで作成するもの

- ネットワーク
  - VPC (10.1.0.0/16)
  - Public / Private Subnet 各 2 個
  - NAT Gateway 各 AZ 1 個
  - ALB (`cicd-alb`) と HTTP Listener (80)
- アプリ実行基盤
  - ECS Cluster (`ecs-cluster`)
  - ECS TaskDefinition (`webapp-frontend-task`, `webapp-backend-task`)
  - ECS Service (`frontend-task-service`, `backend-task-service`, 作成タイミングを切替可能)
  - ECS Service Discovery (`backend.cicd.local`)
- イメージ管理
  - ECR リポジトリ (`cicd/frontend`, `cicd/backend`)
- デプロイ基盤
  - CodeBuild プロジェクト (`frontend-build-deploy`, `backend-build-deploy`)

## 構成図

![AWS system architecture](image/aws-system-architecture.png)

## 事前に理解しておくこと

1. 公開先は ALB の HTTP URL です。Route53 や HTTPS はこのテンプレートに含めていません。
2. frontend と backend は別 TaskDefinition / 別 Service として動作し、frontend から backend は ECS Service Discovery (`backend.cicd.local`) で接続します。
3. 初回デプロイは 2 段階です。先にインフラだけ作成し、その後にコンテナイメージを push してから ECS Service を有効化します。
4. `FrontendSourceRepositoryUrl` と `BackendSourceRepositoryUrl` は必須です。frontend と backend のソースコードが入った GitHub リポジトリ URL を指定してください。
5. `CreateTaskRoles=true` にすると、ECS 用 IAM ロールをこのスタックで自動作成します。
6. このテンプレートが作成する CodeBuild プロジェクトには、buildspec 実行用の既定環境変数は自動登録されません。ただし、付属の GitHub Actions ワークフローを使う場合は、各リポジトリ側の設定値が CodeBuild 起動時に override で渡されます。

## 公開前の準備

以下を用意してください。

1. AWS CLI が利用できること
2. デプロイ先 AWS アカウントへアクセスできるプロファイルがあること
3. frontend / backend の GitHub リポジトリが存在すること
4. それぞれのリポジトリ直下に buildspec.yml があり、CodeBuild から実行できること
5. CodeBuild 実行時に使う環境変数を、GitHub Actions または CodeBuild 側で渡せること

この README では、frontend 用と backend 用の 2 つの GitHub リポジトリを使って公開デプロイする前提で説明します。

## 推奨手順

### 0. 先に変数を決める

bash 例です。

```bash
AWS_PROFILE="test"
AWS_REGION="ap-northeast-1"
STACK_NAME="cicd-current-env"
FRONTEND_REPO_URL="https://github.com/<your-org-or-user>/<frontend-repo>.git"
BACKEND_REPO_URL="https://github.com/<your-org-or-user>/<backend-repo>.git"
```

接続確認:

```bash
aws sts get-caller-identity --profile "$AWS_PROFILE" --region "$AWS_REGION"
```

### 1. 先にインフラだけ作成する

最初は VPC、ALB、ECS Cluster、TaskDefinition、ECR、CodeBuild までを作成し、ECS Service はまだ作りません。
この段階で、後続の GitHub Actions / CodeBuild から ECR へ初回 push ができる状態になります。

```bash
aws cloudformation deploy \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --stack-name "$STACK_NAME" \
  --template-file cloudformation/current-env.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    CreateTaskRoles=true \
    CreateEcrRepositories=true \
    CreateCodeBuildProjects=true \
    FrontendSourceRepositoryUrl="$FRONTEND_REPO_URL" \
    BackendSourceRepositoryUrl="$BACKEND_REPO_URL" \
    CreateService=false
```

作成確認:

```bash
aws cloudformation describe-stacks \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --stack-name "$STACK_NAME" \
  --query "Stacks[0].StackStatus" \
  --output text
```

### 1.5 CodeBuild に渡す環境変数を確認する

このテンプレートで作成される CodeBuild プロジェクトは、GitHub リポジトリと buildspec の参照先までは設定されますが、buildspec が参照する値そのものは別の経路で渡す必要があります。

このリポジトリに含まれる frontend / backend の GitHub Actions ワークフローを使う場合は、`.env.<env>` と GitHub Environment Variables / Secrets に設定した値が、CodeBuild 起動時に override で渡されます。

そのため通常の学習手順では、CodeBuild プロジェクト側へ手動で環境変数を登録しなくても構いません。手動で CodeBuild を実行する場合だけ、CodeBuild 側の Environment variables に同等の値を設定してください。

最低限必要な値は次の通りです。

- frontend 用 CodeBuild プロジェクト
  - `AWS_REGION`: デプロイ先リージョン
  - `ECR_CONTAINER_NAME`: `cicd/frontend`
  - `ECS_CLUSTER_NAME`: `ecs-cluster`
  - `ECS_SERVICE`: `frontend-task-service`
- backend 用 CodeBuild プロジェクト
  - `AWS_REGION`: デプロイ先リージョン
  - `ECR_CONTAINER_NAME`: `cicd/backend`
  - `ECS_CLUSTER_NAME`: `ecs-cluster`
  - `ECS_SERVICE`: `backend-task-service`

補足:

- `RELEASE_TAG` は未指定なら `latest` が使われます。
- `AWS_ACCOUNT_ID` は未指定でも buildspec 内で `sts get-caller-identity` から補完されます。
- `DEPLOY_ENV` は主にログ出力用です。
- frontend / backend 側の README には、GitHub Actions から渡すために必要な `.env.<env>` と GitHub Variables / Secrets の説明があります。

### 2. frontend / backend の初回 CD を実行する

この段階では、ECR リポジトリと CodeBuild プロジェクトが存在します。
そのため、GitHub Actions または CodeBuild から frontend / backend のイメージを ECR へ push できます。

buildspec は ECS Service の有無を確認してから `aws ecs update-service` を実行するため、初回は Service が存在しなくても ECR push までで正常終了します。

確認例:

```bash
aws ecr describe-images \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --repository-name cicd/frontend

aws ecr describe-images \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --repository-name cicd/backend
```

少なくとも、frontend と backend の両方に image が push されていることを確認してください。

### 3. ECS Service を有効化する

イメージが ECR に入ったら、同じスタックへ再度 deploy して ECS Service を作成します。

```bash
aws cloudformation deploy \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --stack-name "$STACK_NAME" \
  --template-file cloudformation/current-env.yaml \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    CreateTaskRoles=true \
    CreateEcrRepositories=true \
    CreateCodeBuildProjects=true \
    FrontendSourceRepositoryUrl="$FRONTEND_REPO_URL" \
    BackendSourceRepositoryUrl="$BACKEND_REPO_URL" \
    CreateService=true
```

Service 確認:

```bash
aws ecs describe-services \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --cluster ecs-cluster \
  --services frontend-task-service backend-task-service
```

公開 URL 確認:

```bash
aws cloudformation describe-stacks \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --stack-name "$STACK_NAME" \
  --query "Stacks[0].Outputs[?OutputKey=='AlbDnsName'].OutputValue" \
  --output text
```

出力された ALB の URL に HTTP でアクセスし、公開したい Web アプリケーションが表示されることを確認します。

### 4. 2 回目以降のデプロイ

ECS Service 作成後は、GitHub Actions / CodeBuild から `aws ecs update-service --force-new-deployment` を実行できるようになります。
以後は、frontend / backend の更新にあわせてコンテナを再デプロイする運用です。

### 5. 検証や利用が終わったら削除する

課金停止のため、不要になったら stack を削除します。

```bash
aws cloudformation delete-stack \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --stack-name "$STACK_NAME"
```

このテンプレートで作成した ECR は `EmptyOnDelete: true` を設定しているため、リポジトリ内にイメージが残っていても stack 削除時にあわせて削除されます。

削除状態の確認:

```bash
aws cloudformation wait stack-delete-complete \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --stack-name "$STACK_NAME"
```

削除完了後に、一覧から消えていることを確認したい場合:

```bash
aws cloudformation list-stacks \
  --profile "$AWS_PROFILE" \
  --region "$AWS_REGION" \
  --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE DELETE_FAILED DELETE_IN_PROGRESS \
  --query "StackSummaries[?StackName=='$STACK_NAME']"
```

## よくある注意点

- `CreateEcrRepositories=true` は、このテンプレートで ECR を新規作成する場合に使います。既存 ECR を使うなら false にしてください。
- frontend / backend イメージは、既定でデプロイ先アカウント配下の `cicd/frontend:latest` と `cicd/backend:latest` を参照します。
- 別タグで運用したい場合は `FrontendImageTag` / `BackendImageTag` を上書きしてください。
- 既存 IAM ロールを使う場合は `CreateTaskRoles=false` にして、`EcsTaskExecutionRoleName` / `EcsTaskRoleName` を指定してください。
- CodeBuild の Source には GitHub URL を使っています。**private repository を使う場合は、CodeBuild 側に GitHub 認証を登録しないと `authentication required for primary source` エラーが発生します。** 次の手順で解消します。

  ```bash
  # 1) GitHub PAT（repo スコープ読み取り権限付き）を登録
  aws codebuild import-source-credentials \
    --profile "$AWS_PROFILE" \
    --region "$AWS_REGION" \
    --server-type GITHUB \
    --auth-type PERSONAL_ACCESS_TOKEN \
    --token "$GITHUB_PAT"

  # 2) frontend / backend 各プロジェクトの Source 認証を OAUTH に更新
  aws codebuild update-project \
    --profile "$AWS_PROFILE" \
    --region "$AWS_REGION" \
    --name frontend-build-deploy \
    --source "type=GITHUB,location=$FRONTEND_REPO_URL,buildspec=buildspec.yml,auth={type=OAUTH}"

  aws codebuild update-project \
    --profile "$AWS_PROFILE" \
    --region "$AWS_REGION" \
    --name backend-build-deploy \
    --source "type=GITHUB,location=$BACKEND_REPO_URL,buildspec=buildspec.yml,auth={type=OAUTH}"
  ```

  PAT は GitHub の Settings → Developer settings → Personal access tokens から発行します。`repo` スコープのみ付与すれば十分です。
- CodeBuild プロジェクトを単体で手動実行する場合は、buildspec 用の環境変数が必要です。付属の GitHub Actions ワークフローを使う場合は、各リポジトリ側の `.env.<env>` と GitHub Variables / Secrets から渡されます。
- 同名リソースが既に存在する AWS アカウント / リージョンでは、名前衝突で作成に失敗する可能性があります。
