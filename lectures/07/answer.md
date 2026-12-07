# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E28PD02194JDKA
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
2026-12-07T02:27:01.002000+00:00 2026/12/07/[$LATEST]217e6302651e48c3bf6eabdfcb8124c5 Using model: us.amazon.nova-lite-v1:0
2026-12-07T02:27:01.875000+00:00 2026/12/07/[$LATEST]217e6302651e48c3bf6eabdfcb8124c5 Bedrock response: {"output": {"message": {"content": [{"text": "クラウドコンピューティングは、インターネットを通じて計算リソースを提供する技術です。ユーザーはインターネット経由で、サーバー、ストレージ、アプリケーションなどのサービスに必要な時にアクセスできます。これにより、物理的なハードウェアを所有する必要がなくなり、柔軟性とコスト効率が向上します。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 18, "outputTokens": 76, "totalTokens": 94, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T02:27:01.883000+00:00 2026/12/07/[$LATEST]217e6302651e48c3bf6eabdfcb8124c5 REPORT RequestId: 7b895db9-602b-4c07-928f-50610d70c875      Duration: 2720.00 ms    Billed Duration: 3084 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 363.96 ms

- 気づき・疑問：Terraformを用いることで、複数のAWSリソースを一括して構築できることを確認した。また、Cognitoによる認証を導入することで、未認証ユーザーからのAPIアクセスを拒否できることを確認した。CloudWatch Logsから入出力トークン数や実行時間、メモリ使用量を取得できたため、これらの情報を基に運用コストや処理性能を評価できると考えた。一方で、多数のユーザーが同時にアクセスした場合、Lambdaの自動スケーリングに伴うコールドスタートが応答時間や運用コストにどの程度影響するのか疑問に感じた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Terraformを用いて、Amazon Bedrockを利用したチャットアプリをAWS上にデプロイした。デプロイ前にplanを確認し、36件のリソースが作成されることを確認した。デプロイ後は、公開URLからのログイン、回答生成、未認証アクセスの拒否、Lambdaの実行ログの確認を行った。また、実行ログから取得したトークン数を用いて、月額推論費用を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
(動作)
「クラウドコンピューティングとは何ですか？3行で説明してください。」という質問を送信し、正常に回答が生成されることを確認した。CloudWatch Logsから取得した実行結果を以下に示す。

CloudWatch Logsから取得した実行結果は以下のとおりである。
・実行日時：2026年12月7日 11:27:01（JST）
・使用モデル：us.amazon.nova-lite-v1:0
・入力トークン数：18
・出力トークン数：76
・合計トークン数：94
・回答終了理由：end_turn
・実行時間：2720.00 ms
・課金対象時間：3084 ms
・初期化時間：363.96 ms
・割り当てメモリ：128 MB
・最大使用メモリ：90 MB

（公開範囲）
画面：URLを知っているユーザーはログイン画面にアクセスできる。
API：Cognitoによる認証が必要であり、未認証アクセスに対してHTTP/2 401が返ることを確認した。
サインアップ：設定上、一般ユーザーによる新規登録はできず、管理者によって登録されたユーザーのみ利用できる。
ログイン前は画面へのアクセスは可能であるが、LLMによる回答生成は利用できない。

（構成）
Terraform planおよび講義資料を基に、各AWSサービスの役割を整理した。

・Amazon CloudFront：チャットアプリの画面配信
・Amazon S3：HTMLやJavaScriptなどの画面ファイルの保存
・Amazon Cognito：利用者の認証と認証トークンの発行
・Amazon API Gateway：APIリクエストの受付と認証トークンの検証
・AWS Lambda：アプリケーションの処理とBedrockの呼び出し
・Amazon Bedrock：LLMによる推論・回答生成
・Amazon CloudWatch Logs：Lambdaの実行ログの記録
・AWS IAM：各リソースのアクセス権限の管理

また、Terraformのstateを保存するためのS3バケットも作成した。

（月額試算）
利用者100人、1日10回、月20日（計20,000回）の利用を想定した。
実測トークン数：入力18、出力76
推論単価：入力0.06ドル、出力0.24ドル（100万トークンあたり、講義資料記載値）
月額推論費用：20,000 × (18 × 0.06 + 76 × 0.24) / 1,000,000 = 0.3864ドル

無料利用枠および他のAWSサービスの利用料金は含めていない。また、会話履歴や回答の長さによって実際の費用は変動する。

- AI ツールを使った箇所と、自分で確かめた範囲：
ChatGPTを用いて、各コマンドの意味やエラーの原因候補、実行ログの読み方を確認した。初回ログイン時には認証エラーが発生したため、ブラウザの変更や仮パスワードの再発行を実際に試した。最終的に招待メール内の仮パスワードの記載箇所を誤って認識していたことが分かり、正しいパスワードを入力することでログインできた。Terraformによるデプロイ、チャットの動作確認、curlによる未認証アクセス、ログの取得は自分で実行し、出力を確認した上で結果を記録した。

- 気づき・疑問：
実際にログを確認することで、トークン数や実行時間など、運用コストの試算に必要な情報を取得できることが分かった。一方で、今回の試算は1回の質問に基づいているため、会話履歴が長くなった場合や、多数のユーザーが同時にアクセスした場合に、費用や応答時間がどの程度変化するのか疑問に感じた。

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

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
state に管理中のリソースはありません。
削除するには、バケット名を入力してください: Versions: 10 件を削除しました。
DeleteMarkers: 5 件を削除しました。
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
