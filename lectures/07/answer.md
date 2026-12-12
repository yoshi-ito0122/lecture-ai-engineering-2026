# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->


- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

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

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：
  EPWHIEOLKV4ZT
  

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
  HTTP/2 401

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-03T10:46:25.025000+00:00 2026/12/03/[$LATEST]b6e661a2e168474181242f2d5eff95dc Using model: us.amazon.nova-lite-v1:0
2026-12-03T10:46:26.018000+00:00 2026/12/03/[$LATEST]b6e661a2e168474181242f2d5eff95dc Bedrock response: {"output": {"message": {"content": [{"text": "物理的AIとは、仮想環境だけでなく、実世界の物理的空間において動作するAIシステムのことです。センサーやアクチュエータを用いて、周囲の環境を感知し、直接操作を行う能力を持ち、ロボットや自動運転車などのアプリケーションで活用されています。より安全で効率的なAIの実現を目指しています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 16, "outputTokens": 83, "totalTokens": 99, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-03T10:46:26.026000+00:00 2026/12/03/[$LATEST]b6e661a2e168474181242f2d5eff95dc REPORT RequestId: 168ea9e2-4624-40e7-9324-ee1176895860 Duration: 2935.96 ms    Billed Duration: 3294 ms     Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 357.42 ms
```

- 気づき・疑問：Terraformを用いて、AWSサービスを組み合わせたAIチャットアプリを構築できることがわかり、感動した。
CloudWatchのログから、トークン数、実行時間、メモリ使用量を定量的に把握できることも興味深かった。
今後、実装AIと検証AIを独立した役割として配置し、人間による承認を組み込むことで、安全性を確保しながらデプロイを自動化できるのではないかと考えた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展2-2

- やったこと：
  Terraformを用いてAWS上にAIチャットアプリを構築し、
  ログイン、質問への回答、未認証アクセスの拒否、
  Lambdaの実行ログを確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  【動作】
  - 実行日時：2026年12月3日 19:46（JST）
  - 使用モデル：us.amazon.nova-lite-v1:0
  - 入力トークン数：16
  - 出力トークン数：83
  - 合計トークン数：99
  - Lambda実行時間：2935.96 ms
  - 課金対象時間：3294 ms
  - 割り当てメモリ：128 MB
  - 最大使用メモリ：90 MB

  【公開範囲】
  - 画面：CloudFront経由でアクセス可能。
  - S3：直接のパブリックアクセスは禁止。
  - 認証：Cognitoに登録された利用者のみログイン可能。
  - サインアップ：一般利用者による新規登録は不可。
  - API：認証されていないアクセスはHTTP 401で拒否。
  - 未認証ではLLMへの質問・回答生成はできない。

  【構成】
  - CloudFront：aws_cloudfront_distribution.website
  - S3：aws_s3_bucket.website
  - Cognito：aws_cognito_user_pool.chatbot
  - API Gateway：aws_api_gateway_rest_api.chatbot
  - Lambda：aws_lambda_function.chat
  - IAM：aws_iam_role.chat_lambda
  - CloudWatch Logs：aws_cloudwatch_log_group.chat_lambda
  - Bedrock：Lambdaの環境変数MODEL_IDでNova Liteを指定。
  - Terraform管理対象リソース：36個
  - データソース：8個

  【月額試算】
  - 利用者：100人
  - 1人あたりの質問数：10回／日
  - 月間利用日数：20日
  - 月間質問数：20,000回
  - 入力単価：0.06 USD／100万トークン
  - 出力単価：0.24 USD／100万トークン
  - 月間入力トークン数：320,000
  - 月間出力トークン数：1,660,000
  - 入力費用：0.0192 USD
  - 出力費用：0.3984 USD
  - 月額推論費用：0.4176 USD
  - 参照先：https://aws.amazon.com/bedrock/pricing/

  無料利用枠適用前の推論費用として試算した。
  Lambda、API Gateway、CloudFront、S3、
  CloudWatch Logs等の費用は含まない。
  また、会話履歴の増加によって費用も増加する。


- AI ツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを用いて作業手順、Terraformのplan、
  AWSリソース構成、ログの内容、月額費用を確認した。
  コマンドの実行、デプロイの判断、ブラウザでの動作確認、
  未認証アクセスの検証は自ら行う。

- 気づき・疑問：
    少ない費用でAIチャットアプリをクラウド上に
  構築・運用できる可能性があることに驚いた。
  利用状況を定量的に把握し、性能や費用に応じて
  LLMを選択することも重要だと感じた。


### 実装 の記録

- 変更したところと理由：
  terraform.tfvarsのmodel_idをNova Liteから
  Nova Microへ変更する。
  モデル変更による回答内容、トークン数、
  実行時間の違いを確認するため。

- plan の差分（最後の行と、変わるリソース）：
  Plan: 0 to add, 1 to change, 0 to destroy.
  aws_lambda_function.chatの環境変数MODEL_IDのみ変更。
  us.amazon.nova-lite-v1:0
  → us.amazon.nova-micro-v1:0
  意図しない変更や削除がないことを確認し、applyする。
  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

- 変更の前後の結果（同じ質問での違い）：
  質問：Physical AIとは何ですか？ 100文字程度で説明してください。

  | 項目 | Lite（変更前） | Micro（変更後） | Lite（切り戻し後） |
  |---|---:|---:|---:|
  | 入力トークン数 | 16 | 16 | 16 |
  | 出力トークン数 | 83 | 68 | 94 |
  | 合計トークン数 | 99 | 84 | 110 |
  | 実行時間(ms) | 2935.96 | 3135.03 | 2797.32 |
  | 課金対象時間(ms) | 3294 | 3514 | 3119 |
  | 最大使用メモリ(MB) | 90 | 90 | 90 |

  Nova Liteは応用事例まで含めた回答であり、
  Nova Microは基本的な仕組みを簡潔に説明した。
  今回の測定では、軽量モデルのMicroの方が
  実行時間が若干長かった。

  Nova Microは出力トークン数が約18％少なかったが、
  軽量モデルであるにもかかわらず、
  今回の実測では実行時間が約7％長かったことが興味深かった。

  なお今回、測定回数が少ないので、性能差は断定していません。

- 戻し方と、戻した結果：
  terraform.tfvarsのmodel_idをNova Liteに戻した。
  terraform planで差分を確認した。

  Plan: 0 to add, 1 to change, 0 to destroy.

  Lambdaの環境変数MODEL_IDのみの変更であることを
  確認してからapplyした。

  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

  terraform output model_idおよびCloudWatchの
  実行ログから、Nova Liteに戻ったことを確認した。

  しかし、変更前と同一モデル、同一質問でありながら、
  Physical AIの解釈そのものが異なる回答となった。

  変更前は「実世界で動作するAI」として説明されたが、
  切り戻し後は「人工知能と物理学を融合させた研究分野」として説明された。

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
  - Google Gemini API
  - モデル：`gemini-3.5-flash-lite`
  - AWS LambdaからHTTPSによるREST API接続。
  - Python標準ライブラリの `urllib.request`、`urllib.error` を使用
  - 既存のBedrockの処理を残し、環境変数 `MODEL_ID` によってBedrockとGeminiの接続先を切り替え。


- API の仕様（認証・リクエストとレスポンスの形）：

  - 認証：HTTPヘッダーの `x-goog-api-key` にAPIキーを設定。
  - HTTPメソッド：POST
  - エンドポイント：`https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent`
  - Content-Type：`application/json`
  - リクエスト：`contents`、`role`、`parts`、`generationConfig` で構成。
  - Bedrockでは会話履歴の応答側のroleが `assistant` であるのに対し、Geminiでは `model` となるため、変換処理を実装。
   - 生成パラメータは `maxOutputTokens=512`、`temperature=0.7`、`topP=0.9` とする。
  - レスポンス：`candidates[0].content.parts` から回答テキストを取得。`usageMetadata` からトークン使用量を取得。

- API キーの渡し方：
  - Codespacesの環境変数を使用してGemini APIの単体動作確認を行う。
  - AWS上ではSecrets ManagerにAPIキーを保存し、Lambdaから取得する。
  - Terraformで `GEMINI_SECRET_ARN` をLambdaの環境変数に追加。
  - IAMポリシーは、対象となるシークレットに対する `secretsmanager:GetSecretValue` のみに限定。

- 観測した失敗と、その原因・修正の根拠：
  - Gemini APIへの接続およびチャットアプリの動作検証では、APIエラーは観測されなかった。

- 動作の結果（Lambda のログなど）：

  - Terraformによるデプロイ結果：
    `Plan: 1 to add, 1 to change, 0 to destroy.`
    `Apply complete! Resources: 1 added, 1 changed, 0 destroyed.`

  - 使用モデルのログ：
    `Using model: gemini-3.5-flash-lite`

  - 1回目の質問：「Physical AIとは何ですか？ 100文字程度で説明してください。」
  - 2回目の質問：「先ほどの説明を踏まえて、製造業での具体的な活用事例を3つ挙げてください。」
  - 会話をクリアせずに2回目の質問を行い、会話履歴を含めた応答が正常に得られることを確認。

  | 測定項目 | 1回目 | 2回目 |
  |---|---:|---:|
  | 入力トークン数 | 17 | 99 |
  | 出力トークン数 | 61 | 157 |
  | 合計トークン数 | 78 | 256 |
  | Duration（ms） | 3109.08 | 1044.74 |
  | Billed Duration（ms） | 3448 | 1045 |
  | Memory Size（MB） | 128 | 128 |
  | Max Memory Used（MB） | 91 | 91 |
  | Init Duration（ms） | 338.54 | 記録なし |

  - 2回目の質問では入力トークン数が17から99に増加し、回答内容と併せて会話履歴が引き継がれていることを確認。
  - 2回目は同じLambda実行環境が再利用され、実行時間が約3.11秒から約1.04秒に短縮。
  - Lambda実行環境の再利用とAPIキーのキャッシュが短縮に寄与した可能性。
  - AWS外部のLLMであるGeminiを、既存のチャットアプリのフロントエンドや認証機構を変更することなく利用できることを確認。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - 戻しは2段階で実施。

  **第1段階：モデルIDによる戻し**
  - Pythonコードを変更せず、環境変数 `MODEL_ID` のみをNova Liteに変更。
    `Plan: 0 to add, 1 to change, 0 to destroy.`
    `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
    `Using model: us.amazon.nova-lite-v1:0`
  - Lambdaの更新時間は7秒であり、Nova Liteによる正常な回答を確認。

  **第2段階：発展1実施前の構成への復元**
  - Gemini対応のPythonコードおよびTerraformの変更内容を差分ファイルとしてバックアップ。
  - バックアップの検証後、ローカルソースコードを復元。
  - Terraform planによって、Gemini用IAMポリシー1件の削除、Lambdaのソースコード復元およびGemini用環境変数の削除のみが行われることを確認。
  - Lambdaの `source_code_hash` が元の値に戻ることも確認
    `Plan: 0 to add, 1 to change, 1 to destroy.`
    `Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`
    `Using model: us.amazon.nova-lite-v1:0`

  - 復元後、同じ質問を送信し、正常な回答が得られることを確認。
  - 復元後の入力トークン数は16、出力トークン数は105、合計トークン数は121、Durationは2823.08ms、Billed Durationは3156ms、最大使用メモリは90MBであった。




### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：

  - エラー発生件数が0件。
  - コールドスタートを除外したGreenの平均実行時間が、Blueの2倍以下。
  - stopReasonがend_turnであり、回答が途中で切れていない。
  - 質問の意図に沿った回答が得られる。
  - 最大使用メモリが割当メモリ128MB以内である。
  - Greenの評価サンプル数は3件以上とし、不足する場合は30回の追加呼び出す。
  - Physical AIなどの質問によって回答品質も確認。
  - 判定基準を満たした場合、Greenへ切り替る。満たさない場合、Blueへ戻す。
  - システムの正常に動作することとLLMの回答品質の評価はわける。

- 2-1 Green の変更：
  - Nova Lite（Version 1）からNova Micro（Version 2）への変更。
  - stable_versionを1、canary_weightを0.1に設定。10％のカナリアリリースを実施。

- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：Plan: 3 to add, 3 to change, 2 to destroy.
  - カナリア：Plan: 0 to add, 2 to change, 0 to destroy.
  - 切り替え：Plan: 0 to add, 1 to change, 0 to destroy.
  - 切り戻し：Plan: 0 to add, 1 to change, 0 to destroy.

- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
  - 30回の呼び出し結果はBlueが25回（83.3％）、Greenが5回（16.7％）。
  - ログ上のエラーは両バージョンとも0件であり、全件stopReasonはend_turn。
  - コールドスタートを除外した平均実行時間はBlueが638.84ms（24件）、Greenが343.97ms（4件）。Greenは約46.2％短縮（Blueの約53.8％）。
  - 平均出力トークン数：Blueが76.28、Greenが41.80。
  - 最大使用メモリはともに90MB。
  - Physical AIについて両バージョンを直接呼び出したところ、ともに質問の意図に沿った回答が得られ、アプリケーションのstatusCodeも200であった。

- 2-1 切り替えたか、切り戻したか、その理由：
  - 事前に設定した品質判定基準を満たしたため、Greenへの全面切り替えを実施。
  - 切り替え後、30回の呼び出しすべてがVersion 2であることを確認。
  - その後、不具合発生を想定した切り戻し演習を実施した。5回の呼び出しすべてがVersion 1であった。

- 2-1 切り戻しにかかった時間：
  - Terraform apply全体の所要時間は13.259秒。
  - Lambda Alias自体の更新時間は1秒。
  - Lambda本体の再デプロイをせず、エイリアスの参照先を変更するだけで切り戻すことができた。

- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：

  - AWS CLIでエイリアスliveの参照先をVersion 1からVersion 2へ直接変更。
  - Terraformの設定ファイルを変更していないにもかかわらず、terraform planでfunction_versionの2から1への変更された。
  - Terraformの構成定義を正とし、applyによってVersion 1へ戻す。
  - 再度terraform planを実行し、No changesとなることを確認した。
  - 管理されている構成と実環境の構成を一致させることが重要であると感じた。実環境を直接変更した場合でも、差異を検出し、管理された構成へ戻すことができる点が興味深かった。

- 2-2 使った AI と、指示（貼り付け）：
  - GitHub Copilot CLI v1.0.125
  - Copilot Fusion

【Copilotへの指示文】
simplechatのLambdaを、エイリアスliveの重み付けでBlue/Greenに切り替える作業を実行してください。

作業ディレクトリはsimplechat/terraformです。

【現在の状態】
- Gitブランチ：lec07
- AWS_PROFILE：lecture-practical-ai-engineering
- Blue：Version 1（Nova Lite）
- 最新発行バージョン：Version 2（Nova Micro）
- エイリアスlive：Version 1、振り分け100％
- TerraformとAWS実環境の構成は一致している。

【品質判定基準】
- エラー発生件数が0件。
- コールドスタートを除外したGreenの平均DurationがBlueの2倍以下。
- stopReasonがmax_tokensではなく、回答が途中で切れていないこと。
- 質問の意図に沿った回答が得られること。
- Greenの評価サンプル数は3件以上。不足する場合は30回追加で呼び出す。
- Lambdaの実行結果だけでなく、アプリケーションのstatusCode、回答内容、stopReasonを確認する。

【厳守するルール】
次の3か所では必ず作業を停止して報告し、私が「承認」と書くまで先に進まないこと。

① Greenをデプロイするterraform applyの前
- AWS実行先が想定アカウントと一致するか確認する。
- planの件数、変更対象、削除・置き換えの有無を報告する。
- planのマスキング済み差分を提示する。

② カナリアリリースの品質検証後
- 30回の呼び出し結果をバージョン別に集計する。
- エラー件数、平均実行時間、stopReason、回答品質を表にする。
- 判定基準に基づき、全面切り替えまたは切り戻しを理由とともに提案する。

③ 全面切り替え、または切り戻しのterraform applyの前
- planの内容を報告する。
- 承認後に適用し、エイリアス設定と実際の呼び出し結果を確認する。

【禁止事項】
- コマンドの自動承認は禁止。
- terraform applyは私が承認したplanファイルだけを使用する。
- -auto-approveは使用しない。
- terraform destroy、terraform stateの操作、force-unlockは禁止。
- AWS CLIによるAWS構成の直接変更は禁止。
- ファイルやリソースの削除は禁止。
- 変更可能なソース・設定ファイルはterraform.tfvarsとsimplechat/lambda/index.pyのみ。
- Gitのcommit、push、mergeは行わない。
- アカウントID、メールアドレス、APIキー、トークンなどの機密情報を報告に含めない。
- 想定外の結果や不明点があれば、推測で進めずに停止して確認する。


- 2-2 ① デプロイの報告と、自分の判断：
  - AWS認証先が許可アカウントと一致。
  - index.pyのmaxTokensを512から16に変更。モデルをNova Lite、stable_versionを1、canary_weightを0.1に設定。
  - Plan: 0 to add, 2 to change, 0 to destroy.
  - 変更対象はLambda本体とAliasのみ。
  - 保存済みplanのSHA-256を照合してからapplyを実行。
  - GreenとしてVersion 3が発行。


- 2-2 ② カナリアの状況の報告と、自分の判断：

  - 最初の30回の呼び出しではGreenが2回だった。判断基準に従い30回追加。
  - 合計60回の結果はBlueが52回、Greenが8回。
  - システムエラーは両バージョンとも0件で、アプリケーションのstatusCodeは全件200。
  - コールドスタートを除外した平均実行時間：Blueが2,041ms、Greenが448ms。
  - BlueのstopReasonは全52件がend_turn、Greenは全8件がmax_tokens。
  - Greenは応答速度が速いものの、すべての回答が途中で切れていた。
  - AIは品質基準を満たしていないことを検出し、Blueへの切り戻しを提案。自分も事前の品質判定基準に照らして不合格と判断し、切り戻しを承認する。


- 2-2 ③ 切り替えの報告と、自分の判断：

  - Greenへの全面切り替えではなく、Blueへの切り戻しplanを作成。
  - Plan: 0 to add, 1 to change, 0 to destroy.
保存済みplanのSHA-256を照合し、applyを実行した。
  - ExecutedVersion=1、statusCode=200、success=true、stopReason=end_turnを確認。
  - 自分でもAWS CLIでAlias liveがVersion 1を指し、RoutingConfigがnullであることを確認。


- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：
  - 2-1では自分が作業実行者であったが、2-2ではAIが作業を実行し、自分は監督・承認する立場となる。
  - システムが正常に動作していても、LLMの回答品質が正常とは限らない。今回、AIが回答品質の異常を検出し、切り戻しを提案するところまで確認できた。


## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：後で行う（予定の時期：2026年12月13日）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
