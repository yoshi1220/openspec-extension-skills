# openspec-extension-skills

機能要望をチケットにまとめ、受け入れ条件（AC）を OpenSpec の計画から検証まで引き継ぐ追加スキルです。手元にあるものに合わせて、どの段階からでも始められます。

| 手元にあるもの | 使うスキル | 得られるもの |
| --- | --- | --- |
| 自由文の機能要望 | [openspec-intake](skills/openspec-intake/SKILL.md) | 既存チケット・仕様・実装との照合結果。作成・再利用した作業項目のキー、URL、親子関係 |
| チケットの番号・キー・URL | [openspec-issue](skills/openspec-issue/SKILL.md) | 元の AC から対応する仕様と検証 Task をたどれる change |
| apply 前の change | [openspec-grill-me](skills/openspec-grill-me/SKILL.md) | 一問ずつ確認した判断とその反映先、残る未決事項、検証方法 |

## 使い方

たとえば「受講前に講義の所要時間を知りたい」という要望なら、次のように進めます。

1. **要望を整理する。** Intake はクローズされていないチケットの本文と AC を読み、利用者・操作・適用時点・期待結果を照合します。「再生中の残り時間」を扱うチケットがあっても、「受講前の合計時間」まで扱っているかを確かめます。仕様や実装ですでに満たしている要望については、根拠を示します。

   ```text
   $openspec-intake 受講者が講義を始める前に、講義一覧で全ステップの合計所要時間を確認したい。
   ```

2. **作業項目から計画を作る。** Intake が返したキーを渡します。すでにチケットがあればここから始められます。Issue は AC の原文と ID を保ち、各条件がどの仕様と検証 Task に対応するかを示します。キーだけで所属を特定できないときは、チケット固有の URL を渡してください。一覧の共通 URL しかないときは、項目 ID も添えてください。

   ```text
   $openspec-issue APP-123
   ```

3. **計画に残った判断を詰める。** 直前の change にある差分仕様・design・tasks を確認します。たとえば、所要時間が未設定のステップを集計でどう扱うかが資料で分からなければ、その点を一問で確認します。回答を関係する成果物に反映し、反映した内容を読み直して検証します。

   ```text
   $openspec-grill-me <change-name> 時間未設定のステップを含む講義の表示を確認したい。
   ```

4. **確認した計画で実装を始める。** 実装には利用先の apply スキルを呼び出します。

   ```text
   $openspec-apply-change <change-name>
   ```

## 導入

配布する三つのディレクトリは、エージェントがスキルを読む場所に並べて配置します。拡張同士は相対リンクで参照します。標準スキルはプロジェクト内・グローバルのどちらに導入していても使えます。次はプロジェクト内の `.agents/skills/` に拡張を置く例です。

```bash
git clone https://github.com/yoshi1220/openspec-extension-skills.git
mkdir -p /path/to/project/.agents/skills
cp -R openspec-extension-skills/skills/openspec-intake \
  openspec-extension-skills/skills/openspec-issue \
  openspec-extension-skills/skills/openspec-grill-me \
  /path/to/project/.agents/skills/
```

- **Intake** はチケットの検索・作成・追記に、接続済みツール、認証済み CLI、公式 API のいずれかを使います。OpenSpec が未導入でも、参照できる仕様・実装を使って整理できます。下書きだけなら、提供されたチケット一覧や仕様を使えます。
- **Issue** はチケットを読み取る手段と OpenSpec CLI を使います。計画作成は標準の `openspec-propose` に従います。OpenSpec 2.2.0 のカスタムプロファイルで個別の標準スキルを省いている場合は、標準ルーター `$openspec` が提供する CLI 手順も使えます。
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

Intake は下書きと起票に同じテンプレートを使います。標準の作業項目にはユーザーストーリー・受け入れ条件・備考が、親項目には目的・子項目・対象範囲・出典があります。[作業項目用](skills/openspec-intake/assets/work-item.md)・[親項目用](skills/openspec-intake/assets/parent.md)

案件用に変更するには、使いたいテンプレートをプロジェクトにコピーして編集し、該当する接続設定に次の項目を加えます。パスは設定を書いたファイルからの相対パスです。

```yaml
    ticket_templates:
      work_item: ./templates/story.md
      parent: ./templates/epic.md
```

片方だけ指定することもできます。指定のない段には案件の Issue template を使い、それもなければ同梱の書式を使います。既存チケットへ追記する場合は元の書式と AC の順序を保ちます。

## 更新・再開するとき

- **進行中の作業項目に要求を追記したとき**は、Intake の結果で影響を受ける change を確認し、次の apply 前に `$openspec-update-change <change-name>` で計画を同期します。登録や紐付けが途中で止まった場合は、確認済みのキーを使って残りの作業を再開できます。[書き込みと再開](skills/openspec-intake/references/write-tickets.md)
- **着手状態を更新する場合**は、Issue の接続設定に更新先・遷移先・タイミングを指定します。実行するのは、今回の指示や案件の運用で認められたときに限ります。Intake はチケットや Project の状態を変更しません。[状態更新の条件](skills/openspec-issue/references/status-update.md)
- **特定の計画や中断した面談を開く場合**は、`$openspec-grill-me <change-name>` を使います。Grill Me は既存の仕様・design・tasks を対象とし、proposal は要求の出典として参照します。レビューだけを依頼した場合は、修正案を会話で受け取れます。実装開始後の検証と archive は利用先のワークフローに従ってください。[対象の選び方](skills/openspec-grill-me/references/resolve-change.md)

Grill Me の面談と論点の照合は、日本語版 speckit-grill-me の base をもとにしています。[参照元と帰属](https://github.com/yoshi1220/speckit-grill-me/blob/86fc244/README.ja.md)・[同梱部分の MIT ライセンス](skills/openspec-grill-me/LICENSE)
