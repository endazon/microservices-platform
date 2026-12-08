---
title: IADR-0712 CI の Claude の認証を静的な秘密から Workload Identity Federation へ移し、2 つの AI のジョブに id-token を戻す（IADR-0708 決定 1 の部分改定）
type: impl-adr
status: Accepted
related_ids: [NFR-18, IADR-0708, IADR-0232]
author: claude
created: 2026-12-08
updated: 2026-12-08
related_specs:
  - ../specs/20261208_claude-ci-workload-identity-federation.md
---

# IADR-0712: CI の Claude の認証を Workload Identity Federation へ移す

> 実装リポジトリ内の意思決定記録（Implementation ADR）。1 ファイル = 1 意思決定。

- 状態: Accepted
- 日付: 2026-12-08
- 決定者: claude（依頼はオーケストレーター 2026-12-08。利用者の指示）

## 起点・関連

- 改定する決定: [IADR-0708](./IADR-0708_ai-job-scopes-bot-pr-and-third-party-image-scan.md) 決定 1（「2 つの AI のジョブから `id-token: write` を外す。
  workload identity・Bedrock・Vertex を使うなら本 IADR を改定して戻す」）。IADR-0708 の決定 2〜5 は有効なまま。
- 前提: [IADR-0232](./IADR-0232_ci-pr-latency-reduction.md)（ジョブの権限の最小化）。
- 作業仕様書: [20261208_claude-ci-workload-identity-federation](../specs/20261208_claude-ci-workload-identity-federation.md)。

## コンテキストと課題

- `claude-code-review.yml`（必須チェック `claude-review`）と `claude-coding.yml` は、Anthropic への認証に Actions シークレット
  （`CLAUDE_CODE_OAUTH_TOKEN` か `ANTHROPIC_API_KEY`）を渡していた。長期の静的な秘密で、失効も回収もリポジトリの外の手作業である。
  ジョブの中では step の env に入り、AI のセッションが読める範囲にあった（IADR-0232 が記録した GitHub のトークンと同じ形）。
- 固定の版のアクション（`4fa93a88…`・v1.0.271）は Workload Identity Federation（WIF）の入力を持つ。GitHub の OIDC トークンを
  Anthropic の短命なアクセストークンへ交換する。利用者は project-planning の試験のワークフロー（run 48058065375・2026-12-08）で、
  同じ federation rule で交換が通ることを確かめた。
- WIF にはジョブの `id-token: write` が要る。IADR-0708 決定 1 は、要らない権限として外したうえで、使うなら改定して戻すと定めていた。

## 決定

1. 2 つの AI のジョブは、Anthropic への認証を WIF で行う。claude-code-action の step に次の 4 つの入力を渡す（2 つのワークフローで同じ値）。
   - `anthropic_federation_rule_id: fdrl_01Mak181wBd3Tdrxg5UJZief`
   - `anthropic_organization_id: cbae0f46-4991-4a6b-af5b-60a42fd3f395`
   - `anthropic_service_account_id: svac_018SAEHUoCk8hTntZc9pq9RY`
   - `anthropic_workspace_id: wrkspc_01X5UU9nc3dkq5RENEhYxQ1v`
   - 値は識別子であって秘密ではない。交換には、federation rule の条件を満たす GitHub の OIDC トークンが要る。よってワークフローに直に書く
     （Actions の変数やシークレットへ置くと、リポジトリの中で値と形を検査できなくなる）。
   - `anthropic_oidc_audience` は書かない（既定の `https://api.anthropic.com`）。
2. 静的な秘密の入力 `anthropic_api_key` / `claude_code_oauth_token` は**消す**。空の値でも残さない。
   - アクション（`base-action/src/workload-identity.ts`）は、どちらかが空でないと警告して federation を使わない。
     書いたままだと、誰かが秘密を登録した時点で WIF が黙って外れ、長期の秘密が戻る。
3. 2 つのジョブの permissions に `id-token: write` を戻す（**IADR-0708 決定 1 の部分改定**）。他のジョブは持たない（JOB_SCOPES の表のとおり）。
   - GitHub への認証は従前どおり `github_token`（`secrets.GITHUB_TOKEN`）。OIDC を App トークンへの交換には使わない。
   - アクションは Claude のセッションの env から `ACTIONS_ID_TOKEN_REQUEST_URL` / `ACTIONS_ID_TOKEN_REQUEST_TOKEN` を消す
     （`base-action/src/parse-sdk-options.ts`）。ID トークンの一時ファイル（`RUNNER_TEMP` の下）は step の終わりに消える。
4. `scripts/scripts.repo.test.js` が固定する: JOB_SCOPES の 2 行の `id-token: write`。IADR-0708 の言明を改めた IADR-0712 の言明
   （`id-token: write`・4 つの入力が在り識別子の形・秘密の入力が無い・`secrets.CLAUDE_CODE_OAUTH_TOKEN` / `secrets.ANTHROPIC_API_KEY` を参照しない・
   2 つのワークフローで値が同じ）と陰性対照。認証の手順の正本は `AI_SETUP.md` で、`CLAUDE.md` へは書かない（#697 の試験）。
5. 認証が 401・federation・subject の不一致で落ちたときは、Anthropic の Console の federation rule の条件を直す。**静的な秘密を足して迂回しない。**
   移行前の Actions シークレットは参照されなくなる。削除は WIF での実行を確かめた後に利用者が行う。

## 代替案

- **秘密の入力を残し、シークレットを消して空にする**: 採らない。アクションの判定は「空でないか」なので今は WIF が使われるが、
  シークレットを登録し直すだけで WIF が黙って外れる。形で止める（試験）ほうが確か。
- **識別子を Actions の変数（`vars.*`）に置く**: 採らない。リポジトリの外の設定になり、2 つのワークフローの一致と形を試験で見られない。
  値は秘密ではないので、隠す利点が無い。
- **静的な秘密のまま（id-token を持たない）**: 採らない。長期の秘密がジョブの env に入り続ける。WIF のトークンは短命で、
  交換の可否を federation rule の条件（リポジトリ・イベント）で縛れる。
- **id-token をジョブではなく step だけに持たせる**: GitHub の permissions はジョブ単位なので、できない。

## 結果

- 試験: `scripts.repo.test.js`（#1581 の JOB_SCOPES・IADR-0712 の言明と陰性対照・#697）。ライブの確かめは、本変更の PR の `claude-review` の実行。
- 残余:
  - AI のセッションは同じユーザーで動く。env から変数を消しても、同じユーザーのプロセスの環境（`/proc/<pid>/environ` 等）を読む道具を
    持てば、OIDC の要求の値に届き得る（本リポでは試していない）。届いた場合に得られるのは、このリポジトリの subject の ID トークンである。
    今それを信頼する相手は Anthropic の federation rule だけで、交換で得るのは、このジョブが AI のセッションのために得るのと同じ
    サービスアカウントの短命なトークンである。
    **このリポジトリの OIDC を信頼する相手（クラウドの IAM 等）を新たに作るときは、AI のジョブがこの ID トークンに届き得ることを前提に条件を絞る**
    （ジョブ・ワークフローの claim で AI のジョブを除く）。
  - federation rule の条件はリポジトリの外（Console）にあり、PR の CI では見えない。`claude-coding.yml` は issue のコメント等で起動し、
    subject がイベントで変わるので、`claude-review` が通っても `@claude` が通るとは限らない（最初の起動で確かめる）。
  - fork の PR ではトークンの権限が読み取りへ落とされ ID トークンを得られない（GitHub の文書の挙動。本リポでは実測していない）。従前の
    「secrets が渡らない」と同じく、認証は成立しない。
  - 課金はサービスアカウントが属する組織・ワークスペースに計上される。`AI_SETUP.md` のプロファイル（`claude-code` / `api`）は、ローカルの認証と課金の区別になる。
