# openspec-extension-skills

OpenSpec で実装を始める前に、機能の要望を整理し、変更計画（change）を作成・レビューするためのスキル集です。すでにチケットや計画があれば、その段階から始められます。

| やりたいこと | スキル名 | 使い方と結果 |
| --- | --- | --- |
| 要望をチケットにしたい | [openspec-intake](skills/openspec-intake/SKILL.md) | 要望を伝えると、未実現の内容をチケットにします。同じ要望を扱うチケットがあれば、それを使います。<br>チケットの番号（例：`APP-123`）とリンクを返し、親チケットがあればその番号も示します。<br>「下書きまで」と頼むと、タイトルと本文の案を受け取れます。 |
| チケットから計画を作りたい | [openspec-issue](skills/openspec-issue/SKILL.md) | チケットの番号や URL を渡すと、その要望をもとに OpenSpec の変更計画を作ります。<br>受け入れ条件（何ができれば完了といえるか）ごとに、対応する仕様と、実装後にどう確かめるかを記します。 |
| 実装前に計画を見直したい | [openspec-grill-me](skills/openspec-grill-me/SKILL.md) | 変更計画を指定すると、仕様の曖昧な点や設計上の矛盾を調べ、判断が必要な点を一問ずつ尋ねます。<br>決まった内容を仕様・設計・タスクに反映し、保留した点があれば実装への影響を示します。 |

## 使い方

「受講前に講義の所要時間を知りたい」という要望を例に、各スキルに何を伝えるかを示します。

1. **要望を整理する。** [openspec-intake](skills/openspec-intake/SKILL.md) に「講義を始める前に、講義一覧で全ステップの合計所要時間を確認したい。この要望をチケット化してください」と伝えます。既存のチケットに「再生中の残り時間」とあれば、そのチケットで「受講前の合計時間」も扱うかを確認します。下書きが欲しいときは「下書きまで」と添えてください。

2. **チケットから計画を作る。** [openspec-issue](skills/openspec-issue/SKILL.md) にチケットのキー（例：`APP-123`）を渡します。受け入れ条件（AC）の原文と ID を保ち、各条件を仕様と検証タスクに対応付けます。キーだけで所属を特定できないときはチケット固有の URL を、一覧の共通 URL しかないときは URL と項目 ID を渡してください。

3. **計画に残った判断を詰める。** [openspec-grill-me](skills/openspec-grill-me/SKILL.md) に change 名を渡し、「所要時間が未設定のステップを含む講義の表示を確認したい」と伝えます。表示方法が仕様から読み取れなければ、その点を質問し、回答を関係する仕様・設計・タスクに反映します。

4. **実装を始める。** 計画を確認したら、OpenSpec 標準の [openspec-apply-change](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md#opsxapply) に change 名を渡します。

## 導入

三つのスキルをプロジェクトに導入する場合、Codex では `.agents/skills/` に、Claude Code では `.claude/skills/` にコピーします。スキル同士を相対リンクで参照するため、三つのディレクトリは同じ場所に並べてください。OpenSpec の標準スキルはプロジェクト内・グローバルのどちらに導入していても使えます。

```bash
git clone https://github.com/yoshi1220/openspec-extension-skills.git
skills_dir=/path/to/project/.agents/skills  # Claude Code の場合は /path/to/project/.claude/skills
mkdir -p "$skills_dir"
cp -R openspec-extension-skills/skills/openspec-intake \
  openspec-extension-skills/skills/openspec-issue \
  openspec-extension-skills/skills/openspec-grill-me \
  "$skills_dir/"
```

- **Intake** はチケットの検索・作成・追記に、接続済みツール、認証済み CLI、公式 API のいずれかを使います。OpenSpec が未導入でも、参照できる仕様・実装を使って整理できます。下書きだけなら、提供されたチケット一覧や仕様を使えます。
- **Issue** はチケットを読み取る手段と OpenSpec CLI を使います。計画作成は標準の [openspec-propose](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md#opsxpropose) に従います。OpenSpec 2.2.0 のカスタムプロファイルで個別の標準スキルを省いている場合は、標準ルーター `openspec` が提供する CLI 手順も使えます。
- **Grill Me** には OpenSpec CLI と、レビュー対象の計画ファイルを少なくとも一つ含む change が必要です。Python 3 があれば同梱スクリプトで似た問いを検索できます。Python がない環境でも原文を照合して面談できます。

## 接続先と階層の設定

Intake と Issue は今回指定した URL や接続先を優先し、省略した項目を利用先の `AGENTS.md` / `CLAUDE.md` とその参照先から読み取ります。GitHub では Issue の所属リポジトリと追跡用 Project を、Jira では起票するプロジェクトと表示先のボードを指定できます。[接続設定の項目と例](skills/openspec-issue/references/ticket-sources.md)

| 接続先 | 標準設定の例 | Issue に渡す作業項目 |
| --- | --- | --- |
| GitHub Projects（既定例） | Epic として使う親 Issue → 子の Issue（sub-issue） | 子の Issue |
| Jira | Epic → Story | Story |
| GitLab | Epic → Issue → Task | Issue |

階層のうち、AC を記載する段のチケットを作業項目として扱います。Intake は作業項目から既存の親をたどり、必要な親がなければ上位から順に作ります。GitLab の例で作成するのは Issue と必要な Epic までです。ほかのサービスでも、案件の階層設定にそのサービスのプロファイルを定義できます。追跡先を使う場合は、チケットの親子関係と追跡先への登録・表示をそれぞれ確認します。[同梱の階層設定](skills/openspec-intake/references/hierarchy.yaml)

### 案件独自の呼称や一段構成を使う

たとえば、Jira の Story を「要望」と呼び、親を設けない場合は、案件の接続設定から階層ファイルを指定します。`hierarchy_file` の相対パスは、指定を書いたファイルの場所が基準です。

```yaml
sources:
  - name: product-backlog
    url: https://example.atlassian.net/jira/software/projects/APP/boards/12
    creation_url: https://example.atlassian.net/jira/software/c/projects/APP/issues
    hierarchy_file: ./config/intake-hierarchy.yaml
```

`config/intake-hierarchy.yaml` にはその接続先のプロファイルを書きます。

```yaml
profiles:
  jira:
    tracking: board
    work_item: 要望
    levels:
      - name: 要望
        type: Story
```

一段構成では親を探す手順を省き、結果は「要望: APP-125」のように返ります。階層を複数段にする場合は `levels` を上位から並べ、子の段の `parent_relation` に直上の段との関係を指定してください。

### チケットのテンプレートを調整する

Intake は下書きと起票に同じテンプレートを使います。作業項目用にはユーザーストーリーと AC を、親項目用には目的や対象範囲、配下の子項目を記入します。[作業項目用](skills/openspec-intake/assets/work-item.md)・[親項目用](skills/openspec-intake/assets/parent.md)

たとえば Jira の Story と Epic の書式を変えるには、同梱のテンプレートを次のパスにコピーし、見出しや必須欄を編集します。既存の接続設定があれば、その接続先の `url` と同じ階層に `ticket_templates` を追加してください。パスの基準は設定を書いたファイルです。

```yaml
sources:
  - name: product-backlog
    url: https://example.atlassian.net/jira/software/projects/APP/boards/12
    ticket_templates:
      work_item: ./templates/story.md
      parent: ./templates/epic.md
```

一段構成なら `work_item` だけで十分です。依頼時にテンプレートを指定すると、その書式が優先されます。依頼にも接続設定にも指定がなければ、案件の Issue テンプレート、同梱の書式の順に使います。既存チケットへ追記する場合は元の書式と AC の順序を保ちます。

## 更新・再開するとき

- **進行中の作業項目に要求を追記したとき**は、Intake の結果で影響を受ける change を確認し、次の apply 前に [openspec-update-change](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md#opsxupdate) に change 名を渡して計画を同期します。登録や紐付けが途中で止まった場合は、確認済みのキーを使って残りの作業を再開できます。[書き込みと再開](skills/openspec-intake/references/write-tickets.md)
- **着手状態を更新する場合**は、Issue の接続設定に更新先・遷移先・タイミングを指定します。実行するのは、今回の指示や案件の運用で認められたときに限ります。Intake はチケットや Project の状態を変更しません。[状態更新の条件](skills/openspec-issue/references/status-update.md)
- **特定の計画や中断した面談を開く場合**は、[openspec-grill-me](skills/openspec-grill-me/SKILL.md) に change 名を渡します。Grill Me は既存の仕様・design・tasks を対象とし、proposal は要求の出典として参照します。レビューだけを依頼した場合は、修正案を会話で受け取れます。実装開始後の検証と archive は利用先のワークフローに従ってください。[対象の選び方](skills/openspec-grill-me/references/resolve-change.md)

Grill Me の面談と論点の照合は、日本語版 speckit-grill-me の base をもとにしています。[参照元と帰属](https://github.com/yoshi1220/speckit-grill-me/blob/86fc244/README.ja.md)・[同梱部分の MIT ライセンス](skills/openspec-grill-me/LICENSE)
