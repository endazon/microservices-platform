---
title: 作業仕様書 — CI の Claude の認証を静的な秘密から Workload Identity Federation へ移し、AI のジョブに id-token を戻す
type: spec
status: in-progress
related_ids: [NFR-18, IADR-0712, IADR-0708, IADR-0232]
author: claude
created: 2026-12-08
updated: 2026-12-08
related_specs:
  - 20261108_ci-review-perms-image-scan.md
  - 20260926_1581_workflow-token-permissions.md
---

# 作業仕様書 — CI の Claude の認証を Workload Identity Federation へ移す

> 着手 2026-12-08（develop `d8044066`）。判断の記録は IADR-0712（IADR-0708 決定 1 を部分改定）。依頼はオーケストレーター（利用者の指示）。

## 起点

- 非機能要件: NFR-18（セキュリティ）。IADR-0708 決定 1 が「workload identity を使うなら本 IADR を改定して戻す」と定めている。
- 参照の形: 利用者が project-planning で試した試験のワークフロー（run 48058065375・2026-12-08・成功）。GitHub の OIDC トークン
  （audience `https://api.anthropic.com`）を、federation rule `fdrl_01Mak181wBd3Tdrxg5UJZief` で Anthropic のアクセストークンへ交換する。

## 着手前の確かめ（今の develop に残っているか）

| 項目 | 結果（develop `d8044066`） |
| --- | --- |
| 2 つの AI のジョブの認証 | `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}` と `anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}` を渡している（静的な秘密） |
| `id-token: write` | 持たない（IADR-0708 決定 1）。`scripts.repo.test.js` の JOB_SCOPES と IADR-0708 の言明が固定している |
| 固定のアクション | `anthropics/claude-code-action@4fa93a88…`（v1.0.271）。入力 `anthropic_federation_rule_id` / `anthropic_organization_id` / `anthropic_service_account_id` / `anthropic_workspace_id`（と既定 `https://api.anthropic.com` の `anthropic_oidc_audience`）を持つ（オーケストレーターが確かめ済み） |
| 静的な秘密との併記 | アクションの `base-action/src/workload-identity.ts` は、`ANTHROPIC_API_KEY` か `CLAUDE_CODE_OAUTH_TOKEN` が空でないと警告して federation を使わない。よって秘密の入力は**消す**（残して空にするのではない） |
| AI のセッションからの OIDC | アクションは Claude のセッションの env から `ACTIONS_ID_TOKEN_REQUEST_URL` / `ACTIONS_ID_TOKEN_REQUEST_TOKEN` を消す（`base-action/src/parse-sdk-options.ts`）。ID トークンの一時ファイルは step の終わりに消える |
| `check-ai-workflow-config.js` | 認証の入力を見る検査は無い（SHA の一致・道具の許可だけ）。直さない |

## 方式

1. `claude-code-review.yml`・`claude-coding.yml` の claude-code-action の step から 2 つの秘密の入力を消し、federation の 4 つの入力を渡す。
   値は識別子（秘密ではない）なのでワークフローに直に書く。2 つのワークフローで同じ値。`anthropic_oidc_audience` は書かない（既定）。
2. 2 つのジョブの permissions に `id-token: write` を戻す。理由（WIF）と、アクションが AI のセッションから OIDC の要求の変数を消すことを注記する。
3. 冒頭の「認証シークレットを登録する」注記と「id-token: write は持たない」注記を書き直す。fork の PR の安全性の注記
   （「secrets が渡らない」）を「ID トークンを得られない」へ直す。
4. 試験（`scripts/scripts.repo.test.js`）:
   - JOB_SCOPES の 2 行に `'id-token': 'write'` を足す。
   - IADR-0708 の言明を IADR-0712 の形へ: `id-token: write` が在る・4 つの入力が在り識別子の形・秘密の入力が無い・`secrets.CLAUDE_CODE_OAUTH_TOKEN` /
     `secrets.ANTHROPIC_API_KEY` を参照しない・2 つのワークフローで値が同じ。bot の PR の扱いの言明はそのまま。
   - 陰性対照: id-token を外す・秘密の入力を戻す（値が空でも）・4 つの入力のどれかを消す・値を式に変える・コメントへ退避する・片方だけ別の rule を指す、で赤。
   - #697 の「認証の詳細が CLAUDE.md へ戻っていない」: AI_SETUP.md が WIF の入力・`id-token: write`・旧い秘密の名前（登録しないことの名指し）を持ち、
     CLAUDE.md がどれも持たないこと。
5. 文書: `AI_SETUP.md`（§1 の注・§2 の能力マトリクス・§3 に「CI の Claude 認証」を足し、プロファイル別の表を直す）、`docs/ai-workflow.md`
   （着手前の確認・プロファイルの表・ツールの表・権限の表・トラブルシュートの行・trace ブロック）、`scripts/apply-profile.sh` のログの 1 行。
6. 記録: IADR-0712 を起こし、IADR-0708 に日付つきの追記を置き（状態は `Accepted` のまま）、索引に IADR-0712 の行を足す。

## 母集合（規則 9・10）

誤りの側の文字列で、追跡下の全ファイルを引いた（`git grep -n -i` に `CLAUDE_CODE_OAUTH_TOKEN|ANTHROPIC_API_KEY|claude_code_oauth_token|anthropic_api_key|setup-token|id-token|workload identity`。
除外は `CHANGELOG.md`（生成物）・`.ai-context/specs/`（確定済みの記録）・`src/ai-stock-trading`（submodule。別リポジトリ））。

| 当たり | 扱い |
| --- | --- |
| `.github/workflows/claude-code-review.yml`・`claude-coding.yml` | 直す（方式 1〜3） |
| `scripts/scripts.repo.test.js`（JOB_SCOPES・#697・IADR-0708 の言明） | 直す（方式 4） |
| `AI_SETUP.md`（§2 の表・§3 のプロファイルの表・一方のみの注） | 直す |
| `docs/ai-workflow.md`（45・63・64・103・280・281・315 行） | 直す |
| `scripts/apply-profile.sh` の 86 行 | 直す |
| `.ai-context/adr/IADR-0708`（本文・title）・索引の IADR-0708 の行 | 本文は凍結。追記だけを置く。title と索引の行は当時の決定の要約として残す（IADR-0056 の部分改定と同じ扱い） |
| `scripts/ai-adapters/run-worker-claude.sh`（ローカルの CLI の認証） | 対象外（CI の認証ではない） |
| `scripts/k8s-local-up.sh`・`deploy/**`・`.env.example`・`docs/how-to/local-development.md`・`docs/operations/local-sso-recovery-runbook.md`・IADR-0096・IADR-0504 の `ANTHROPIC_API_KEY` | 対象外（製品の LLM ゲートウェイの鍵。CI の Claude の認証ではない） |
| `scripts/scripts.repo.test.js` 15159 行の `ANTHROPIC_API_KEY` | 対象外（製品の鍵の漏れの検査の探針） |

2 軸目（語を変えて引いた）: `認証シークレット|OAuth|サブスク|従量課金|sk-ant`。新たに当たったのは `AI_SETUP.md` §1 の注
（「設定するシークレットと課金方式だけが異なる」）で、直した。`.claude/hooks/guard-secrets.js`（鍵の形の検出）・`AGENTS.md`・
`.github/ISSUE_TEMPLATE/ai-implementation.yml`・`docs/ai-workflow.md` の「サブスク / API」の語（プロファイルの名前）は認証の手順ではないので対象外。
`docs/ai-orchestration.md`・`.github/copilot-instructions.md` には CI の Claude の認証の記述が無い（当たりなし）。

## 受け入れ基準

| # | 基準 | 試験 |
| --- | --- | --- |
| AC1 | 2 つの AI のジョブが `id-token: write` を持ち、JOB_SCOPES の表と一致する | `scripts.repo.test.js` の #1581 の JOB_SCOPES・IADR-0712 の言明 |
| AC2 | claude-code-action の step が federation の 4 つの入力を識別子の形で渡し、2 つのワークフローで同じ値である | IADR-0712 の言明 |
| AC3 | `anthropic_api_key` / `claude_code_oauth_token` を渡さず、`secrets.CLAUDE_CODE_OAUTH_TOKEN` / `secrets.ANTHROPIC_API_KEY` を参照しない | 同上 |
| AC4 | 陰性対照: id-token を外す・秘密の入力を戻す・入力を消す／式にする／コメントへ退避する・片方だけ別の rule、で赤。bot の PR の扱いの対照は従前どおり赤 | IADR-0712 の陰性対照 |
| AC5 | 認証の正本は AI_SETUP.md で、CLAUDE.md に認証の詳細が無い | #697 の試験 |
| AC6 | 既存の試験が全部緑 | `REQUIRE_REPO_TESTS=1 node scripts/scripts.test.js` |
| AC7 | この PR の `claude-review` が WIF で認証して完走する（ライブの確かめ。federation rule の条件はリポジトリの外にある） | PR の run |

## 残余

- federation rule の条件（subject・ブランチ・イベント）は Anthropic の Console にあり、リポジトリからは見えない。AC7 は `pull_request` の subject だけを確かめる。
  `claude-coding.yml`（issue_comment 等。subject はイベントで変わる）の認証は、最初の `@claude` の起動で確かめる。
- 移行前の Actions シークレット（`CLAUDE_CODE_OAUTH_TOKEN` / `ANTHROPIC_API_KEY`）は参照されなくなる。削除は WIF の確かめの後に利用者が行う。
