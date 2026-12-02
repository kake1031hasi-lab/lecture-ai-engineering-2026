# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：
- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E1L08H6QIR0SSC
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか： 実装
- やったこと：state 用 S3 バケット作成とフロントエンドビルドを行い、terraform plan / terraform apply で初回デプロイを完了した。画面からログインしてチャット応答を確認し、その後 terraform.tfvars の model_id を nova-micro に変更して再デプロイ・動作確認を行い、記録後に nova-lite へ戻して再適用した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：ブラウザからアクセスし、Cognito 認証（初回パスワード変更）後にチャット送信して応答が返ることを確認した。

公開範囲：Web 画面は配信されているが、Cognito ユーザープールで許可されたユーザーのみログインでき、API Gateway 側も Cognito 認証で保護されている。

構成：CloudFront + S3（OAC 経由）+ Cognito + API Gateway + Lambda + Bedrock（Nova-Lite、制限時は共有 Bedrock ロール経由にフォールバック）。Terraform state は S3 で管理。

月額試算：演習・低利用前提のサーバーレス構成のため、S3・CloudFront・API Gateway・Lambda・CloudWatch Logs は少額に収まりやすく、Bedrock はトークン量に応じた従量課金となる。
- AI ツールを使った箇所と、自分で確かめた範囲：
コマンドの進め方や差分・記録の整理に AI を使った。実際に terraform plan / terraform apply の出力、メールの仮パスワード、ブラウザでのログインとチャット応答、再デプロイ後の動作と元のモデルへの復元は自分の画面で確認した。
- 気づき・疑問：

### 実装 の記録

変更したところと理由：terraform.tfvars の model_id を "us.amazon.nova-lite-v1:0" から "us.amazon.nova-micro-v1:0" に変更した。軽量モデルへ切り替えた際の差分とチャット動作を確認するため。

plan の差分（最後の行と、変わるリソース）：最後の行は Plan: 0 to add, 1 to change, 0 to destroy.。変わるリソースは aws_lambda_function.chat（環境変数 MODEL_ID が "us.amazon.nova-lite-v1:0" → "us.amazon.nova-micro-v1:0" に更新、および output model_id の変更）。
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか： 実装
- やったこと：state 用 S3 バケット作成とフロントエンドビルドを行い、terraform plan / terraform apply で初回デプロイを完了した。画面からログインしてチャット応答を確認し、その後 terraform.tfvars の model_id を nova-micro に変更して再デプロイ・動作確認を行い、記録後に nova-lite へ戻して再適用した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
動作：ブラウザからアクセスし、Cognito 認証（初回パスワード変更）後にチャット送信して応答が返ることを確認した。

公開範囲：Web 画面は配信されているが、Cognito ユーザープールで許可されたユーザーのみログインでき、API Gateway 側も Cognito 認証で保護されている。

構成：CloudFront + S3（OAC 経由）+ Cognito + API Gateway + Lambda + Bedrock（Nova-Lite、制限時は共有 Bedrock ロール経由にフォールバック）。Terraform state は S3 で管理。

月額試算：演習・低利用前提のサーバーレス構成のため、S3・CloudFront・API Gateway・Lambda・CloudWatch Logs は少額に収まりやすく、Bedrock はトークン量に応じた従量課金となる。
- AI ツールを使った箇所と、自分で確かめた範囲：
コマンドの進め方や差分・記録の整理に AI を使った。実際に terraform plan / terraform apply の出力、メールの仮パスワード、ブラウザでのログインとチャット応答、再デプロイ後の動作と元のモデルへの復元は自分の画面で確認した。
- 気づき・疑問：

### 実装 の記録

変更したところと理由：terraform.tfvars の model_id を "us.amazon.nova-lite-v1:0" から "us.amazon.nova-micro-v1:0" に変更した。軽量モデルへ切り替えた際の差分とチャット動作を確認するため。

plan の差分（最後の行と、変わるリソース）：最後の行は Plan: 0 to add, 1 to change, 0 to destroy.。変わるリソースは aws_lambda_function.chat（環境変数 MODEL_ID が "us.amazon.nova-lite-v1:0" → "us.amazon.nova-micro-v1:0" に更新、および output model_id の変更）。
~ environment {
      ~ variables = {
          ~ "MODEL_ID"                = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
            # (1 unchanged element hidden)
        }
    }

    # (3 unchanged blocks hidden)
}
変更の前後の結果（同じ質問での違い）：nova-lite でも nova-micro でもチャット画面から挨拶を送り、問題なく応答が返ることを確認した。

戻し方と、戻した結果：terraform.tfvars の model_id を "us.amazon.nova-lite-v1:0" に書き戻し、`terraform apply` を実行して元のモデル（`model_id = "us.amazon.nova-lite-v1:0"`）へ戻した。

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

- 片付けの状況：後で行う（予定の時期：演習・見直し完了後）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
