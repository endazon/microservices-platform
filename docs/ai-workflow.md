<!-- trace:
adrs: [ADR-0048, ADR-0118]
iadrs: [IADR-0635, IADR-0067, IADR-0180, IADR-0232, IADR-0240, IADR-0470, IADR-0505, IADR-0507, IADR-0508, IADR-0568, IADR-0578, IADR-0625, IADR-0708, IADR-0712]
specs: [20261208_claude-ci-workload-identity-federation, 20261108_ci-review-perms-image-scan, 20261030_2148_ci-deploy-details, 20261025_2244_e2e-live-paths-system-under-test, 20261022_ci-workflow-trust-and-injection-hardening, 20261012_1910_static-checks-off-critical-path, 20261008_1796_integration-gate-hardening, 20261008_1788_integration-all-skip-gate, 20261007_1768_codeowners-static-checks-gate, 20261001_1686_ci-build-artifact-reuse, 20260928_issue-1686_knowledge-test-sharding, 20260927_issue-1617_t25-chance-red-rerun-and-monthly-summary, 20260926_issue-1588_grafana-rule-verify-and-workflow-read-scopes, 20260926_1581_workflow-token-permissions, 20260926_issue-1551_submodule-backend-pr-ci, 20260909_issue-1345-1348_ci-governance-audit-followups, 20261020_2005_age-apkindex-watch, 20261024_2026_e2e-live-workflow]
issues: [#2148, #2244, #1910, #1796, #1775, #1788, #1768, #1686, #1617, #1588, #1581, #1551, #268, #719, #783, #1019, #1345, #1346, #1347, #1348, #1352, #2005, #2026, planning#286]
-->

# AI 駆動の実装ワークフロー（Runbook）

このリポジトリは **実装の大半を生成 AI に任せる**前提で構成している。本書は、計画書から実装・マージまでを AI 中心で回すための運用手順と、全自動化に有用なツールをまとめる。

## 全体フロー

```text
計画リポ(project-planning)
   │  gen-issues / 手動
   ▼
GitHub Issue（[ai-impl] / ai-implement ラベル）
   │  @claude メンション
   ▼
AI 実装（claude-code-action）
   ├─ 作業仕様書を作成（/new-spec）         ← 着手前に必須
   ├─ 必須仕様書・実装ADR を作成/更新
   ├─ ブランチ作成・実装・テスト（起点ID をトレース）
   └─ /verify（ビルド/テスト/lint・受け入れ基準照合）
   ▼
Pull Request
   ├─ AI 自動レビュー（claude-code-review）
   ├─ CI ゲート（ci: lint/build/test/coverage、security: gitleaks/dependency-review、CodeQL）
   └─ 人間レビュー（CODEOWNERS、AI特有リスクの確認）
   ▼
マージ → CHANGELOG / OpenAPI 自動更新
```

## 手順

### 0. 初期セットアップ（プロファイル選択 ＋ `.example` の有効化）

**初回チェックリスト**（着手前に上から順に確認する）:

- [ ] repo-template の中身をこのリポジトリ直下にコピー済みである（`.claude/` `.github/` `docs/` など）。
- [ ] 計画リポ（`project-planning`）を参照できる（**本リポは planning に依存しない**）。GitHub 上の URL または隣接クローン（既定 `../project-planning`）で計画書の該当 ID を開いて確認する。
- [ ] `AI_SETUP.md` で利用可能な AI を宣言し、`bash scripts/apply-profile.sh <profile>` を実行済みである。
- [ ] CI 系を有効化済みである（`ci.example.yml` / `codeql.example.yml` の `.example` を外す）。
- [ ] Claude の CI 認証（Workload Identity Federation）の Anthropic 側の設定（federation rule がこのリポジトリを許すこと）が済んでいる。GitHub Secrets に Claude の静的な秘密は登録しない（手順は `AI_SETUP.md`。Copilot 利用時はリポジトリで Copilot を有効化）。
- [ ] 環境セットアップ（`scripts/setup.sh`）が通り、ビルド・テストが実走できる。

**最初に `AI_SETUP.md` で利用可能な AI（プロファイル）を宣言する。** プロファイルにより有効化するファイルとシークレットが変わる。
本書の Claude 系ワークフローは役割スロット（orchestrator / worker / reviewer）の**既定エンジン実装**であり、エンジンの差し替え・フォールバックは `ai-roster.json` と [`docs/ai-orchestration.md`](ai-orchestration.md)（正本）に従う。
`*.example` ファイルは拡張子から `.example` を外すと有効になる（GitHub Actions は `.github/workflows/*.yml` のみ実行する）。`scripts/apply-profile.sh` で自動化できる。

技術非依存の CI 系は全プロファイル共通で有効化する。

```bash
git mv .github/workflows/ci.example.yml     .github/workflows/ci.yml
git mv .github/workflows/codeql.example.yml .github/workflows/codeql.yml
```

`security.yml`・`changelog.yml`・`openapi.yml` はそのまま有効。ベンダー起動系はプロファイルで分岐する。

| プロファイル | 有効化するファイル | CI の認証 |
| --- | --- | --- |
| `claude-code`（サブスク） | `claude-coding.example.yml` / `claude-code-review.example.yml` | Workload Identity Federation（`id-token: write` と 4 つの識別子。秘密は登録しない） |
| `api` | 同上 | 同上（プロファイルの違いはローカルの認証と課金だけ） |
| `copilot` | `copilot-setup-steps.example.yml` | （リポジトリで Copilot を有効化） |

```bash
# 例: Claude（サブスク or API）— apply-profile.sh が claude*.yml を有効化
bash scripts/apply-profile.sh claude-code   # or: api

# 例: GitHub Copilot
bash scripts/apply-profile.sh copilot
```

### 1. タスクを起票する

- 計画リポ側で `/handoff <project>`（または `node tools/impl-handoff-kit/generators/handoff.js <project>`）を実行し、`ai-context/<project>/issues.json` を生成 → `gh` / GitHub MCP で起票。
- または「AI 実装タスク」テンプレート（`.github/ISSUE_TEMPLATE/ai-implementation.yml`）で起票。

### 2. AI に着手させる（プロファイル別）

- **Claude（サブスク / API）**: Issue / PR で `@claude このタスクを実装してください` とコメントする（`claude-coding.yml` が応答）。
- **GitHub Copilot**: Issue を Copilot にアサインする（coding agent が `copilot-setup-steps.yml` の環境で起動）。
- いずれも AI は次を行う: 計画書を読む → 作業仕様書を作成 → 必須仕様書・実装ADR を整備 → 実装 → テスト → 検証（Claude は `/verify`、Copilot は CI / DoD）。

### 3. レビューとゲート

- PR を開くと AI 自動レビュー（`claude-code-review.yml`）が走る。
- CI（`ci.yml`）・イメージビルド（`images.yml`）・PR タイトル（`pr-title.yml`）・セキュリティ（`security.yml`）が green であることを必須にする
  （**`codeql.yml` は `paths:` を持つため必須にしない** —— 後述の必須チェック表を参照）。
  `pr-title.yml` はスカッシュ後件名の唯一の予防線であり（中間コミットは force push 禁止で事後修正できない）、
  全 PR で起動するため必須チェックに指定してよい（後述「必須チェックに指定する際の注意」）。
- 人間は PR テンプレートの「レビュアー向け（AI実装の確認観点）」で最終確認する。

### 4. マージ後

- `changelog.yml` が `CHANGELOG.md` を、`openapi.yml` が `docs/api/openapi.yaml` を自動更新する。

## 全自動化のための推奨ツール・設定

| 目的 | ツール / 設定 | 備考 |
| --- | --- | --- |
| AI 実装の起動（Claude） | `anthropics/claude-code-action`（`claude-coding.yml` / `claude-code-review.yml`） | Anthropic への認証は Workload Identity Federation（GitHub の OIDC トークンを短命なアクセストークンへ交換する。`anthropic_api_key` / `claude_code_oauth_token` を併記すると WIF が使われないので書かない）。🔴 **40 桁の commit SHA で固定する。浮動タグへ戻さない**（上流が壊れた版を指した瞬間に必須チェックが全 PR で落ちる。固定と 2 か所の一致は `check-ai-workflow-config.js` が検査する） |
| AI 実装の起動（Copilot） | Copilot coding agent（Issue 割当）＋ `copilot-setup-steps.yml` | リポジトリで Copilot を有効化 |
| 対話的に AI 実装 | Claude Code（CLI / Web / IDE）/ Copilot（IDE） | Web は SessionStart hook（`scripts/setup.sh`）で環境準備 |
| 再現可能な環境 | devcontainer / GitHub Codespaces（`.devcontainer/`） | AI がビルド・テストを実走できる |
| 暴走防止（ローカル） | `.claude/hooks/`（guard-bash / guard-secrets / check-impl）＋ `settings.json` の permissions | 破壊的操作・秘密情報・仕様書なし実装を抑止 |
| 品質ゲート | CI 必須チェック ＋ ブランチ保護 | 下記「必須チェックの有効化」 |
| 秘密情報 | gitleaks（`security.yml`）＋ `.gitignore`（`.env` 等） | 鍵の混入・コミットを防ぐ |
| 脆弱性 | dependency-review（`security.yml`）＋ CodeQL ＋ Dependabot | 供給網・SAST |
| 完了の定義 | `docs/DEFINITION_OF_DONE.md` ＋ `/verify` | AI 自身の完了前検証 |
| トレーサビリティ | `/trace-check`・`/adr-check`・`.claude/rules/traceability.md` | 計画と実装の整合 |
| `docs/` の非表示メタデータ | `scripts/check-trace-blocks.js`・`scripts/gen-knowledge-graph.js` | trace ブロックの文法・値域・可視本文への ID 残存（CI の `static-checks` ジョブ） |
| 計画への環流 | `/plan-feedback`（実装→計画） | 計画リポジトリへ GitHub issue で起票する（本リポジトリに記録ファイルは残さない） |

### 必須チェックの有効化（人手の検証を最小化する要）

> **★［2026-08-30 更新 / #936］配備した。** 本節は「推奨設定」ではなく**現在の設定**である。
> 下表の 8 件を必須チェックにし、`enforce_admins` を有効にした（**管理者も迂回できない**）。
> **件数は表から数え直す**（#936 で `scripts-tests` を足したのに「7 件」が残った。#1348。
> 表の行数と本文の件数、表のジョブ名と実物は `scripts/check-workflow-job-refs.js` が突合する）。
> 直前まで、この節は「推奨設定であって現在そうなっているではない」と断っていた。
>
> | 設定 | 値 | 理由 |
> | --- | --- | --- |
> | 必須チェック | 下表の 8 件 | いずれも `paths:` を持たず `reopened` を含む＝**全 PR で起動する**ことを実測で確認した |
> | `enforce_admins` | **`true`** | `false` だと「赤いままマージを打てば通る」が残る。このリポジトリの操作主体は管理者権限を持つため、**`false` では統制にならない** |
> | `required_pull_request_reviews` | **`null`**（承認必須にしない） | 🔴 **下の推奨（Code Owners レビュー必須）から意図的に外れる。** 人間が 1 人であり、承認必須にすると**全 PR がその人の手作業待ち**になって流れが止まる。#936 の主題は「CI が機械的に強制されていない」ことであり、レビュー要件は別の政策判断である |
> | ルールセット `develop-rule` の `pull_request` 規則 | 承認 **1** 件・**コードオーナーの承認**・最終 push 後の承認・スレッドの解決を要求。**管理者ロールは `bypass_actors` で `exempt`**（2026-10-07 にルールセット API で実測） | classic 保護とは**別の層**であり、上の `null` と並んで効く。`.github/CODEOWNERS`（`* @endazon`）を置いたので（#1768）、コードオーナーの承認は対象者 0 人の空振りではなくなった。**ただし管理者ロールは `exempt` のため、管理者がマージする PR には承認もコードオーナーの承認も機械的には課されない**（結果として上の `null` と同じ挙動になる）。`exempt` の是非は利用者の判断であり、ここでは決めていない。なお同じルールセットの必須 check は `image-build` の 1 件だけで、classic 側の 8 件と `enforce_admins` は classic 保護の API が 403 を返すため同日には再測定できていない |
> | `strict` | `false` | 強制すると、待ち行列の全 PR が 1 本着地するたびに base 取り込みと CI 再走を強いられる。FIFO の規律は運用側が持つ |
>
> **リスクを 1 つ受け入れている**: `claude-review` を必須にしたため、**AI レビューの実行基盤が落ちると
> 全 PR がマージ不能になる**。解除は管理者の API 1 回（`gh api -X PUT .../protection`）で戻せる。

GitHub の **ブランチ保護ルール**（Settings → Branches → Add rule）で以下を推奨設定する。

- Require a pull request before merging（直接 push 禁止）
- Require status checks to pass before merging → **下表の check 名**を必須に
- Require review from Code Owners（`.github/CODEOWNERS` は配置済み。管理者ロールの例外は上の表）
- Require conversation resolution before merging

#### ★ 指定するのは「check の名前」であって「ワークフローの名前」ではない

**ここを取り違えると develop が恒久的にマージ不能になる。**
GitHub Actions が report する status check の context は**ジョブ側の名前**であり、
`ci.yml` の `name: CI` のような**ワークフロー名は context として存在しない**。
存在しない context を必須に指定すると、**永久に pending のままマージできなくなる。**

| 必須にする check 名 | 出所 | 備考 |
| --- | --- | --- |
| `build-and-test` | `ci.yml` | ビルドとテスト。**全 PR で起動する**。集約ジョブであり、本リポジトリの実体のユニット（行列 `backend-build`。テストをシャードに分けるユニットはシャードごとに 1 脚で、割り当ては `scripts/backend-test-shards.json`。脚は必須ではないので脚の名前が変わっても恒久 pending にはならない）と、`backend.slnx` 全体を建てる行列 `backend-verify-build`（シャードの脚は自分の試験プロジェクトが参照する範囲だけを建てるため、全体のビルドはこちらで検証する。脚と並列に走る）に加えて、**submodule ユニットを本リポジトリの構成で建てる `submodule-backend-build`** の結果も拾う。後者は gitlink・`.gitmodules`・`src/Directory.*`・`global.json`・`ci.yml` を触る PR でだけ走り、それ以外では skipped（合格として扱う。`images.yml` の `image-build` と同じ形）。**依存ゼロの node 検査器の集約 `static-checks` の結果も拾う**（下の取り消し線の行）。**ユニットの雛形を配置後の位置で建てる `template-backend-build` の結果も拾う**（［2026-10-30 追加］。従前はどこからも拾われず、赤でもマージを止めなかった。全 PR で起動し 30 秒弱で終わるので律速にならない）。check 名は変わらない |
| `lint` | `ci.yml` | `dotnet format --verify-no-changes` ほか |
| `commit-messages` | `ci.yml` | 件名規約（スカッシュ前の中間コミット） |
| `pr-title` | `pr-title.yml` | スカッシュ後件名の唯一の予防線 |
| `image-build` | `images.yml` | サービスイメージのビルド検証（compose を単一情報源とする独立ワークフロー）の集約ジョブ |
| `scripts-tests` | `ci.yml` | 🔴 **#936 で追加。** 検査器そのものの単体試験（`scripts.test.js` の 664 件）と、**`check-adr-numbering` / `check-doc-updated` / `check-landed-subjects` の実データ判定**がここで走る。`paths:` を持たず全 PR で起動し、matrix でもない。**これを必須にしないと、採番の欠番・`updated:` の据え置き・着地件名の規約違反が赤いまま着地できる**（#936 の作業中に前 2 者が実際に赤くなった） |
| `static-checks-units` | `ci.yml` | submodule 取得が要る静的検査の集約ジョブ（unit 依存方向・chart / overlay のレンダリング＋スキーマ突合・unit サービス所有権）。`paths:` を持たず全 PR で起動し、matrix でもない |
| ~~`static-checks`~~ | `ci.yml` | **単独の check 名としては必須にしない。`build-and-test` の `needs` で拾う**（#1768）。所有者のブランチ保護の変更なしに門へ入れるためである。**律速にならないことは前提ではなく、実測で保つ。** 2026-10-07 の配線時は所要 65〜80 秒で、`build-and-test` の開始より前（最小 28 秒前）に終わっていた。その後、ステップ「Smoke-test k8s-local-up opt-in gates」（`scripts/k8s-local-up.test.js`）の試験の積み増しで所要が 117〜149 秒に伸び、PR の run 30 本中 13 本で律速になった（`build-and-test` の開始を 10〜27 秒遅らせた）。同試験を CPU 数ぶんの子プロセスで並列に走らせるようにして、段は約 110 秒から 43 秒、`static-checks` は 76 秒に戻った（2026-10-12 実測。他の needs の終了は直近 30 本で最小 113 秒）。並列の段数は `K8S_UP_TEST_SHARDS` で変えられる（1 で直列）。`build-and-test` が遅くなれば `check-ci-latency.js` の監視に現れる。**`static-checks` が赤なら `build-and-test` も赤になる**ので、原因は `static-checks` のステップ名で探す。表のこの主張と `ci.yml` の `needs` は `check-workflow-job-refs.js` が突合する |
| ~~`CodeQL`~~ | `codeql.yml` | **必須にしない（#719 で除外へ変更）**。`pull_request` に `paths:` を持つため、コード変更の無い PR では check 自体が report されず、必須指定すると恒久 pending になる。集約 check 名 `CodeQL`（ジョブ名 `Analyze (csharp)` と別物）である点は従来どおり。網羅は push（develop/main）と週次 schedule の全量解析が担保する |
| ~~`e2e-live`~~ | `e2e-live.yml` | **必須にしない**。稼働環境（使い捨ての統合スタック）に依存する赤で PR を止めない（live の E2E の実行層の方針）。`pull_request` は live の土台と試験される側（スタックが建てるイメージの中身・起動器と配備物）を変える PR に `paths:` で絞って走るので、必須にすると恒久 pending にもなる。日次・dispatch の失敗は issue になる |
| `claude-review` | `claude-code-review.yml` | **完了**を担保する（後述の注意を必ず読むこと） |

> **★ `CI` / `Security` / `Images` / `PR Title` を指定してはならない。** いずれも**ワークフロー名**であり、
> **check としては存在しない**（PR #704 が report した check 名 28 件を全数で突き合わせて確認・2026-08-11）。
> `security.yml` を必須にしたい場合は、ジョブの表示名 `Secret scan (gitleaks)` /
> `Dependency review` / `Vulnerable transitive dependencies` を個別に指定する。

#### ★ `claude-review` を必須にする場合の注意

- **担保できるのは「レビューが完走したこと」だけで、「指摘が無いこと」ではない。**
  AI レビューは **🔴 の指摘があっても success を返す**（採否の判断は人が行う）。
  **必須にしても 🔴 のままのマージは止まらない。**
- **必須にする前に、`types:` に `reopened` があることを確認する。** 無いと、再オープンされた PR で
  check が report されず**永久 pending**になる（#705 で是正済み。**回帰テストで固定している**）。
- AI の実行基盤が落ちている間は**全 PR がマージ不能**になる。トークン失効・レート超過も同じで、
  止めてよい範囲かを決めてから必須にすること。

#### 必須チェックに指定する際の注意

- **「その PR で起動しないことがある」チェックを必須にしてはならない。** GitHub は必須チェックが
  report されるまでマージを許さないため、**起動しなければ永久に pending のままマージ不能**になる。
  実際に踏みうる原因は 2 つあり、**どちらも結果は同じ**である。
  1. **`paths:` フィルタ** —— 対象パスに触れない PR では起動しない。デプロイ用・フロントエンド用など
     特定ディレクトリだけを対象にするワークフローが該当する（`frontend.yml` 等は**意図してそう設定して
     おり、必須にしないことで正しく運用されている**）。
  2. **`types:` の取りこぼし** —— `reopened` が無いワークフローは、再オープンされた PR で起動しない。
     **`pull_request` で起動する全ワークフローが `reopened` を含むことを回帰テストで固定している**（#705）。
- **`pr-title.yml` は必須チェックに指定してよい。** 全 PR で起動し、かつスカッシュ後件名の唯一の
  予防線である（中間コミットは force push 禁止で事後修正できない）。
- **マトリクスジョブ（`build (<service>)`）は指定しない。** 対象の増減で名前が変わる。
  集約ジョブ（`image-build`）を指定する。
- **bot 作成 PR で `if:` によりジョブごとスキップされたチェックは、必須チェック上「合格」として扱われる**
  ためマージは止まらない。bot を除外する条件を書いてもブランチ保護と矛盾しない。

#### バックエンドのカバレッジ床の強制点（統制と、現在の実現手段）

**床の正本は `src/coverage-floor.json` の `backend`**（値をここへ写さない）。判定器は `scripts/check-coverage-floor.js`。

| 経路 | 契機 | 床の扱い | 備考 |
| --- | --- | --- | --- |
| `ci.yml` `build-and-test` | 全 PR | **報告のみ**（`--report-only`） | 門を回収先の 1 か所に置く方針（床を 2 つ並べない）。［2026-10-30 実測］PR の単体試験だけの値は line 95.07% / branch 85.19% で床（line 90 / branch 75）を上回り、従前の「当てると必ず割れる」は現状では成り立たない。PR で強制するかは方針の判断である |
| `integration.yml` `integration` | `develop` への push・日次 | **強制**（床割れ・統合試験の全 skip・依存不足の skip・統合試験の一覧の失敗は失敗） | 🔴 **post-merge であり、PR をマージ前に止める経路ではない** |

**統制の現状を正直に書く**: **PR をマージ前に止める床の経路は 0 本である**。床は「マージ後に検知して issue を立てる」統制であって、
「割れた PR を止める」統制ではない。**PR 段階で強制する政策**（`integration` を必須 check にする——所要 8〜9 分がマージ待ちに乗る／
PR 側に床相当の step を置く——床が 2 つ並ぶ）は**利用者の裁定事項**であり、裁定が降りるまで本節の形を維持する。

**配備済みの手段と暫定手段**:

- **integration が赤くても床は評価する**（`integration.yml` の床 step は `!cancelled()` で走る。テストが落ちたユニットが
  あっても残りのユニットを走らせ切る）。従前は前段が落ちるとそのコミットでは床が 1 度も測られなかった。
- **レポート件数を期待値（`src/` 配下の `*Tests.csproj` 数）と突き合わせる**。同じテストプロジェクトの二重実行は床では
  見えない（重複排除で分母が倍にならない）ため、件数で止める。期待値は手で写さず判定器が導出する。
- **床は統合テストが全 skip でも割れない**（単体試験で満たせる）。そこで `integration.yml` は床とは別に
  `scripts/check-integration-executed.js` で、ユニットごとに `Category=Integration` の宣言・実走・skip（うち依存不足）を
  Step Summary へ出し、**実走 0 件か依存不足の skip が 1 件でも出た実行を赤にする**（テストが赤くても評価する）。
  統合試験の一覧の取得がユニットの一部でも失敗した実行（一覧の終了コードが 0 でない・名前も「該当なし」も返さない試験プロジェクトがある）も赤にする。
  依存の判定は CI でもローカルと同じであり（CI だからと Docker を「ある」とは見なさない）、CI で依存が欠ければ試験は skip になってこの検査が赤にする。
- **床割れ・テスト失敗は `ci-failure` issue に残る**（`ci-failure-issue.yml`）。放置は週次の定期棚卸し（`backlog-audit.yml`）が列挙する。
- **暫定手段（PR 段階）**: レビュー時に `build-and-test` の Step Summary「バックエンドのカバレッジ」を目視し、実測が床を下回る
  PR は理由（統合テストぶんの不足か、被覆の実減か）を PR 本文に書く。

#### API から設定する場合

UI と等価の設定は REST でも行える（`admin:repo` 相当の権限が要る）。

```console
$ gh api -X PUT repos/<owner>/<repo>/branches/develop/protection \
    --input protection.json
```

`protection.json` の `required_status_checks.contexts` に**上表の check 名をそのまま並べる**
（ワークフロー名を書かないこと）。`strict: true` にすると base の最新化も要求する。

#### 設定を AI ができるかは環境で変わる（最後の測定: 2026-08-30 / #936）

**［2026-08-30 更新］3 点のうち 2 点が変わり、AI が設定できるようになった。** 本節の手順で実際に配備した。
**旧記述（2026-08-11 / #705）は「本リポの実装セッションからは設定を変更できない」と結論していた。**
結論だけ差し替えず、**何がどう変わったか**を残す —— 環境が戻れば結論も戻るためである。

| 経路 | 2026-08-11 | **2026-08-30（再測定）** | 種別 |
| --- | --- | --- | --- |
| MCP の GitHub ツール | branch protection / ruleset を扱うツールが**無い** | **変わらず無い**（`ToolSearch` で `branch protection` / `ruleset` / `required status` を引き、返った 6 件のいずれも該当せず） | **能力の不在** |
| `gh` / `hub` CLI | **どちらも入っていない** | 🔴 **`gh` が入った**（`/c/Program Files/GitHub CLI/gh`・`gh version 2.95.0`）。`hub` は引き続き無い | **能力の不在 → 解消** |
| GitHub API を直接叩く | **セッション指示が禁じている**（GitHub 操作は MCP ツール経由に限る） | 🔴 **禁じられていない。** さらに本作業では**利用者が明示的に許可した** | **規則による禁止 → 解消** |

**能力の不在は環境が変われば消えるが、規則の禁止は指示が変わらない限り残る。**
**混ぜて「できない」と書かない** —— この書き分けがあったおかげで、
再測定で「どちらの理由が消えたのか」を項目ごとに言えている。

**棚卸しのたびに測り直す**こと。再測定の手順:

1. `ToolSearch` で `branch protection` / `ruleset` / `required status` を引き、**MCP ツールの有無を全数で確認**する
2. `command -v gh hub` で CLI の有無を見る
3. セッション指示が GitHub API の直接利用を許しているか読み直す

**3 点とも塞がっている間は、設定は人が行う**（本節の手順をそのまま渡せばよい）。
**塞がっていない場合でも、`enforce_admins` や必須 check の増減は運用の形を変えるため、利用者の同意を取ってから行う。**

### ワークフローのトークン権限（`GITHUB_TOKEN`）

**リポジトリの既定（`default_workflow_permissions`）は `write` のままである。** 絞るのは各ワークフローの YAML であり、
次の 4 点を `scripts/scripts.repo.test.js` が全ワークフローについて検査する（`scripts-tests` で走る）。

1. **ワークフロー単位は `permissions: { contents: read }` だけ**にする。書かないと全ジョブが既定の `write` で走る。
2. **書き込みと、`contents: read` 以外の読み取りは、要るジョブにだけジョブ単位で置く。** そうしたジョブは検査側の表で
   スコープまで名指ししており、表に無いスコープを足しても、**要る読み取りを外しても**落ちる（増減させるときは表を同時に直す）。
   読み取りまで固定するのは、要る読み取りが欠けても PR の CI は緑のまま通り、週次・日次の実行で初めて落ちるからである。
3. `write-all` / `read-all` の一括指定は使わない。
4. **`contents: write` を持たないジョブの checkout は `persist-credentials: false`** にする（資格情報を `.git/config` へ残さない。
   取得する submodule は public なので認証なしで取れる）。例外は Copilot のセットアップ手順の 1 つだけで、検査側に理由とともに名指ししてある。
   🔴 **AI レビューのジョブでは、これでトークンが作業ツリーから消えるわけではない。** レビューのアクションが起動時に
   `origin` をトークン入りの URL へ書き換えるため、同じトークンが `.git/config` に残る（手順の環境変数にも在る）。
   設定は規則を一律に保つために残しており、トークンを縛っているのはジョブの権限の範囲とジョブ終了での失効である。

`contents: read` 以外のスコープを持つジョブ（2026-12-08 時点）:

| ジョブ | 書き込み | 読み取り（`contents` 以外） | 何に使うか |
| --- | --- | --- | --- |
| `claude-code-review.yml` の `claude-review` | `pull-requests` / `issues` | `actions` / `checks` | レビューのスティッキーコメント・レビュー・issue の起票。CI の状態を読む道具の導入条件。`id-token: write`（Anthropic への認証の Workload Identity Federation。アクションは AI のセッションの環境から ID トークンの発行の変数を消す）。作成者か起動した者が bot の PR では走らない（check は skipped＝合格。bot の PR の確認は人のレビュー） |
| `claude-coding.yml` の `claude` | `contents` / `pull-requests` / `issues` | `actions` | 実装ブランチの push・PR / issue へのコメント。自分の PR の CI 失敗を読む。`id-token: write`（レビューと同じ Workload Identity Federation） |
| `changelog.yml` の `changelog` | `contents` / `pull-requests` | — | 更新ブランチの push・更新 PR・タグ時の Release |
| `openapi.yml` の `openapi` | `contents` / `pull-requests` | — | 更新ブランチの push・更新 PR |
| `obsidian-plugin-release.yml` の `release` | `contents` | — | Release と資産 |
| `codeql.yml` の `analyze` | `security-events` | `actions` | 解析結果のアップロード |
| `third-party-image-scan.yml` の `scan` | `security-events` | `actions` | 第三者のイメージの走査の結果（SARIF）のアップロード（週次・手動の実行だけ） |
| `backlog-audit.yml` の `audit` | `issues` | `pull-requests` | 棚卸し issue と計画 ID レンジのずれの専用 issue の更新・PR の列挙 |
| `ci-latency-watch.yml` の `watch` | — | `pull-requests` / `checks` | PR 一覧と check-runs を読む（足りないと 403） |
| `age-apkindex-watch.yml` の `watch` | `issues` | — | platform-backup の age の版と Alpine の APKINDEX のずれの専用 issue の起票・上書き |
| 各ワークフローの `report-failure` と `ci-failure-issue.yml` の `report` | `issues` | `actions` | 後段の失敗の起票と、失敗したジョブ名の取得 |
| `integration-stack-rerun.yml` の `rerun` | `actions` / `issues` | — | 統合スタックの所要時間の判定だけが赤の実行を 1 回だけ再実行し（失敗したジョブの再実行）、結果を起票済みの issue へ書く。実行・ジョブ・ログの読み取りも同じトークンで行う |

🔴 **再利用ワークフロー `ci-failure-issue.yml` の `report` が要求する範囲は、呼び出し側の `report-failure` すべてが与える。**（本数は導出値なので書かない）
要求が呼び出し側の上限を超えると、呼び出し側の実行が起動時に失敗する。この一致も同じ検査が突き合わせる。

🔴 **`changelog` / `openapi` / `release` / `report-failure` は develop・main・タグへの push、日次・週次、手動実行でしか走らない。**
**`rerun`（`integration-stack-rerun.yml`）は統合スタックの実行が終わったとき（`workflow_run`）にしか走らない。**
PR の CI ではこれらの権限が足りているかを確かめられない。権限を変えたら、次にそのワークフローが走ったときに結果を見ること。

### 検査器の配線・CHANGELOG の是正（別紙）

**規約の本文は [`.claude/rules/traceability.md`](../.claude/rules/traceability.md)、配線と運用の詳細は
[`docs/traceability-appendix.md`](traceability-appendix.md) が持つ。**
本書は技術スタック固有の CI 配線を扱うため配布先ごとに差分を持つ。**［2026-08-21 変更］別紙も
キットとのバイト一致を前提としない** —— 資料再編の計画 ADR 決定 6 でキットは bootstrap 専用となり、
バイト一致の同期検査は退役した。別紙は本リポジトリ固有の節（`docs/` の trace ブロック等）を持つ。

## よくある詰まり（FAQ）

| 症状 | 対処 |
| --- | --- |
| スラッシュコマンド（`/new-spec` 等）が出ない | repo-template の `.claude/` をリポ直下にコピーしたか確認し、Claude Code を再起動して読み直す。 |
| 計画書（`projects/<name>`）を参照できない | 本リポは planning に依存しない。隣接クローン（既定 `../project-planning`）を用意するか、GitHub 上の URL で該当ページを開いて確認する。 |
| CI / AI ワークフローが起動しない | `.example` を外して有効化したか（`scripts/apply-profile.sh`）、必要な Secrets を登録したか確認する。Actions のログでトリガ条件を確認する。 |
| `@claude` が反応しない | `claude-coding.yml` が有効化済みかを確認する。実行が認証（401・federation・subject の不一致）で落ちているなら、Anthropic の Console の federation rule がこのリポジトリの OIDC の subject を許しているかを見る（静的な秘密を足して迂回しない。`AI_SETUP.md`）。加えて、`@claude` を書いた本文（コメント・レビュー・issue）の書き手が OWNER / MEMBER / COLLABORATOR であることを確かめる（それ以外の書き手の本文では起動しない。issue を割り当てても、issue 本文の書き手が該当しなければ起動しない）。 |
| ビルド・テストが C#/.NET 前提で合わない | 技術スタック別の差し替え対象（`ci.yml` / `setup.sh` / `.devcontainer/` / `settings.json` の permissions）を使用言語へ直す。一覧は計画リポの `tools/impl-handoff-kit/README.md`「技術スタック別の差し替え対象」。 |

## 安全に任せるための原則

- AI は**着手前に作業仕様書を作成**し、それに沿って実装する（hook が警告）。
- 破壊的操作・秘密情報コミットは hook と権限設定でブロックする。
- マージ前に **CI ゲート ＋ 人間の最終レビュー** を必ず通す（全自動でも最後の人間ゲートは残す）。
- 計画書に反する判断は実装で押し通さず、計画リポジトリへ GitHub issue で戻す（`/plan-feedback`）。
