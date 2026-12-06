# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-effac75680c1e592c9ade15b92"
- STEP 4 の `cloudfront_distribution_id`："E1R5VK4YHE0HJ5"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T02:47:04.903000+00:00 2026/12/05/[$LATEST]e8f1a8920b494389b91ade077e25b09f Using model: us.amazon.nova-lite-v1:0  
2026-12-05T02:47:05.679000+00:00 2026/12/05/[$LATEST]e8f1a8920b494389b91ade077e25b09f Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いが必要ですか？質問や話したいことがありましたら、どうぞお知らせください。元気に過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 35, "totalTokens": 37, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}  
2026-12-05T02:47:05.684000+00:00 2026/12/05/[$LATEST]e8f1a8920b494389b91ade077e25b09f REPORT RequestId: 586153db-d166-4acd-a3a0-1c01ab8d3ce7  Duration: 2565.34 ms     Billed Duration: 2913 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 346.67 ms
```

- 気づき・疑問：
  - 未認証の `curl` リクエストでは `HTTP/2 401`（`UnauthorizedException`）が返り、Lambda のログにも記録が残らなかったことから、Lambda が起動する前の API Gatewayで認証チェックが行われ、不正リクエストの実行コストが抑えられていることが確認できた。
  - Lambda の初回実行ログには `Init Duration: 346.67 ms` が記録されており、全体の実行時間（`2565.34 ms`）の中にコールドスタートの初期化時間が含まれていることが分かった。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
  - Terraform による `simplechat` のインフラ構築（STEP 3〜4）と、CloudFront 公開 URL からのログイン・チャット動作確認、未認証 API へのアクセス検証、CloudWatch Logs の確認（STEP 5）を完了した。
  - ログのトークン数と Amazon Bedrock の単価をもとに、月額推論コストの試算を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：`2026-12-05T02:47:04Z` に `us.amazon.nova-lite-v1:0` で応答を確認。入力 2 トークン / 出力 35 トークン、実行時間 2565.34 ms（Init 346.67 ms）、使用メモリ 90 MB / 128 MB。
  - 公開範囲：CloudFront のログイン画面 URL は誰でも閲覧可能だが、サインアップ機能はなく `allowed_emails` 登録済みユーザーのみログイン可。未認証時は `HTTP/2 401` となり実行不可。
  - 構成：画面配信に CloudFront（画面を配信）と S3（画面ファイルを保存）、認証に Cognito（利用者を認証）、API 呼び出しに API Gateway（トークンを検証）・Lambda（アプリの処理）・Bedrock（回答を生成：Nova Lite / `us-east-1`）を対応づけ、ログは CloudWatch Logs に出力する構成。
  - 月額試算：月 20,000 回（100 人 × 10 回 × 20 日）、ログ実績（入力 2・出力 35 トークン）、`nova-lite` 単価（入力 $0.00006 / 出力 $0.00024 per 1K tokens）で試算すると、1 回あたり $0.00000852、推論月額は 約 $0.17（約 26 円）。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI ツールを使った箇所：Terraform の記述やコマンド手順の整理、CloudWatch Logs の数値をもとにした月額推論コストの計算検算・文章整形に活用した。
  - 自分で確かめた範囲：Terraform 適用後の CloudFront URL からのログイン・チャット応答、未認証リクエスト時の `HTTP/2 401` 応答、CloudWatch Logs 上のトークン数・実行時間・メモリ使用量の実測値を確認した。
- 気づき・疑問：
  - 今回のログでは入力 2 トークン・出力 35 トークンと短く、月 20,000 回でも推論コストは約 $0.17（約 26 円）と非常に安価だったが、会話履歴を含めて入力トークンが増えた場合や、呼び出すモデルを変更した場合にコストがどの程度変動するかを疑問に思った。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - `terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。
  - モデルを変更することで、同じ質問に対する回答内容や応答時間、トークン使用量にどのような違いが出るかを比較するため。
- plan の差分（最後の行と、変わるリソース）：
  - 変わるリソース：`aws_lambda_function.chat`
  - plan の最後の行：`Plan: 0 to add, 1 to change, 0 to destroy`
- 変更の前後の結果（同じ質問での違い）：
  - Nova Lite（変更前）：日本語でRAGについて説明したが、回答の途中で終了した。ログでは `outputTokens: 512`、処理時間は約5.1秒、`stopReason: max_tokens` だった。
  - Nova Micro（変更後）：同様に日本語でRAGについて説明したが、回答の途中で終了した。ログでは `outputTokens: 512`、処理時間は約4.5秒、`stopReason: max_tokens` だった。
  - 両モデルとも出力トークン数が512で、`max_tokens` によって回答が途中で終了している。今回の実行結果では、Nova Microの処理時間が約0.6秒短かった。
- 戻し方と、戻した結果：
  - `terraform.tfvars` の `model_id` を `us.amazon.nova-micro-v1:0` から `us.amazon.nova-lite-v1:0` に戻した。
  - 再度 `terraform plan` を実行し、Lambda関数の環境変数 `MODEL_ID` が Nova Micro から Nova Lite に戻ることを確認した。
  - `terraform apply` 後のログで `Using model: us.amazon.nova-lite-v1:0` と表示され、Nova Liteに戻ったことを確認した。
  - 戻した後の実行結果は`outputTokens: 512`、処理時間は約5.1秒、`stopReason: max_tokens` だった。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

- 接続先と、使ったモデル：
  - 接続先：`https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`
  - 使用モデル：`gemini-3.5-flash-lite`

- API の仕様（認証・リクエストとレスポンスの形）：
  - 認証にはAPIキーを使用し、`x-goog-api-key` ヘッダーで渡した。
  - リクエストは `contents`、`parts`、`generationConfig` を使用した。
  - 会話履歴の `assistant` をGemini API用の `model` に変換した。
  - レスポンスは `candidates[0].content.parts[0].text` から取得した。

- API キーの渡し方：
  - AWS Secrets Managerに保存したAPIキーをLambdaから取得し、HTTPリクエストのヘッダーに設定した。
  - TerraformでLambdaの実行ロールにSecrets Managerの読み取り権限を追加した。

- 観測した失敗と、その原因・修正の根拠：
  - Terraform実行時にAWS認証情報が取得できないエラーが発生した。
  - AWS CLIで使用していた `lecture-practical-ai-engineering` プロファイルをTerraformでも使用するように設定し、解消した。

- 動作の結果（Lambda のログなど）：
  - Lambdaのログで `Using model: gemini-3.5-flash-lite` を確認した。
  - Gemini APIから `candidates` を含むレスポンスを受信し、RAGについての回答を取得した。
  - Lambdaの実行時間は約5.05秒だった。ただし、`finishReason: MAX_TOKENS` となり、出力上限512トークンに達したため回答は途中で終了した。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - planの最後の行：Plan: 0 to add, 1 to change, 1 to destroy.
  - Using model: us.amazon.nova-lite-v1:0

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

- 片付けの状況：済 
- `terraform destroy` の最後の行：Plan: 0 to add, 0 to change, 36 to destroy.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-アカウント ID-us-east-1 を削除しました。
