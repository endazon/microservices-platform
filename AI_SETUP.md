# AI_SETUP — 利用可能な AI を宣言し、プロファイルを選ぶ

このリポジトリは、**どの AI ライセンス/機能が使えるか**に応じて有効化するファイル・設定・シークレットを切り替える。
**実装に着手する前に、まず本ファイルで「使えるもの」を宣言し、対応するプロファイルを適用する。**

`CLAUDE.md` / `AGENTS.md` / `.github/copilot-instructions.md` は、いずれも最初に本ファイルを参照する。

## 0. 役割スロット（プロファイルとロースターの区別）

AI の使い方は 2 つの宣言で決まる。**混同しないこと。**

| 宣言 | ファイル | 意味 |
| --- | --- | --- |
| **プロファイル**（能力） | 本ファイル §1 → `.ai-profile` | **何が使えるか**（ライセンス・シークレット） |
| **ロースター**（配役） | `ai-roster.json` | **どの役割スロット（orchestrator / worker / reviewer）にどのエンジンを挿すか**と、失敗時のフォールバック連鎖 |

既定はどのスロットも Claude であり、**Claude だけを使うならロースターを触る必要はない**。
worker を Codex 等へ差し替える場合や、失敗時の切り戻しを設計する場合に
[`docs/ai-orchestration.md`](docs/ai-orchestration.md)（スロットの正本）を読む。

🔴 **ロースターは宣言であって実装ではない。** 各割当の `implemented_by` 欄（必須）が現在の実現手段で
あり、実体（アダプタ・ワークフロー）の無い割当は無効である。差し替えたことにするには、
アダプタ（`scripts/ai-adapters/`）またはワークフローの実体と、プロファイル側の能力（本ファイル §1）が要る。

## 1. 使える AI を宣言する

該当するものを `[x]` にする（複数選択可）。少なくとも 1 つを選ぶ。

- [x] **Claude Code サブスクリプション**（Pro / Max）… プロファイル `claude-code`
- [ ] **Anthropic API キー**（従量課金）… プロファイル `api`
- [ ] **GitHub Copilot**（coding agent / IDE 補完）… プロファイル `copilot`

> `claude-code` と `api` は配置ファイルが同一で、**ローカルの認証と課金方式だけ**が異なる。
> **GitHub Actions（`claude-coding.yml` / `claude-code-review.yml`）の Claude の認証はプロファイルに依らず
> Workload Identity Federation である**（§3「CI の Claude 認証」）。CI に静的な秘密は登録しない。
> Copilot は別系統（`.claude/` を読まない。専用の指示ファイルと環境セットアップを使う）。
>
> **このチェックボックスは「キットが選択を委ねている欄」である**（裁定 planning#339）。
> **キットは未選択の状態で配り、どのリポジトリも必ず選択する** —— したがって**選択済みであること自体は
> キットとの差ではない**。なお**キットは bootstrap 専用であり、既存リポジトリに追随義務は無い**
> （ADR-0048 決定 6。バイト一致の kit 同期検査は退役済みで、乖離は受容として記録する）。

## 2. 能力マトリクス

| 能力 | Claude Code（Pro/Max） | Anthropic API | GitHub Copilot |
| --- | --- | --- | --- |
| ローカル AI 実装 | Claude Code CLI / Web / IDE | Claude Code CLI / Web / IDE | Copilot（IDE 補完・チャット） |
| GitHub 上の自律実装 | `claude-coding.yml`（`@claude` メンション） | `claude-coding.yml`（`@claude` メンション） | Copilot coding agent（Issue を割当） |
| AI 自動 PR レビュー | `claude-code-review.yml` | `claude-code-review.yml` | Copilot code review |
| AI 設定ファイル | `.claude/` ＋ `CLAUDE.md` | `.claude/` ＋ `CLAUDE.md` | `.github/copilot-instructions.md` |
| 環境準備 | `.devcontainer/` ＋ SessionStart hook | 同左 | `.github/workflows/copilot-setup-steps.yml` |
| ローカルの認証 | Claude Code へのログイン（サブスク） | `ANTHROPIC_API_KEY`（手元の環境変数） | （リポジトリで Copilot を有効化） |
| CI（GitHub Actions）の認証 | Workload Identity Federation（秘密なし。§3） | 同左 | — |
| 共通（CI / 生成物 / docs / generators / `AGENTS.md`） | ✓ | ✓ | ✓ |

すべてのプロファイルで、CI（`ci` / `security` / `codeql`）・補助成果物生成（`changelog` / `openapi`）・
仕様書群（`docs/`）・トレーサビリティ規約は共通で使える（AI ベンダーに依存しない）。

## 3. プロファイル別セットアップ

### 共通（どのプロファイルでも実施）

1. 計画リポジトリ `project-planning` を参照できる状態にする。**submodule は張らない**（ADR-0048 決定 2 / IADR-0228）。GitHub 上の URL を直接開くか、**隣接クローン**（既定パス `../project-planning`。読み取り専用・pin 固定なし）を用意する。参照専用のトークン・シークレットは不要である。
2. 技術スタックに合わせて `*.example` の CI 系（`ci.example.yml` / `codeql.example.yml`）を有効化する。
   - **注意: `.github/workflows/` 配下では `.example` を挟んでも無効にならない。** GitHub Actions は
     同ディレクトリ内の `*.yml` をファイル名に関わらず実行するため、`frontend.example.yml` のような
     名前でもワークフローとして起動する（前提スクリプトが未定義なら失敗する）。**採らないテンプレートは
     削除するか、`.github/workflows/` の外へ出すか、拡張子を `.yml` 以外にすること。**
     実装リポジトリで、採用していないテンプレート 2 件が起動して失敗し続けていた実例がある。
3. ブランチ保護で必須ステータスチェックを設定する（手順は `docs/ai-workflow.md`）。
4. **CODEOWNERS は配置済みである**（`.github/CODEOWNERS` に `* @endazon`。#1768。雛形の `.example` は撤去した）。
   **オーナーが変わるときは `.github/CODEOWNERS` の行（パターンとレビュア）を直接編集する。**
   AI が実装し AI がレビューする運用では、必須レビュアが不在だと「AI の実装を AI が承認して
   同一人物がマージする」ループになり、人間のレビュー関門が形骸化する。ファイルを置いても、管理者ロールが
   ルールセットの例外（`bypass_actors` の `exempt`）で素通りする現況は `docs/ai-workflow.md`「必須チェックの有効化」を見ること。
5. **ビルド/テスト/フォーマットのコマンドを技術スタックへ合わせるときは、次の 3 か所すべてを
   同じ内容に揃える。** 1 か所でも漏れると AI の実装・レビューが検証できなくなる。
   - `.claude/settings.json` の `permissions.allow`（ローカルの Claude Code 用）
   - `.github/workflows/claude-coding.yml` の `claude_args`（CI の実装用）
   - `.github/workflows/claude-code-review.yml` の `claude_args`（CI のレビュー用）
   > レビュー用だけ実行系が抜けていると、AI レビューは毎回「Bash が承認待ちでブロックされた
   > ため検証できていません」と報告するだけになる（CI には承認する人間がいないため必ず失敗する）。
   > 実運用でこの退行が 2 週間継続した実績がある。
6. **自動生成 PR 用の fine-grained PAT を Actions シークレット `AUTOMATION_PR_TOKEN` に登録する
   （必須チェック運用では実質必須）。** これは AI のライセンスとは無関係で、**ブランチ保護と
   ワークフローが作る PR の噛み合わせ**の問題である。

   | 項目 | 内容 |
   | --- | --- |
   | 用途 | `.github/workflows/changelog.yml` が `CHANGELOG.md` 更新 PR を作るときの認証 |
   | 必要権限 | 対象リポジトリを `endazon/microservices-platform` に限った fine-grained PAT。**Contents: write** と **Pull requests: write** の 2 つだけ。**有効期限を必ず設定する** |
   | 登録先 | リポジトリの Actions シークレット。名前は `AUTOMATION_PR_TOKEN`（ワークフロー側が参照する名前と一致させる） |
   | 未設定時の挙動 | ワークフローは `GITHUB_TOKEN` へフォールバックする。**PR の作成自体は成功するが、その PR ではワークフローが自動起動しない**（GitHub の再帰実行防止）。必須チェックが 1 つも起動しないため `mergeStateStatus` は `BLOCKED` のままになり、**保護を迂回しない限り永久にマージできない** |
   | 実績 | この状態で 2 週間以上滞留し、AI レビューの実行キューの 28% を無駄に占有した |

   > 🔴 **値は AI に渡さない。** 本ファイルは登録手順の正本であって値の置き場ではない。
   > PAT を発行しない判断を採る場合は、`changelog.yml` の注記が挙げる代替
   > （(b) CHANGELOG 更新を PR にせず develop へ直接 push ／ (c) 毎回チェックを手動承認）の
   > どちらを採るかを**運用として裁定する**必要がある。(b) はブランチ保護の例外設計を伴う。

   **登録手順（利用者が行う。AI は値に触れない）**［2026-09-26 追記 / #1237］

   1. GitHub の Settings → Developer settings → Personal access tokens → **Fine-grained tokens** →
      Generate new token で作る。

      | 欄 | 値 |
      | --- | --- |
      | Resource owner | `endazon` |
      | Expiration | **必ず設定する**（例: 90 日）。失効日はカレンダーへ入れる（下の「失効したとき」） |
      | Repository access | **Only select repositories** → `endazon/microservices-platform` の 1 つだけ |
      | Repository permissions | **Contents: Read and write** / **Pull requests: Read and write**（Metadata: Read は自動で付く）。これ以外は付けない |

      > `changelog.yml` は PR に `automation` ラベルを付ける。ラベル付与は Pull requests: write で通る想定である。
      > 初回の run が「ラベル付与で 403」で落ちた場合に限り **Issues: Read and write** を足す（先回りして広げない）。
      > Workflows 権限は要らない（PR が触るのは `CHANGELOG.md` だけである）。

   2. 値を**コマンド行に書かずに**登録する（シェル履歴・画面に残さない）。`gh` は値を標準入力から対話で読む。

      ```console
      $ gh secret set AUTOMATION_PR_TOKEN --repo endazon/microservices-platform
      ? Paste your secret: ********        ← ここで貼る
      $ gh secret list --repo endazon/microservices-platform | grep AUTOMATION_PR_TOKEN
      AUTOMATION_PR_TOKEN  <更新日時>      ← 名前だけが見えればよい（値は表示されない）
      ```

   3. 次に develop へ何かがマージされると `changelog.yml` が走り、`automation/changelog-update-develop` を
      **PAT で**更新する。既存の CHANGELOG PR が開いていればそれが更新され（`synchronize`）、無ければ新しく作られる。
      次で確かめる（`<N>` は CHANGELOG PR の番号）。

      ```console
      $ gh pr list --head automation/changelog-update-develop --json number,author
      $ gh pr checks <N>
      ```

      | 期待 | 意味 |
      | --- | --- |
      | `build-and-test` / `lint` / `commit-messages` / `pr-title` / `image-build` / `static-checks-units` / `scripts-tests` が起動して pass | PAT で作られた PR にワークフローが起動した（本 issue の芯） |
      | `claude-review` は **skipped** | `claude-code-review.yml` が `automation/` ブランチを意図的に除外している。skip されたジョブは必須チェックとして成功扱いになり、マージを止めない |
      | `gh pr view <N> --json mergeStateStatus` が `CLEAN` | 保護を迂回せずにマージできる |

      **事前に確かめたこと（2026-09-26・AI 側）**: 現在の CHANGELOG PR のタイトルと更新コミットは、PAT で作られて検査が
      走っても **`pr-title` / `commit-messages` を通る**（`node scripts/check-commit-messages.js --title "docs(NFR): CHANGELOG を自動更新" --author endazon --pr-number <N>`
      と `--range origin/develop..origin/automation/changelog-update-develop` がいずれも exit 0）。PAT を使うと PR の作成者は
      PAT の持ち主になり bot 除外が効かなくなるが、件名が規約どおりなので落ちない。

   4. 陰性対照は登録前の状態そのものである（`GITHUB_TOKEN` へフォールバックし、PR は作られるが check は 0 件）。
      登録後に確かめ直す必要は無い。

   **失効したとき（重要）**: `token: ${{ secrets.AUTOMATION_PR_TOKEN || secrets.GITHUB_TOKEN }}` の `||` は
   **シークレットが未登録（空）のときだけ**フォールバックする。**期限切れの PAT は空ではないのでそのまま使われ、
   `changelog.yml` の run が認証エラーで赤くなる**（PR は作られない・更新されない）。失効日の前に作り直して
   手順 2 で上書きするか、PAT をやめるならシークレットを削除する（`gh secret delete AUTOMATION_PR_TOKEN --repo endazon/microservices-platform`。
   削除すると従来の BLOCKED に戻る）。

### CI の Claude 認証（Workload Identity Federation）

［2026-12-08 追記 / IADR-0712］`claude-coding.yml` と `claude-code-review.yml` は、Anthropic への認証を **Workload Identity Federation（WIF）**で行う。
ジョブが GitHub の OIDC トークン（audience `https://api.anthropic.com`）を得て、Anthropic の**短命なアクセストークン**へ
交換する。**リポジトリに静的な秘密（`CLAUDE_CODE_OAUTH_TOKEN` / `ANTHROPIC_API_KEY`）を登録しない・ワークフローへ渡さない。**

| 項目 | 内容 |
| --- | --- |
| ジョブの権限 | `id-token: write`（アクションが OIDC トークンを得るため）。2 つの AI のジョブだけが持つ |
| アクションの入力 | `anthropic_federation_rule_id` / `anthropic_organization_id` / `anthropic_service_account_id` / `anthropic_workspace_id`。値は**識別子であって秘密ではない**ので、ワークフローに直に書く（2 つのワークフローで同じ値） |
| 書かない入力 | `anthropic_api_key` / `claude_code_oauth_token`。🔴 **どちらかが空でないと、アクションは警告して WIF を使わない**（静的な秘密が優先される）。`anthropic_oidc_audience` も既定（`https://api.anthropic.com`）のまま書かない |
| Anthropic 側の設定 | Console の federation rule・サービスアカウント・ワークスペース。**rule の条件がこのリポジトリの OIDC の subject（`repo:endazon/microservices-platform:…`）を許すこと**。条件はリポジトリの外にあり、PR の CI では確かめられない。最初の確かめは、変更を入れた PR 自身の `claude-review` の実行である |
| 課金 | サービスアカウントが属する組織・ワークスペースに計上される（サブスクのクォータではない） |
| fork の PR | トークンの権限が読み取りへ落とされ ID トークンを得られないので、認証は成立しない（従前の「secrets が渡らない」と同じ帰結） |

- 識別子を変えるときは 2 つのワークフローを同時に直す（`scripts/scripts.repo.test.js` が、両者の一致・`id-token: write`・
  4 つの入力の在りと形・静的な秘密の入力が無いことを固定する）。
- 移行の前に登録していた Actions シークレット `CLAUDE_CODE_OAUTH_TOKEN` / `ANTHROPIC_API_KEY` は、ワークフローから参照されなくなる。
  WIF での実行を確かめた後に、**利用者が**削除する（`gh secret delete <名前> --repo endazon/microservices-platform`。AI は値にも削除にも触れない）。
- 401・federation・subject の不一致で落ちたときは、ワークフローではなく Console の rule の条件を見直す。静的な秘密を足して迂回しない
  （足すと WIF が黙って外れ、長期の秘密が戻る）。

### プロファイル `claude-code`（サブスクリプション）

| 対象 | 操作 |
| --- | --- |
| `.claude/` ＋ `CLAUDE.md` | そのまま使う（Claude Code が読み込む） |
| `.github/workflows/claude-coding.example.yml` | `.example` を外して有効化（任意・GitHub 自律実装が必要なら） |
| `.github/workflows/claude-code-review.example.yml` | 同上（自動 PR レビューが必要なら） |
| ローカルの認証 | Claude Code CLI へサブスクのアカウントでログインする |
| CI の認証 | 上の「CI の Claude 認証」（WIF）。シークレットは登録しない |

### プロファイル `api`（Anthropic API キー）

`claude-code` と同じファイルを使う。違いはローカルの認証と課金方式のみ。

| 対象 | 操作 |
| --- | --- |
| `.claude/` ＋ `CLAUDE.md` / `claude*.example.yml` | `claude-code` と同じ手順で有効化 |
| ローカルの認証 | 手元の環境変数 `ANTHROPIC_API_KEY`（`sk-ant-api03-...`。従量課金）。リポジトリへは書かない |
| CI の認証 | 上の「CI の Claude 認証」（WIF）。シークレットは登録しない |

### プロファイル `copilot`（GitHub Copilot）

| 対象 | 操作 |
| --- | --- |
| `.github/copilot-instructions.md` | そのまま使う（Copilot が読み込む） |
| `.github/workflows/copilot-setup-steps.example.yml` | `.example` を外して有効化（coding agent の環境準備） |
| `.claude/` ＋ `claude*.yml` | 使わない（残しても無害。不要なら `--prune` で削除可） |
| 起票 | Issue を Copilot にアサインすると自律実装が始まる |

## 4. MCP・プラグイン・ブラウザ操作（Claude Code 系プロファイルのみ）

`claude-code` / `api` プロファイルで実施する（Copilot は対象外）。

### 4-1. MCP の承認（必須・初回のみ）

`.mcp.json`（Context7）はキットが配布する。ただし**クローンしただけでは有効にならない**。

1. `claude` を**対話モードで起動**し、ワークスペースの信頼（trust）ダイアログを承諾する。
2. `/mcp` で `context7` サーバの接続を承認・確認する。

> ヘッドレス実行（`claude -p`・CI）は承認プロンプトを出せないため、先に対話モードで一度
> 承認を済ませておくこと。Context7 は API キー不要（匿名モード）で動く。

#### 🔴 `.mcp.json` に GitHub MCP を書かない（重要）

**本リポの `.mcp.json` は Context7 のみを持ち、GitHub MCP サーバを定義しない。** 定義してはならない。

- `claude-code-action` は **`github` という名前の GitHub MCP サーバを組み込みで供給する**。
  同アクションの仕様は「**組み込みと同名のカスタムサーバを定義すると、カスタム側が組み込みを上書きする**」
  と明記している。
- Claude Code の非対話モードは **cwd の `.mcp.json` を読み、アクションは `enableAllProjectMcpServers`
  を自動的に true にする**ため、リポジトリの `.mcp.json` は **CI で自動承認される**。
- `.mcp.json` に `Bearer ${GITHUB_PAT}` を書いても、**CI に `GITHUB_PAT` は無い**。Claude Code は
  「変数が無く既定値も無い場合、設定は読み込まれ、警告を出して**リテラル文字列をそのまま使う**」。
- 結果、**`claude-coding.yml` / `claude-code-review.yml` の `mcp__github__*` が認証できなくなる**。
  ジョブは success で終わるため、**AI レビューが静かに死ぬ**。

**GitHub 操作は次のとおり手段が分かれている。**

| 面 | 手段 |
| --- | --- |
| **CI**（`claude-coding.yml` / `claude-code-review.yml`） | アクションの**組み込み** GitHub MCP（`mcp__github__*`）。`.mcp.json` は関与しない |
| **ローカルの Claude Code** | 各自の**ユーザー単位設定**で GitHub MCP を持つ。リポジトリでは配布しない |

ユーザー単位で追加するときは、ツール定義数を減らすため toolset を絞ることを推奨する。

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/ \
  -H "Authorization: Bearer <PAT>" \
  -H "X-MCP-Toolsets: repos,issues,pull_requests,labels,actions" --scope user
```

> **本節はキット原本と同じ判断である。** キット側も同じ形へ是正済みであり
> （[planning#402](https://github.com/endazon/project-planning/pull/402)）、固有の差は持たない
> （**バイト一致の突合は退役済み**。ADR-0048 決定 6）。
> 判断の記録は [IADR-0222](.ai-context/adr/IADR-0222_mcp-json-scope-and-github-server-collision.md)。

### 4-2. プラグイン・スキルの各自導入（任意・推奨）

プラグインの有効化は**ユーザー単位設定**のためリポジトリでは配布できない。各自 Claude Code 内で導入する。
**開発規律系は superpowers に統一し、同種プラグイン（ECC / compound-engineering 等）を併用しない。
UI 生成系も ui-ux-pro-max に統一する**（重複導入するとスキル発火が非決定的になる。採否の判断記録は
計画リポ `draft/cross-project/20260817_skill-mcp-adoption-decision.md`）。

```text
# 開発規律（brainstorm → plan → TDD → review）
/plugin marketplace add obra/superpowers-marketplace
/plugin install superpowers@superpowers-marketplace

# UI 生成品質（フロントエンドを持つリポのみ）
npx skills add nextlevelbuilder/ui-ux-pro-max-skill

# UI・React の監査ルール（フロントエンドを持つリポのみ。生成系と補完関係）
npx skills add vercel-labs/agent-skills

# 実ブラウザでの動作確認スキル（公式）
/plugin marketplace add anthropics/skills
/plugin install example-skills@anthropic-agent-skills
```

### 4-3. AI のブラウザ操作は Playwright CLI + Skills に統一する

**AI が対話的に**ブラウザを操作する手段は **Playwright CLI**（`playwright-cli`）に統一する。
**Playwright MCP は導入しない**（公式がコーディングエージェントには CLI + Skills を推奨。両方入れると
ツール選択が不定になる）。

```bash
npm i -D @playwright/cli@latest
npx playwright-cli install --skills   # Claude Code 用スキルを配置
```

🔴 **CI の E2E テストランナーは別の関心事である。統一の対象に含めない。**

| 用途 | 手段 |
| --- | --- |
| **CI の E2E テスト** | **リポジトリの既存選択を覆さない**（`@playwright/test` 等。ADR で確定していることが多い） |
| **AI の対話的なブラウザ操作** | `playwright-cli` + Skills |
| Playwright MCP | 導入しない |

**両者は併存してよい。** 「ブラウザ操作の統一」を字義どおり読んで既存の E2E ランナーを捨てると、
**確定済み ADR の無断逸脱になる**（実測: microservices-platform が `IADR-0033` との衝突を検出し、
役割で棲み分ける `IADR-0221` を起こした。planning#409）。

- **pnpm workspace では `@playwright/cli` をルートへ入れない。** 2 つ目の Playwright が入るうえ、
  **どの CI ジョブも起動しない**。入れるならフロントエンドのワークスペースへ入れ、
  `pnpm --filter <pkg> exec` で起動する（ルート導入は `ERR_PNPM_RECURSIVE_EXEC_FIRST_FAIL` を招く）。

> **【本リポの固有デルタ・第 2 種】** 上表の「CI の E2E テスト」に当たるのは `src/platform/frontend` の
> `@playwright/test` であり、[IADR-0033](.ai-context/adr/IADR-0033_frontend-spa-foundation.md) で確定している。
> 役割の棲み分けは [IADR-0221](.ai-context/adr/IADR-0221_playwright-cli-vs-test-runner-scope.md)。
> pnpm workspace の注意（上記）の具体形は `pnpm --filter @platform/frontend exec` である
> （`src/` 直下での素の `pnpm exec playwright` が落ちる実測は `frontend.yml` にコメントで残っている）。

## 5. 自動適用（任意）

宣言したプロファイルのファイルをまとめて有効化するヘルパーを同梱する。

```bash
# 例: Claude Code サブスクリプションのみ
bash scripts/apply-profile.sh claude-code

# 例: Copilot のみ（Claude 系ファイルも削除する場合）
bash scripts/apply-profile.sh --prune copilot

# 複数宣言も可
bash scripts/apply-profile.sh claude-code copilot
```

- 既定は**非破壊**（必要な `.example` を外すだけ）。`--prune` 指定時のみ、宣言しなかったプロファイルの
  ベンダー固有ファイルを削除する。
- 適用したプロファイルは `.ai-profile` に記録される。
- **既知プロファイル以外の引数はエンジン名**とみなし、`.github/workflows/<engine>-*.example.yml` の
  有効化を試みる（役割スロットの他エンジン実装。対象が無ければ skip・exit 0）。例:
  `bash scripts/apply-profile.sh claude-code codex`。配役は別途 `ai-roster.json` で宣言する
  （正本 [`docs/ai-orchestration.md`](docs/ai-orchestration.md)）。
- 🔴 **他エンジンを主とする場合も、Claude 系を `--prune` で削除しない**（フォールバックの切り戻し先を失う）。
