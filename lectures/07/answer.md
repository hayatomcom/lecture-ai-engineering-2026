# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：ARN内の12桁の番号を伏せた。

```text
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
- STEP 4 の `cloudfront_distribution_id`："E2VSH1NAW88TVD"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-06T23:13:26.442000+00:00 2026/12/06/[$LATEST]2b3959d2147c4908b5b9dcc47fe9e6ac Using model: us.amazon.nova-lite-v1:0
2026-12-06T23:13:27.249000+00:00 2026/12/06/[$LATEST]2b3959d2147c4908b5b9dcc47fe9e6ac Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話したいことがありましたら、どうぞお気軽にお話しくださいね。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 33, "totalTokens": 35, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T23:13:27.262000+00:00 2026/12/06/[$LATEST]2b3959d2147c4908b5b9dcc47fe9e6ac REPORT RequestId: 4ef577e3-df66-4398-a77f-52df3096c125    Duration: 2675.39 ms    Billed Duration: 3051 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 374.80 ms
```

- 気づき・疑問：Duration 2675.39msとBilled Duraion 3051msに差があるのはなぜか。CloudFront、API Gateway、Lambda、Bedrockの料金を個別に試算する場合、どの項目が支配的になるか。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：Nova LiteからNova Microに変更して同じ質問「こんにちは」で比較し、その後Nova Liteに戻した
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作
    - モデル：us.amazon.nova-lite-v1:0
    - 時刻：2026-12-06 23:13:27 UTC
    - 入力/出力トークン数：入力2 / 出力33
    - 実行時間：2675.39ms (課金対象時間：3051ms)
  - 公開範囲
    - 画面のURLはブラウザから開けるが、ログインできるのは`allowed_emails`に登録された利用者で`allowed_account_ids`を正しく持っているユーザーだけ。
    - 未ログインでAPIを呼ぶと、401と返す。
    - サインアップは無効で、許可された利用者のみログインできる。
  - 構成
    - 画面の配信：CloudFront(aws_cloudfront_distribution.website)
    - 画面ファイルの保存：S3(aws_s3_bucket.website, aws_s3_object.index_html / .config / .fronted["..."])
    - 利用者の認証：Cognito(aws_cognito_user_pool.chatbot, aws_cognito_user_pool_client.chatbot)
    - APIの入り口：API Gateway(aws_api_gateway_rest_api.chatbot, 
aws_api_gateway_resource.chat, 
aws_api_gateway_method.chat_post ,
aws_api_gateway_integration.chat_post, 
aws_api_gateway_authorizer.cognito, 
aws_api_gateway_stage.prod)
    - アプリの処理：Lambda(aws_lambda_function.chat)
    - 回答の生成：Bedrock(aws_iam_role_policy.chat_lambda_bedrock)
    - ログ：CloudWatch Logs(aws_cloudwatch_log_group.chat_lambda)
  - 月額試算
    - 1ヶ月の質問数：利用者50人 × 1日5回 × 20日 = 5000回 / 月
    - モデル：us.amazon.nova-lite-v1:0
    - 1回のトークン数：新しい入力2、出力33
    - 1回の会話は5往復とする(会話継続でそれまでの会話も入力に含まれる)：5000回 / 5 = 1000回 / 月
    - k回目の入力 = 今回の質問 2 + それまでの質問 2 × (k-1) + それまでの回答 33 × (k-1) = 35k-33
    - 1会話(5往復)のトークン数：入力合計 360 / 出力合計 165(出力は33で固定)
    - 単価：入力 $0.06 / 出力 $0.34 (100万トークンあたり)
    - 推論の月額 = 1000 × (360 × 0.06 + 165 × 0.24) / 1000000 = $0.0612 / 月
- AI ツールを使った箇所と、自分で確かめた範囲：terraform.tfvarsのモデルを手動で変えるだけなので、コーディングエージェントを活用しなかった。ターミナルのログを自分で確認した。
- 気づき・疑問：会話が累積される場合、入力は往復を重ねるほど増え、合計では往復数の2乗に近い勢いで膨らむとわかった。概算をしないと、トークン費が莫大になる可能性があることを実感した。実際のClaudeやGPTなどの汎用チャットの場合では、入力上限がいくつに設定されているのか気になった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`terraform.tfvars` の `model_id` を変更。モデルによる回答と推論料金の違いを比較するため。
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：Plan: 0 to add, 1 to change, 0 to destroy.
  - 変更されたリソースブロック

 ```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }
  ```

- 変更の前後の結果（同じ質問での違い）：
  - 回答の形式・質は変わらなかった。
    - 変更前：「こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話したいことがありましたら、どうぞお気軽にお話しくださいね。」
    - 変更後：「こんにちは！今日はどんなことを考えていらっしゃいますか？何かお手伝いできることがあれば、ぜひ教えてください。」
  - 使ったメモリも90MBで変わらなかった。
  - 推論料金が変わった
    - Nova Microの単価：入力 $0.035 / 出力 $0.14 (100万トークンあたり)
    - usage：入力 2 / 出力 30
    - k回目の入力 = 今回の質問 2 + 質問 2 × (k-1) + 回答30 × (k-1) = 34k - 32
    - 1回の会話で入力合計 350 / 出力合計 150
    - 推論の月額 = 1000 × (350 × 0.035 + 150 × 0.14) / 1000000 = $0.03325
    - これはNova Liteの月額はNova Microの1.84倍にあたる
- 戻し方と、戻した結果：
  - 戻し方：`terraform.tfvars`の`model_id `を`us.amazon.nova-lite-v1:0`に手動で戻し、plan確認後にapplyした。
  - 戻した結果：
    - `terraform show -no-color day7.tfplan | sed`の結果：Plan: 0 to add, 1 to change, 0 to destroy.
    - 変更ブロック：

```text
# aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
        tags                           = {}
        # (32 unchanged attributes hidden)

      ~ environment {
          ~ variables = {
              ~ "MODEL_ID"                = "us.amazon.nova-micro-v1:0" -> "us.amazon.nova-lite-v1:0"
                # (1 unchanged element hidden)
            }
        }

        # (3 unchanged blocks hidden)
    }
```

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

- 片付けの状況：実施した（12/14）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-************-us-east-1 を削除しました。
