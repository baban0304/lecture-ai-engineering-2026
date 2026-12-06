# 第7回 解答

## 演習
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
- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E7I0O3EWC9Y3J`

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T05:53:44.351000+00:00 2026/12/02/[$LATEST]fed6087d88ef43e086b5cc89c5aa85d9 Using model: us.amazon.nova-lite-v1:0
2026-12-02T05:53:45.020000+00:00 2026/12/02/[$LATEST]fed6087d88ef43e086b5cc89c5aa85d9 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどのようなお手伝いをしましょうか？質問や話したいことがあれば、遠慮なく教えてくださいね。元気ですか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 32, "totalTokens": 34, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T05:53:45.031000+00:00 2026/12/02/[$LATEST]fed6087d88ef43e086b5cc89c5aa85d9 REPORT RequestId: 39074e1a-d1f5-442a-859c-bacaf37638e0 Duration: 2506.59 ms     Billed Duration: 2860 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 352.65 ms
```

- 気づき・疑問：
- 気づき：仮パスワードでログインする先は、AWS の画面ではなく、自分でデプロイしたアプリ（CloudFront の URL）だった。AWS へのログイン（SSO）と、アプリへのログイン（Cognito）は別の仕組みだとわかった。
- 気づき：質問は毎回短いのに、ログの入力トークン数は 2 → 43 → 105 → 331 → 406 と増えていた。それまでの会話が毎回まとめて送られているためで、会話が長くなるほど 1 回あたりの費用が上がる。
- 疑問：時間をおいて作業に戻ったとき、今日デプロイしたチャットアプリにまた簡単につながるのかがわからない。Codespaces を開き直したあと、同じ手順でもう一度ちゃんと呼び出せるのか（AWS へのログインや Terraform の設定をどこからやり直す必要があるのか）が謎。
---
## 宿題
### 基礎
進んだところ：基礎まで（演習 STEP 5 までの結果を 4 つの観点で記録）
#### 動作
Lambda のログ（`aws logs tail`、2026-12-02）で、1 つの会話として 5 回質問した記録を確かめた。

| 回 | 時刻（日本時間） | 入力トークン | 出力トークン | 実行時間（Duration） |
|---|---|---|---|---|
| 1 | 14:53:44 | 2 | 32 | 2,506.59 ms（Init Duration 352.65 ms あり） |
| 2 | 14:54:03 | 43 | 53 | 685.43 ms |
| 3 | 14:54:38 | 105 | 218 | 1,284.72 ms |
| 4 | 14:55:02 | 331 | 61 | 868.68 ms |
| 5 | 14:55:27 | 406 | 98 | 858.26 ms |
| 平均 | | 177.4 | 92.4 | 924.27 ms（1 回目を除く 4 回） |

- 使ったモデル：5 回とも `Using model: us.amazon.nova-lite-v1:0`（設定どおり）
- `stopReason` は 5 回とも `end_turn`（回答は途中で切れていない）
- メモリ：設定 128 MB に対して、使用は 90〜91 MB
- ログの時刻は UTC なので、9 時間足して日本時間にした

ログから読み取ったこと：

- 1 回目だけ `Init Duration` があり、実行時間が長い。起動の時間が加わったため（コールドスタート）と考えられる
- 各回の入力トークンは「前回の入力 ＋ 前回の出力 ＋ 新しい質問」とほぼ一致した（例：2 回目は 2 ＋ 32 ＋ 約 9 ＝ 43）。会話を続けると、それまでの会話が入力に積み上がる
- 出力が 218 トークンと最も多い 3 回目が、起動を除くと最も長かった。5 回だけなので、傾向としての記録にとどめる

#### 公開範囲

| 対象 | 誰が使えるか | 確かめた方法 |
|---|---|---|
| 画面の URL | URL を知っていれば誰でもログイン画面までは表示できる。その先は `allowed_emails` のアドレスでログインした人だけ | ブラウザで開いて確認 |
| API | ログイン済みで Cognito のトークンを持つ人だけ。トークンなしで直接呼ぶと 401 が返る | `curl` の結果（`HTTP/2 401`、`x-amzn-errortype: UnauthorizedException`） |
| サインアップ | 誰もできない。画面に登録の入口がなく、Cognito も管理者だけがユーザーを作れる設定 | 画面の確認と、`terraform state show aws_cognito_user_pool.chatbot` の `allow_admin_create_user_only = true` |

- ログインしないとできないこと：質問を送って回答を得ること
- ログインしなくてもできること：ログイン画面を表示すること
- 401 は API Gateway が Cognito のトークンを確かめて返しており、Lambda は呼ばれない。画面を通さずに API を直接呼んでも使えない
- まとめると、画面のファイルは公開、チャットの機能は認証の内側にある

#### 構成

`terraform state list` の結果（`data.` の 8 行を除く 36 個。apply の `36 added` と一致）を、役割ごとに振り分けた。

| 役割 | あたるリソース | 数 |
|---|---|---|
| 画面の配信（CloudFront） | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` | 2 |
| 画面ファイルの保存（S3） | `aws_s3_bucket.website` と設定 3 つ（`_cors_configuration`、`_policy`、`_public_access_block`）、`aws_s3_object` 4 つ（`index_html`、`config_js`、`frontend[...]` の css と js） | 8 |
| 利用者の認証（Cognito） | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` | 3 |
| API の入口（API Gateway） | `aws_api_gateway_*` の 17 個（`rest_api`、`resource`、`method`、`integration`、`authorizer`、`deployment`、`stage` など） | 17 |
| アプリの処理（Lambda） | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` | 3 |
| 回答の生成（Bedrock） | `aws_iam_role_policy.chat_lambda_bedrock` | 1 |
| ログ（CloudWatch Logs） | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` | 2 |

- Bedrock そのもののリソースは作っていない。あるのは、Lambda が Bedrock を呼ぶ権限と、Lambda の環境変数 `MODEL_ID` だけ
- `aws_api_gateway_authorizer.cognito` は API Gateway 側のリソースだが、Cognito のトークンを確かめる役目で、認証にも関わる
- `aws_iam_role_policy_attachment.chat_lambda_basic` は、名前から Lambda がログを書くための権限と読んで、ログに振り分けた
- `data.` の 8 行は既存の情報を読むだけの定義で、作成数には入らない
- このほかに、state を保存する S3 バケットが 1 つある（スクリプトで作成。Terraform の管理外）

#### 月額試算

推論の月額：約 0.66 ドル

| 項目 | 値 | 出自 |
|---|---|---|
| 1 か月の質問数 | 20,000 回（100 人 × 1 日 10 回 × 20 日） | 仮定 |
| 1 回あたりの入力トークン | 177.4 | 実測（自分のログ 5 回の平均） |
| 1 回あたりの出力トークン | 92.4 | 実測（同上） |
| 入力単価 | 0.06 ドル／100 万トークン | Amazon Bedrock の料金ページ（Amazon Nova Lite、2026-12-02 確認） |
| 出力単価 | 0.24 ドル／100 万トークン | 同上 |

計算：

- 入力：20,000 × 177.4 × 0.06 ÷ 1,000,000 ＝ 約 0.21 ドル
- 出力：20,000 × 92.4 × 0.24 ÷ 1,000,000 ＝ 約 0.44 ドル
- 合計：約 0.66 ドル／月

前提と注意：

- 1 つの会話が 5 回程度で終わる想定。会話が長くなると入力が積み上がるので、金額は上がる
- 出力はトークン数が入力の約半分だが、単価が 4 倍なので、金額では出力のほうが大きい
- Lambda、API Gateway、CloudFront、S3、CloudWatch Logs の料金は含んでいない
- 無料利用枠を引く前の金額

#### AI ツールを使った箇所と、自分で確かめた範囲

- AI（Claude）を使った箇所：ログの読み取りと表への整理、リソースの役割ごとの振り分け、月額の計算式の整理、この記録の文章の下書き
- 自分で確かめた範囲：コマンドの実行（`terraform state list`、`aws logs tail`、`curl`、`terraform state show`）、料金ページでの単価の確認、ブラウザでのログイン画面の確認

#### 気づき・疑問

- 入力トークンが会話のたびに積み上がるのを数字で見て驚いた
---
### 実装 の記録

- 変更したところと理由：
  - 変更したところ：`simplechat/lambda/index.py` の 195 行目、`"maxTokens": 512` を `"maxTokens": 100` に変えた（変更は 1 行だけ。`git diff` で確認）
  - 理由：回答の長さの上限がどう効くか見たかった

- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：`aws_lambda_function.chat` の 1 つだけ（`updated in-place`）

  ```
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-02T05:29:13.023+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "7uaiFiAydQlVmxDSWCRaOZ6fUOMpjQ31cub5opyk1gw="
        tags                           = {}
    }
  ```

  - `.tf` ファイルは変えていないが、`index.py` の中身が変わったので `source_code_hash` が変わった。削除や置き換えは出なかった

- 変更の前後の結果（同じ質問での違い）：
  - 質問：「クラウドのメリットを5つ、理由つきで説明して」。毎回「会話をクリア」を押してから送った

  | 項目 | 変更前（512） | 変更後（100） |
  |---|---|---|
  | inputTokens | 15 | 15 |
  | outputTokens | 498 | 100 |
  | 届いたメリットの数 | 5 つ | 1 つ目の途中まで |
  | 回答の終わり方 | 5 つ目のあと、まとめの一文「…魅力的な選択肢となっています。」で終わった | 1 つ目「コスト効率が高い」の説明の途中、「…ネットワーク機器、そして物理」で切れた |

  - 変更による違い：回答の長さ。変更後は `outputTokens` が上限と同じ 100 で、上限に達して打ち切られたと読める。「5つ」と頼んだのに 1 つ目の途中で止まった
  - 変更とは関係がないと考えられる違い：書き出しの文と、メリットの順番（変更前の 1 つ目は「柔軟性と拡張性」、変更後は「コスト効率が高い」）。同じ質問でも回答は毎回変わるので、文章ではなく長さとトークン数で比べた

- 戻し方と、戻した結果：
  - 戻し方：`git restore ../lambda/index.py` でファイルを戻し、`git diff` で変更が残っていないことを確かめた。そのあと変更のときと同じく `terraform plan -out=day7.tfplan`、`terraform apply day7.tfplan` を実行した
  - plan の結果：`Plan: 0 to add, 1 to change, 0 to destroy.`。変わるのは `aws_lambda_function.chat` だけで、`source_code_hash` は `7uai…` から最初の値 `97za…` に戻った
  - 戻した結果：同じ質問で `inputTokens` 15、`outputTokens` 512。回答は 5 つ目のメリット「自動更新とメンテナンス」の説明の途中、「これにより、ユーザーは最新」で切れた
  - 読み取り：100 を超えて 5 つ目まで出たので、上限は 100 ではなくなっている。一方で `outputTokens` が上限と同じ 512 なので、今回は元の上限に達して打ち切られた。変更前（498）は上限の手前で書き終えていたので、この質問は 512 でぎりぎりの長さだったと考えられる
  - 最後に `terraform plan` を実行し、`No changes.` を確かめた

#### AI ツールを使った箇所と、自分で確かめた範囲

- AI（Claude）を使った箇所：変更する場所の候補の整理、手順の説明、plan とログの読み方の説明、この記録の文章の下書き
- 自分で確かめた範囲：`index.py` の書き換え、コマンドの実行（`git diff`、`terraform plan`、`terraform apply`、`git restore`、`aws logs tail`）、アプリでの質問の送信と 3 回分の回答の確認

#### 気づき・疑問

- 気づき：`maxTokens` は「短くまとめて」という指示ではなく、書く量を打ち切るだけの上限だった。上限を 100 にしても、AI は同じ調子で前置きから書き始めた
- 気づき：元の設定の 512 でも、回答が途中で切れることがあった。上限に当たったかどうかは、`outputTokens` が上限と同じ値かどうかで見分けられる
- 気づき：変えたのは `index.py` の 1 行だけでも、公開版に反映するには `terraform plan` と `apply` が必要だった。戻すときも同じ経路だった
---
### 発展1 の記録

- 接続先と、使ったモデル：
  - 接続先：Gemini API（Google、無料枠）
  - モデル：gemini-3.5-flash-lite（Terraform の変数 model_id で Lambda の環境変数 MODEL_ID に渡した）

- API の仕様（認証・リクエストとレスポンスの形）：
  - 呼び出し先：POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent
  - 認証：ヘッダー x-goog-api-key に API キーを付ける（Bedrock は Lambda の実行ロールで認証していた）
  - リクエスト：contents に会話の履歴を入れる。役割は user と model（Bedrock は user と assistant）。本文は parts の中の text。生成の設定は generationConfig（maxOutputTokens・temperature・topP）
  - レスポンス：回答は candidates[0].content.parts[0].text、止まった理由は finishReason、トークン数は usageMetadata
  - 先に Codespaces から curl で 1 リクエストを送り、HTTP 200 と上の形を確かめてから index.py を書き換えた

- API キーの渡し方：
  - AWS CLI で Secrets Manager に保存した（名前：simplechat/gemini-api-key）。Terraform を通さないので、キーの値は state に入らない
  - lambda.tf に 3 つ追加した：シークレットを名前から探す data、このシークレットだけを対象にした secretsmanager:GetSecretValue の権限、Lambda の環境変数（シークレットの ARN）
  - index.py では get_secret_value で読み出し、グローバル変数に入れて毎回は読まないようにした。キーはコード・Git・ログに書いていない

- 観測した失敗と、その原因・修正の根拠：
  1. lambda.tf の閉じ括弧が足りなかった（plan の前）
     - 症状：エディタの「問題」に Unclosed configuration block（92 行目）
     - 原因：aws_lambda_function.chat に環境変数を足すとき、閉じ括弧を 1 つ消していた
     - 修正：ブロックを書き直し、terraform validate で確かめてから plan した
  2. 画面に「Request failed with status code 500」（2026-12-04 16:36 ごろ）
     - ログ：Using model: gemini-3.5-flash-lite の直後に
       Error: An error occurred (ValidationException) when calling the InvokeModel operation: The provided model identifier is invalid.
     - 原因：model_id だけ Gemini の名前に変え、index.py は Bedrock を呼ぶままデプロイしていた。Bedrock に Gemini のモデル名を渡していた
     - 根拠：ログの操作名が InvokeModel（Bedrock の操作）。grep で index.py に invoke_gemini が無く、invoke_bedrock( の呼び出しが残っていた
     - 修正：index.py を書き換えて再デプロイ（plan は aws_lambda_function.chat の更新のみ）。同じ質問で回答が返った
     - 切り分け：ログインし直しても変わらなかった。500 は認証を通って Lambda の中で失敗したことを示していた

  3. API の仕様を確かめるため、Codespaces から curl で 1 か所ずつ変えて失敗を観測した（2026-12-06）
     - 基準：同じ URL・キー・本文で HTTP 200。回答は candidates[0].content.parts[0].text、finishReason: STOP、入力 4・出力 8 トークン
     - 結果：

       | 変えた 1 点 | HTTP | 決め手 | 止まった場所 |
       |---|---|---|---|
       | API キーを偽物にした | 400 | status: INVALID_ARGUMENT／reason: API_KEY_INVALID | API（認証） |
       | モデル名を存在しない名前にした | 404 | status: NOT_FOUND／models/… is not found for API version v1beta | API（接続先） |
       | 本文の項目名 contents を content にした | 400 | status: INVALID_ARGUMENT／Unknown name "content": Cannot find field. | API（入力） |
       | 待ち時間を 0.2 秒にした（--max-time 0.2） | 000 | curl の終了コード 28／Operation timed out … with 0 bytes received | 手元（返事の前に打ち切り） |
       | Codespaces の再起動後、変数を入れ直さずに実行した | 番号なし | curl: option : blank argument where content is expected | 手元（送信の前） |

     - わかったこと：
       - キーの誤りは 401・403 ではなく 400 で返った。本文の形の誤りも 400 で、status も同じ INVALID_ARGUMENT だった。番号と status だけでは区別できず、message と details の reason まで読んで切り分けた
       - モデル名は URL の一部なので、誤ると 400 ではなく 404 になった
       - エラーは error.code／message／status の形で返る。成功時の candidates とは形が違うので、アプリ側は両方の形を扱う必要がある
       - タイムアウトは API のエラーではなく、呼ぶ側の待ち時間で起きた。HTTP の番号も JSON も返らない。同じ内容の基準は成功しているので、原因は待ち時間の設定と判断した
       - Codespaces を再起動すると、ターミナルで設定した変数（URL・モデル名・本文）は消えた。ファイルと Git の状態は残っていた
     - 試していないこと：429（利用の上限）はわざと起こしていない。公式ドキュメントでは RESOURCE_EXHAUSTED で返り、待ち時間を延ばしながらの再試行が勧められている
     - 考えたこと：Lambda のタイムアウトが LLM の応答時間より短いと、4 番目と同じ打ち切りが起きると考えられる（未検証）  
     
- 動作の結果（Lambda のログなど）：
  - 質問「クラウドのメリットを5つ、理由つきで説明して」に回答が返った
  - ログ：Using model: gemini-3.5-flash-lite／modelVersion: gemini-3.5-flash-lite
  - finishReason: MAX_TOKENS、promptTokenCount: 13、candidatesTokenCount: 508（上限 maxOutputTokens は 512）
  - 画面では 5 項目そろって見えたが、ログでは上限で打ち切られていた。画面だけでは気づけなかった
  - 実装の記録との比較（同じ質問・上限 512）：Nova Lite は入力 15・出力 498（書き終えた）と 512（打ち切り）、Gemini は入力 13・出力 508（MAX_TOKENS で打ち切り）
  - 同じ質問でも入力トークン数がモデルで違った。上限の数字が同じでも書ける量は同じとは限らないと考えられるので、接続先を変えたら切れ方を確かめ直す

- AI を利用した箇所と、自分で確認した範囲：
  - index.py と lambda.tf の変更コードは AI（Claude）が作成した
  - 自分で確認したこと：curl の結果、git diff の差分、plan の内容、画面の回答、Lambda のログ

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - 戻し方：`git restore ../lambda/index.py lambda.tf` でコードを戻し、`terraform.tfvars` の model_id を手で `us.amazon.nova-lite-v1:0` に書き直した（terraform.tfvars は Git に入っていないため）
  - plan の最後の行：`Plan: 0 to add, 1 to change, 1 to destroy.`
  - 削除されたのは発展1で足した権限 `aws_iam_role_policy.chat_lambda_gemini_secret` だけ。更新は `aws_lambda_function.chat` で、環境変数 GEMINI_SECRET_ARN が消え、MODEL_ID が戻った。`source_code_hash` は実装の記録にある最初の値 `97za…` に戻った
  - 適用後、画面から同じ質問を送って回答が返った。ログ：`Using model: us.amazon.nova-lite-v1:0`（2026-12-04 08:04 UTC）
  - Secrets Manager のシークレット（simplechat/gemini-api-key）は残っている。AWS を使い終えるときの片付けで削除する
  
---


<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
