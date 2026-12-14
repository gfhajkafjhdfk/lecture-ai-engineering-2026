# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：初回 plan の出力は端末に残っていません。保存されていた `day7.tfplan` は apply 後のもので、変更数 0 でした。apply 後の state には managed resource が 36 個あります。
- STEP 3 の `aws_lambda_function.chat`：初回 plan の `will be created` ブロックは再取得できませんでした。apply 後の state で確認した設定は次のとおりです。

```text
function_name = "simplechat-chat"
handler       = "index.lambda_handler"
runtime       = "python3.14"
memory_size   = 128
timeout       = 30
MODEL_ID      = "us.amazon.nova-lite-v1:0"
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E11ENNVBGF0XWE`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP 401 Unauthorized`
- STEP 5 の Lambda のログ（Bedrock応答本文は省略）：

```text
2026-12-14T05:26:48.046000+00:00 Using model: us.amazon.nova-lite-v1:0
2026-12-14T05:26:50.513000+00:00 Bedrock response: stopReason=end_turn, usage={inputTokens: 6, outputTokens: 285, totalTokens: 291}
2026-12-14T05:26:50.528000+00:00 REPORT Duration: 4315.97 ms, Billed Duration: 4681 ms, Memory Size: 128 MB, Max Memory Used: 90 MB, Init Duration: 364.67 ms
```

- 気づき・疑問：ログインなしの API 呼び出しは 401 となり、認証が必要なことを確認した。Lambda のログから、Bedrock のモデル、トークン使用量、実行時間を確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装（基礎・実装まで）
- やったこと：初回デプロイと動作確認のあと、TerraformでBedrockのモデルをNova LiteからNova Microに一時変更し、同じ「Hello」を送って結果を比較した。比較後はNova Liteに戻してからAWSリソースを片付けた。
- 基礎の記録：動作はNova Liteで確認し、Helloの応答はHTTP 200、入力1・出力50 tokens、実行時間2,569.93 msだった。CloudFrontで画面を配信し、Cognitoの許可済みメールアドレスのみログインできる。未認証のAPI呼び出しは401。構成はCloudFront、S3、Cognito、API Gateway、Lambda、Bedrock、CloudWatch Logsで、Terraform stateは別のS3バケットに保存した。月20,000回（利用者100人×1日10回×20日）と仮定すると、実測値から入力20,000・出力1,000,000 tokens。AWS公式料金データ（us-east-1、確認時点）でNova Liteは入力$0.000060/1,000 tokens、出力$0.000240/1,000 tokensのため、推論分は約$0.24/月。Lambda等の料金は含まない。
- AI ツールを使った箇所と、自分で確かめた範囲：Copilotに変更・比較・記録整理を依頼した。Terraform plan/applyの差分、Lambda呼び出し結果、CloudWatch Logs、削除対象は自分でも確認した。
- 気づき・疑問：Nova Microでは応答が短くなった一方、1回の測定ではNova Liteより速くならなかった。コールドスタートを含む単発比較だけでは性能差を判断できないため、複数回測定し、応答品質・時間・料金を合わせて比べる必要がある。モデルIDをTerraform変数からLambda環境変数へ渡す設計なら、アプリコードを変えずにモデルを切り替えられる。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- 変更したところと理由：`simplechat/terraform/terraform.tfvars` の `model_id` を `us.amazon.nova-lite-v1:0` から `us.amazon.nova-micro-v1:0` に変更した。モデル選択を設定値で変えられることと、同じ入力で応答を比較するため。
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` の環境変数 `MODEL_ID` だけがin-place更新。
- 変更の前後の結果（同じ質問での違い）：どちらもLambda呼び出しはHTTP 200で、「Hello」を送った。Nova Liteは出力50 tokens、合計51 tokens、Duration 2,569.93 ms。Nova Microは出力38 tokens、合計39 tokens、Duration 2,656.68 msで、応答文は短くなった。各1回の測定で、どちらも初期化を含む。
- 戻し方と、戻した結果：`model_id` をNova Liteに戻し、planが `0 to add, 1 to change, 0 to destroy` であることを確認してapplyした。`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`。同じ入力の再確認もHTTP 200で、ログのモデルはNova Lite、出力50 tokens、Duration 2,502.25 msだった。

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
- 片付けの状況：済
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（Versions 16件、DeleteMarkers 9件を削除）
