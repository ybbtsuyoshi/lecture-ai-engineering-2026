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
- STEP 4 の `cloudfront_distribution_id`：`E2N5QYLZBCPQOE`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T05:42:20.563000+00:00 2026/12/05/[$LATEST]792379ce5c4544aebdd88aa2572a34fb Using model: us.amazon.nova-lite-v1:0
2026-12-05T05:42:24.566000+00:00 2026/12/05/[$LATEST]792379ce5c4544aebdd88aa2572a34fb Bedrock response: {"output": {"message": {"content": [{"text": "Qwen4は、Qwenモデルファミリーの最新バージョンであり、その性能はいくつかの側面で向上しています。以下に、Qwen4が新たに導入した主な改良点とその性能について詳しく説明します。\n\n### 主な改良点\n\n1. **モデルサイズとアーキテクチャの改善**:\n   - Qwen4は、より大規模なモデルサイズと改良されたアーキテクチャを特徴としています。これにより、より複雑なタスクやより大きな文脈をより正確に処理することができます。\n\n2. **トレーニングデータの拡大と多様化**:\n   - より広範囲で多様なデータセットを用いてトレーニングが行われており、これによりモデルの一般化能力が向上しています。\n\n3. **高度な言語理解と生成能力**:\n   - Qwen4は、より自然で人間らしいテキスト生成が可能であり、より複雑な言語パターンやニュアンスを理解し生成することができます。\n\n4. **タスク適応の柔軟性**:\n   - Qwen4は、様々なタスク（例：機械翻訳、テキスト分類、質問応答など）に適応し、それぞれのタスクで高い性能を発揮します。\n\n### 性能評価\n\n1. **言語理解と生成の精度**:\n   - Qwen4は、より正確な文法、より一貫性のある文脈、より自然な文体で応答を生成することができます。これにより、ユーザー体験が向上します。\n\n2. **多言語サポート**:\n   - Qwen4は複数の言語をサポートしており、言語間の翻訳や多言語での質問応答において優れた性能を示します。\n\n3. **ベンチマークスコア**:\n   - 様々な自然言語処理のベンチマークテスト（例：GLUE、SuperGLUE、SQuADなど）において、Qwen4は従来のバージョンと比較して大幅に高いスコアを達成しています。\n\n4. **ユーザーフィードバック**:\n   - 早期アクセスやベータ版のユーザーから、Qwen4の応答の質、一貫性、そしてタスク遂行能力に対する高い評価を得ています。\n\n### まとめ"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 13, "outputTokens": 512, "totalTokens": 525, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T05:42:24.584000+00:00 2026/12/05/[$LATEST]792379ce5c4544aebdd88aa2572a34fb REPORT RequestId: 2937debb-b0e0-4426-bece-152acf2f280d	Duration: 5838.25 ms	Billed Duration: 6175 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 336.50 ms
```

- 気づき・疑問：
  - awsのチャットが動作してホッとした。内容があっているかはこれから精査します。
  - 途中、休憩を取ったので、awsの料金が心配になったが、時間より、質問の使用回数が影響が大きいと知ることができた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：演習（STEP 1〜6）でデプロイしたアプリについて、Lambda のログ・設計図（cognito.tf）・terraform state list・Amazon Bedrock の料金ページを自分で見て、動作・公開範囲・構成・月額試算を記録した。実装では、index.py の maxTokens を 512 から 1024 に変え、plan で差分を読んでから apply し、同じ質問で前後を比べた後、元に戻した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026/12/05 14:42（日本時間） モデル:us.amazon.nova-lite-v1:0 
    "inputTokens": 13, "outputTokens": 512, "totalTokens": 525 Duration: 5838.25 ms
  - 公開範囲：
    - 画面の URL：URL を知っている人なら誰でも開ける。ただし、表示されるのはログイン画面まで。
    - API：ログインした人だけが使える。ログイン無しで呼ぶと「401 Unauthorized」で断られた。
    - サインアップ：自分では登録できない。設定ファイルの allowed_emails に書いたメールアドレスの人だけが、管理者によって登録される。
    - ログインしないとできないこと：チャット欄から質問を送って、AI の返事をもらうこと。
  - 構成（terraform state list で確認。合計 36 個）：
    - 画面の配信：CloudFront（2 個）
    - 画面ファイルの保存：S3（8 個）
    - 利用者の認証：Cognito（3 個）
    - API の入口：API Gateway（17 個）
    - アプリの処理：Lambda（2 個）
    - 回答の生成：Bedrock の Nova Lite。台帳に行が無いのは（Bedrock のモデルは AWS が用意している物のため）
    - ログ：CloudWatch Logs（1 個）
    - 表に無い IAM（3 個）：（Lambda 用のロール1つとLambdaがBedrockを呼ぶ許可とログを書く許可）
  - 月額試算：推論の月額は約 2.47 ドル（2.4732 ドル）。
    - 前提：質問数は 20,000 回／月（利用者 100 人 × 1日 10 回 × 20 日と仮定）。1回あたり入力 13・出力 512 トークン（12/5 のログの usage）。
    - 単価：Amazon Nova Lite の Standard Tier。100万トークンあたり入力 0.06 ドル・出力 0.24 ドル（Amazon Bedrock の料金ページの表で確認）。
    - 計算：入力 20,000 × 13 ＝ 260,000 トークン（100万の 0.26 倍）× 0.06 ＝ 0.0156 ドル。出力 20,000 × 512 ＝ 10,240,000 トークン（100万の 10.24 倍）× 0.24 ＝ 2.4576 ドル。合計 2.4732 ドル。
    - 含めていない物：Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金と、無料利用枠。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI を使った箇所：Claude に、手順の案内（打つコマンドの提示）、ログと料金表の読み方の説明、answer.md への書き込みと字下げの修正、基礎の記録の文案を手伝ってもらった。料金ページの Ask AWS（AI チャット）に、Nova Lite の単価を質問した。実装では、変える所の候補の整理、コマンドの提示、記録の文案を Claude に手伝ってもらった。
  - 自分で確かめた範囲：コマンドは全部自分で実行し、結果（plan と apply の 36、401、Lambda のログ、state list の 36）を自分の画面で確かめた。サインアップの設定は cognito.tf の行を表示して確かめた。単価は Ask AWS の答えを料金ページの表（Standard Tier の Amazon Nova Lite の行）で確かめた。月額は自分で電卓で計算した。実装のコマンドも全部自分で実行し、git diff・plan の差分・apply の結果・返事の終わり方・ログの数字を自分の画面で確かめた。
- 気づき・疑問：思っていたより、費用は安いと感じたが、使用する人数が増えると多くなるので、費用の上限が決められないとサービス開始は難しいと思いました。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：`simplechat/lambda/index.py` の `maxTokens`（返事の長さの上限）を 512 から 1024 に変えた。演習で返事が「### まとめ」の見出しで切れ、ログが `stopReason: max_tokens`・出力 512 だったので、上限を上げると最後まで出るかを確かめるため。
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース：`aws_lambda_function.chat`（`will be updated in-place`）。差分は `source_code_hash` の1行（`"97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "4SHGGW3bfHtKB04mdg/PKizWKRLQiY0dh0X0jgaPJlg="`）。削除や作り直しは無し。
  - apply の結果：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
- 変更の前後の結果（同じ質問での違い）：質問は「Qwen4の新しいモデルはどのくらい優秀ですか？」。前は最初の質問として、後は会話をクリアしてから送った。入力はどちらも 13 トークン。
  - 前（上限 512）：出力 512 トークン、`stopReason` は `max_tokens`。返事は「### まとめ」の見出しで切れた。
  - 後（上限 1024）：出力 526 トークン、`stopReason` は `end_turn`。返事は最後の文まで出た。
  - 参考：会話をクリアせずに同じ質問を送った時は、入力が 543 トークンになった（前の質問と返事が入力に含まれたと考えられる）。この時の出力は 609 トークン、`stopReason` は `end_turn`。
- 戻し方と、戻した結果：`git restore simplechat/lambda/index.py` で 512 に戻し、plan で確かめてから apply した。plan は `Plan: 0 to add, 1 to change, 0 to destroy.` で、`source_code_hash` は `"4SHGGW3bfHtKB04mdg/PKizWKRLQiY0dh0X0jgaPJlg=" -> "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="` と、演習の時の値に戻った。apply は `Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
