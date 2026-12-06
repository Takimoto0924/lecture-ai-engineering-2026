# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行： `Plan: 36 to add, 0 to change, 0 to destroy.`

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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
               + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::801829805030:role/simplechat-shared-bedrock"
               }
          }

          + ephemeral_storage (known after apply)

          + logging_config (known after apply)

          + tracing_config (known after apply)
     }
     ```

- STEP 4 の apply の最後の行： `Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`

- STEP 4 の `cloudfront_distribution_id`： `EARM6J5KX9L8K`

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：

     ```text
     HTTP/2 401 
     content-type: application/json
     content-length: 26
     date: Sun, 06 Dec 2026 12:54:28 GMT
     x-amz-apigw-id: H9soyHYfoAMECFw=
     x-amzn-requestid: a39d3665-595a-4d9e-9c2f-b73dfd94efda
     access-control-allow-origin: *
     access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
     x-amzn-errortype: UnauthorizedException
     x-cache: Error from cloudfront
     via: 1.1 ba0d7e0aec51e190ceeebe124fd29d24.cloudfront.net (CloudFront)
     x-amz-cf-pop: SIN3-P4
     x-amz-cf-id: 9SKE_Qt5zPtT9hEVaXyXoTQwkJTX1Owhys5REH_0glmgIhyDjoMY7g==
     ```

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

     ```text
     2026-12-06T12:55:29.004000+00:00 2026/12/06/[$LATEST]966dc90d66f844d9ae9890c63c57809b Using model: us.amazon.nova-lite-v1:0
     2026-12-06T12:55:29.807000+00:00 2026/12/06/[$LATEST]966dc90d66f844d9ae9890c63c57809b Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？何か質問があれば、遠慮なく聞いてくださいね。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 29, "totalTokens": 31, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
     2026-12-06T12:55:29.810000+00:00 2026/12/06/[$LATEST]966dc90d66f844d9ae9890c63c57809b REPORT RequestId: a12269f1-3ebd-4deb-a59b-2985b3f7c316    Duration: 2638.69 ms    Billed Duration: 2989 ms        Memory Size: 128 MB        Max Memory Used: 90 MB  Init Duration: 350.14 ms
     ```

- 気づき・疑問：
     - Terraform の plan によって、実際にリソースを作成する前に、変更内容やアクセス権限を確認できる点が便利だと感じた。
     - 認証トークンやパスワードが漏洩すると、不正アクセスや意図しない料金の発生につながる可能性があるため、ログや GitHub への提出内容にも注意を払う必要があると感じた。
     - 複数人で同じ AWS 環境を管理する場合、Terraform の同時実行による競合をどのように防ぐのか疑問に思った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装

- やったこと：
  - Terraform が管理するリソースとそれぞれの役割を整理した。
  - ログに記録されたトークン数をもとに、月額推論費用を試算した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作： 演習の記録を参照。
  - 公開範囲： 演習の記録を参照。
  - 構成
    - CloudFront：画面の配信
    - S3：画面ファイルの保存
    - Cognito：利用者の認証
    - API Gateway：API の入口
    - Lambda：アプリケーションの処理
    - Bedrock：回答の生成
    - CloudWatch Logs：ログの保存
  - 月額試算
     - 使用モデル：`us.amazon.nova-lite-v1:0`
     - 利用者数：100 人
     - 1 人あたりの質問数：1 日 10 回
     - 月間利用日数：20 日
     - 月間質問数：100 × 10 × 20 = 20,000 回
     - 1 回あたりの入力トークン数：2
     - 1 回あたりの出力トークン数：29
     - 入力単価：0.06 ドル / 100 万トークン
     - 出力単価：0.24 ドル / 100 万トークン
     - 月額入力費用：20,000 × 2 × 0.06 / 1,000,000 = 0.0024 ドル
     - 月額出力費用：20,000 × 29 × 0.24 / 1,000,000 = 0.1392 ドル
     - 月額推論費用：0.1416 ドル

  無料利用枠は考慮していない。また、Lambda、API Gateway、CloudFront、S3、CloudWatch Logs などの利用料金は含んでいない。

- AI ツールを使った箇所と、自分で確かめた範囲：
  - ChatGPT を用いて、月額費用の計算方法や記録内容を整理した。
  - リソースの一覧、ログのトークン数、Bedrock の料金単価は自分で確認した。

- 気づき・疑問：
  - 月額試算について、今回は短い質問のログを用いて試算したため、実際には質問や会話履歴の長さに応じて費用が増加すると考えられる。
  - LLM の推論費用のみを試算したが、利用者数が増加したときにどのサービスの費用が支配的になるのか疑問に思った。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - `terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。
  - モデルの変更によって、回答内容や実行時間にどのような違いが生じるのかを確認するため。

- plan の差分（最後の行と、変わるリソース）： `Plan: 0 to add, 1 to change, 0 to destroy.`

     ```text
     Changes to Outputs:
     ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
     ```


- 変更の前後の結果（同じ質問での違い）：
  - 変更前（Nova Lite）
    - 入力トークン数：13
    - 出力トークン数：512
    - 実行時間：2928.34 ms
  - 変更後（Nova Micro）
    - 入力トークン数：13
    - 出力トークン数：512
    - 実行時間：4132.28 ms

- 戻し方と、戻した結果：
  - `terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` に戻し、`terraform plan` で差分を確認した後、`terraform apply` を実行する。
  - `terraform output model_id` で確認すると、元のモデルに戻っていた。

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

- 片付けの状況： 済 

- `terraform destroy` の最後の行： `Destroy complete! Resources: 36 destroyed.`

- state 用のバケットの削除： `バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
