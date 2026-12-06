# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E31CENO1K7D4KE`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T01:31:44.896000+00:00 2026/12/06/[$LATEST]de06e178da0e4ffa9713b664f5715dfe Using model: us.amazon.nova-lite-v1:0
2026-12-06T01:31:45.712000+00:00 2026/12/06/[$LATEST]de06e178da0e4ffa9713b664f5715dfe Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いが必要ですか？質問があれば、何なりとお尋ねください。😊"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 25, "totalTokens": 27, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T01:31:45.717000+00:00 2026/12/06/[$LATEST]de06e178da0e4ffa9713b664f5715dfe REPORT RequestId: ebb8831e-e943-456f-ae64-b00be58350b8  Duration: 2911.47 ms    Billed Duration: 3303 ms      Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 391.31 ms
```

- 気づき・疑問：未ログインの API 呼び出しは `401 Unauthorized` になった。Lambda のログでは、`us.amazon.nova-lite-v1:0` による回答生成が成功し、入力2・出力25トークン、実行時間2911.47 ms、最大メモリ使用量90 MBと確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraform でチャットアプリを AWS に初回デプロイし、登録した利用者でログインして「こんにちは」と送信し、回答が返ることを確認した。未認証 API の応答、Lambda のログ、`terraform state list` の一覧を確認し、構成と推論の月額試算をまとめた。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  **動作**

  - 公開 URL の画面でログインし、「こんにちは」に対する日本語の回答を確認した。
  - 演習欄に記録したログの時刻は 2026-12-06 01:31:44〜45 UTC。モデルは `us.amazon.nova-lite-v1:0`、入力2・出力25・合計27トークン、キャッシュ読み書きは0トークンだった。
  - Lambda の実行時間は 2911.47 ms、課金対象時間は 3303 ms、設定メモリは128 MB、最大使用メモリは90 MBだった。

  **公開範囲**

  - 画面の配信自体は CloudFront の HTTPS URL からアクセスでき、未ログインの利用者にはログイン画面が表示される。チャットの利用には認証が必要。
  - `allowed_emails` で指定して作成した利用者がログインできる。Cognito は管理者によるユーザー作成だけを許可しており、利用者自身によるサインアップはできない。
  - チャット API の `POST /chat` は Cognito のトークンを検証する。未ログインの `curl` では `HTTP/2 401` と `Unauthorized` が返った。
  - 画面ファイルを置く S3 バケットは一般公開を禁止し、CloudFront の OAC 経由で読み取る構成になっている。

  **構成**

  `terraform state list` により、次のリソースを確認した。一覧の44件のうち、36件が管理リソース、`data.` で始まる8件は既存情報の参照や ZIP の生成などのデータソースである。

  | 役割 | 確認した主な Terraform リソース |
  |---|---|
  | 画面の配信 | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
  | HTML・JS・CSS と画面設定の保存 | `aws_s3_bucket.website`、`aws_s3_object.index_html`、`aws_s3_object.frontend[...]`、`aws_s3_object.config_js` |
  | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
  | API の入口と認証 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_stage.prod` |
  | アプリの処理 | `aws_lambda_function.chat`、`aws_api_gateway_integration.chat_post`、`aws_lambda_permission.api_gateway` |
  | 実行権限・モデル呼び出しの権限 | `aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`、`aws_iam_role_policy_attachment.chat_lambda_basic` |
  | 実行ログ | `aws_cloudwatch_log_group.chat_lambda` |

  回答生成には Lambda から既存の Amazon Bedrock の Nova Lite を呼び出す。Bedrock 自体を新しい Terraform リソースとして作成したわけではない。Terraform の state 用 S3 バケットは、アプリの画面保存用とは別に、準備用スクリプトで作成している。

  **月額試算（推論のみ、無料利用枠を引く前）**

  - 利用量は講義の例を使った仮定：100人 × 1日10回 × 月20日 = 月20,000回。実際に利用者が100人いるという意味ではない。
  - 1回あたりの量は今回の挨拶の実測値を使用：入力2トークン、出力25トークン。毎回同じ量を使うと仮定する。
  - モデルは Amazon Nova Lite。米国の標準オンデマンドの単価として、入力100万トークンあたり0.06 USD、出力100万トークンあたり0.24 USDを用いる。
  - 入力分：20,000 × 2 ÷ 1,000,000 × 0.06 = **0.0024 USD／月**。
  - 出力分：20,000 × 25 ÷ 1,000,000 × 0.24 = **0.1200 USD／月**。
  - 合計：20,000 × (2 × 0.06 ÷ 1,000,000 ＋ 25 × 0.24 ÷ 1,000,000) = **0.1224 USD／月**。
  - これは短い挨拶と同じトークン量が続くと仮定した参考値で、実際の請求額ではない。質問や回答が長くなった場合、会話履歴を入力に含めた場合は増える。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金、税は含めていない。無料利用枠・クレジットによる控除もしていない。
  - 参照（2026-12-06確認）：[Amazon Bedrock 公式料金ページ](https://aws.amazon.com/bedrock/pricing/)、[AWS 公式記事の Nova Lite の料金例](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)、[AWS Price List API に基づく us-east-1 の価格表（2026-12-05更新、第三者サイト）](https://www.modeleol.com/pricing)。公式記事の掲載単価と第三者価格表の値を照合した。

- AI ツールを使った箇所と、自分で確かめた範囲：Codex に出力の整理、リソースと役割の対応、単価の調査と月額試算、回答の下書きを手伝ってもらった。自分でターミナルのコマンドを実行し、公開 URL でログインして「こんにちは」への回答を確認した。
- 気づき・疑問：画面の URL にアクセスできることと、チャット API を利用できることは別で、API 側でも認証していた。推論の料金は呼び出し回数だけでなく入力・出力のトークン数によって変わり、短い挨拶だけの結果を通常の会話全体の平均とみなすことはできない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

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

- 片付けの状況：済（Terraform で管理する36リソースと、state 保存用 S3 バケットの削除完了）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
  - 削除前に「state に管理中のリソースはありません。」を確認。オブジェクトの過去バージョン9件、削除マーカー4件を削除してから、バケットの削除が完了した。
