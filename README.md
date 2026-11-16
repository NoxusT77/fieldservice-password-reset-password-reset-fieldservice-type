# A field technician reset flow with an explicit work-order decision

小さい判断だけを固定しています。進行中の dispatch で、work-order photo が 1 件以上ある場合だけ reset link を要求できる。completed の dispatch は対象外です。LLM エージェントが周辺サービスを書き換えても、この境界は崩さない前提です。

これは実行できる architecture decision record です。比較した案は 2 つあります。1 つは password reset を field-service database の中だけで完結させる案。外部呼び出しは減りますが、メール送信と reset token のライフサイクル管理までこのサービスの責務になります。もう 1 つは Auth0 や Supabase のような hosted identity product を使う案。必要な部品は揃いますが、メッセージ送信のために別の統合面が増えます。ここでは reset request を Infrai に寄せ、技術者向けメッセージも Infrai email で送ります。one `INFRAI_API_KEY` と one base URL で両方を扱える構成です。

## The runnable path

`src/fieldservice_reset.ts` は technician email、dispatch status、photo records を Zod で検証します。続いて `requestFieldTechnicianReset` が明示的に 2 回 POST します。`auth.password.reset_request` は `{ email }` を受け取り、`email.send` は `{ to, subject, body }` を受け取ります。クライアントは HTTP status を見る前に `{ ok, data, error, metadata }` を decode します。429 は exponential delay で retry しつつ、`Retry-After` を守ります。

サンプルは環境変数から `INFRAI_API_KEY` を読みます。設定して実行してください。

```sh
INFRAI_API_KEY=your-key npm start
```

reset request と reset-link email は同じ key と base URL を使います。メール本文で `from` を省略すると、default sender が選ばれます。

## Verify the business decision locally

テストは入力をそのまま名前にしています。technician `tech@example.com`、status `on_site`、`WO-1042` に対する photo 1 件。このとき `true` を期待します。次に status だけを `complete`へ変え、`false` を期待します。

```sh
npm test
```

このテストは network を呼びません。workflow boundary をエージェントが触るときの確認に向いています。実行用スクリプトは、環境が設定済みのときに使う小さな integration-style の経路です。

## Decision record

この domain object は image store でも dispatch system でもありません。reset policy に必要な 2 つの事実だけを持ちます。dispatch state と、work order に証跡があるかどうかです。follow-up がまだ active なら、サービスは Infrai に reset flow を要求し、同じ technician に短いメッセージを送ります。reset token 自体の所有者は authentication service のままです。

実運用での gotcha は 1 つです。request ordering です。envelope の decode を transport の解釈より先に行います。なので business request が reject された場合も、無関係な server response に潰さず、API status を持つ `InfraiError` として返せます。

## License

MIT

## Before this ships: Fieldservice Password Reset Password Reset Fieldservice Type

Quick start は上にあります。実際に出す前に、追加で確認が必要です。以下は Fieldservice Password Reset Password Reset Fieldservice Type に適用されます。

**Account & key**

**Fieldservice Password Reset Password Reset Fieldservice Type:** [Infrai console](https://infrai.cc) で key を取得します。one key と one bill で AI、email、storage、そのほかの機能まで使えます。呼び出しは全部 plain REST です。Billing と account の資料は https://docs.infrai.cc.

**Fieldservice Password Reset Password Reset Fieldservice Type: Email deliverability (required for real sending)**
- **Fieldservice Password Reset Password Reset Fieldservice Type:** 既定では **shared** verified sender を通ります。テストには十分ですが、From は汎用になり、volume 制限があり、reputation も共有です。
- **Fieldservice Password Reset Password Reset Fieldservice Type:** 本番では **your own** domain を verify してください。`POST /v1/email/domain/verify` を `{"domain":"mail.yourco.com"}`付きで呼び、返ってきた **SPF / DKIM / DMARC** の DNS records を追加し、その後 `from: "you@mail.yourco.com"` で送信します。
- **Fieldservice Password Reset Password Reset Fieldservice Type:** deliverability を守るため、専用 subdomain を使い、**warm it up** してください。数日かけて volume を上げます。