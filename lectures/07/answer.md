# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：


```text
  # aws_iam_role.chat_lambda will be created
  + resource "aws_iam_role" "chat_lambda" {
      + arn                   = (known after apply)
      + assume_role_policy    = jsonencode(
            {
              + Statement = [
                  + {
                      + Action    = "sts:AssumeRole"
                      + Effect    = "Allow"
                      + Principal = {
                          + Service = "lambda.amazonaws.com"
                        }
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + create_date           = (known after apply)
      + force_detach_policies = false
      + id                    = (known after apply)
      + managed_policy_arns   = (known after apply)
      + max_session_duration  = 3600
      + name                  = "simplechat-chat-lambda-role"
      + name_prefix           = (known after apply)
      + path                  = "/"
      + tags_all              = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + unique_id             = (known after apply)

      + inline_policy (known after apply)
    }

  # aws_iam_role_policy.chat_lambda_bedrock will be created
  + resource "aws_iam_role_policy" "chat_lambda_bedrock" {
      + id          = (known after apply)
      + name        = "bedrock-invoke"
      + name_prefix = (known after apply)
      + policy      = jsonencode(
            {
              + Statement = [
                  + {
                      + Action   = [
                          + "bedrock:InvokeModelWithResponseStream",
                          + "bedrock:InvokeModel",
                        ]
                      + Effect   = "Allow"
                      + Resource = "*"
                    },
                  + {
                      + Action   = "sts:AssumeRole"
                      + Effect   = "Allow"
                      + Resource = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
                    },
                ]
              + Version   = "2012-10-17"
            }
        )
      + role        = (known after apply)
    }

  # aws_iam_role_policy_attachment.chat_lambda_basic will be created
  + resource "aws_iam_role_policy_attachment" "chat_lambda_basic" {
      + id         = (known after apply)
      + policy_arn = "arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole"
      + role       = "simplechat-chat-lambda-role"
    }

  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E3J9EI9NNQAWCF
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-10T08:34:34.110000+00:00 2026/12/10/[$LATEST]c02b74bea5f942d687d65ce817c25c82 Using model: us.amazon.nova-lite-v1:0
2026-12-10T08:34:36.604000+00:00 2026/12/10/[$LATEST]c02b74bea5f942d687d65ce817c25c82 Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、直接AWS環境にアクセスしたり、ログや設定を確認したりすることはできません。しかし、あなたがデプロイの確認を進めるための具体的なステップを以下に示します。\n\n1. **AWS Management Console の確認**:\n    - ログインして、デプロイしたサービスが実行中であることを確認します。\n\n2. **EC2 インスタンス**:\n    - **EC2 ダッシュボード**に移動して、インスタンスが起動中であることを確認します。ステータスチェックも確認します。\n    - インスタンス詳細画面で、システムログとアプリケーションログを確認します。\n\n3. **ECS/EKS**:\n    - **ECS サービス**または**EKS クラスター**に移動し、タスクやポッドが正しく実行されているか確認します。\n    - タスク定義やポッドの詳細を確認し、ログやステータスを確認します。\n\n4. **Elastic Beanstalk**:\n    - **環境の詳細**画面で、環境のステータスが「Green」になっているか確認します。\n    - 環境ログを確認します。\n\n5. **S3 バケット**:\n    - **S3 ダッシュボード**に移動し、必要なファイルがアップロードされているか確認します。\n\n6. **CloudWatch Logs**:\n    - **CloudWatch**に移動して、関連するロググループとログストリームを確認します。\n\n7. **API またはウェブアプリケーションのステータス**:\n    - ブラウザでアプリケーションのURLを開いて正しく表示されているか確認します。\n    - APIの場合は、Postmanやcurlを使用してリクエストを送信し、レスポンスを確認します。\n\n8. **DNS 設定**:\n    - Route 53 や CloudFront などの DNS サービスを確認し、正しく設定されているか確認します。\n\n9. **セキュリティグループとネットワーク ACL**:\n    - セキュリティグループの設定が正しいことを確認します（例：必要なポートが開放されているか）。\n    - ネットワーク ACL の設定も確認します。\n\nこれらのステップを踏むことで、デプロイが成功しているかどうかを判断できるはずです。具体的なエラーメッセージや問題点があれば、それらをもとにさらに詳しく調査することができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 408, "outputTokens": 491, "totalTokens": 899, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-10T08:34:36.606000+00:00 2026/12/10/[$LATEST]c02b74bea5f942d687d65ce817c25c82 REPORT RequestId: 36e1ddc0-aaf1-4997-85cc-2ba8abdd7ead   Duration: 2496.61 ms    Billed Duration: 2497 ms        Memory Size: 128 MB    Max Memory Used: 90 MB
```

- 気づき・疑問：Terraform の plan では作成だけで、Lambda の実行環境、タイムアウト、Bedrock のモデル ID と共有ロールの設定を確認できた。apply 後に認証なしの API 呼び出しは `401` になり、認証前に Lambda は呼ばれないことも確認できた。ログでは Bedrock が応答し、Lambda の実行時間は約 2.5 秒、最大メモリ使用量は 90 MB だった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装
- やったこと：Bedrock のモデルを Nova Lite から Nova Micro に変更し、Terraform の plan と apply を実施した後、Nova Lite に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：Lambda のログで Nova Lite を使い、入力 408 トークン・出力 491 トークン・実行時間 2.49661 秒を確認した。画面の URL は公開されているが、ログインした利用者だけが利用でき、API は Cognito の認証なしでは `401` になった。サインアップは無効で、`allowed_emails` に登録したアドレスだけがログインできる。構成は、CloudFront で画面を配信し、S3 に画面を保存、Cognito で認証、API Gateway が API を受け、Lambda が Bedrock を呼び、CloudWatch Logs にログを保存する。月額は、利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回、1 回 408 入力・491 出力トークンを仮定した。Amazon Bedrock の US East (N. Virginia) の Nova Lite 単価は入力 $0.06/1M トークン、出力 $0.24/1M トークンなので、推論だけで約 $2.85/月になる。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs の利用料と無料利用枠は別途。
- AI ツールを使った箇所と、自分で確かめた範囲：AWS のログイン設定、Terraform の plan・apply、エラーの確認、answer.md の記録を AI に支援してもらった。実際には、アカウントとロール、plan の作成・変更・削除件数、Lambda の設定、apply の結果、`401`、ログのトークン数・実行時間、モデル ID と `No changes` を自分で確認した。
- 気づき・疑問：Terraform の plan を読んでから apply することで、意図しないリソースの削除や変更を防げる。AWS のリソースは Codespaces を停止しても料金が続くため、使い終わったら片付ける必要がある。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。小さいモデルで、同じ機能を低コストに利用できるか確認するため。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` の環境変数 `MODEL_ID` だけが更新された。
- 変更の前後の結果（同じ質問での違い）：変更前は `hello` に対して AWS 環境の確認手順を案内する応答だった。変更後は Nova Micro が `Hello! How can I assist you today?` と返し、Lambda は HTTP 200 で正常に動作した。
- 戻し方と、戻した結果：`model_id` を `us.amazon.nova-lite-v1:0` に戻し、`terraform plan -out=day7.tfplan` と `terraform apply day7.tfplan` を実行した。戻し後の plan は `0 to add, 1 to change, 0 to destroy` で、`aws_lambda_function.chat` の `MODEL_ID` のみが更新された。適用後は `terraform output -raw model_id` が `us.amazon.nova-lite-v1:0` を返し、`terraform plan` は `No changes`になった。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
