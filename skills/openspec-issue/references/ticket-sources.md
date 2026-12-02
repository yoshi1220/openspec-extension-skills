# チケット接続先の補足設定

Intake と Issue は同じ接続先設定を使う。今回指定されたチケット URL や接続先を優先し、省略された項目は対象プロジェクトの `AGENTS.md` / `CLAUDE.md` とその参照先から補う。URL のホストやチケットの所属が異なる接続先の設定は引き継がない。

## プロジェクトでの設定

読み取り元は URL から特定する。複数サービスを使う場合は用途を分け、次の例のようにプロジェクト指示へ記載できる。例示の URL は実際の接続先候補に使わない。

```yaml
sources:
  - name: product-backlog
    url: https://example.atlassian.net/jira/software/projects/APP/boards/12
    creation_url: https://example.atlassian.net/jira/software/c/projects/APP/issues
    hierarchy_file: ./config/intake-hierarchy.yaml
    ticket_templates:
      work_item: ./templates/story.md
    acceptance_criteria_field: 受入確認
  - name: engineering-issues
    url: https://github.example.com/acme/catalog
    tracking_url: https://github.example.com/orgs/acme/projects/3
```

この Jira の例では、Intake は Story の本文を `story.md` で整え、AC を「受入確認」フィールドに保存する。Issue は同じフィールドから AC の原文を読み取る。案件で使うフィールド名に置き換える。本文に AC を記載する運用なら `acceptance_criteria_field` は省略する。バックログの URL や着手時の状態更新は通常の文章でも指定できる。

| 任意設定 | 用途 |
| --- | --- |
| `name` | 接続先を区別する呼び名。複数候補の選択にも使う |
| `url` | チケット、リポジトリ、バックログ、Project / board の URL |
| `creation_url` | Intake の作成先リポジトリ・プロジェクト・グループの URL。読み取り元の URL だけで特定できれば省略可 |
| `hierarchy_file` | 接続先に使う階層設定ファイル。相対パスはこの指定を書いた設定ファイルの位置が基準 |
| `ticket_templates.work_item` / `ticket_templates.parent` | Intake が新規作成・下書きで使うテンプレート。役割ごとに指定できる。相対パスの基準はこの設定を書いたファイル |
| `tracking_url` | 要求の取得元と別の追跡先がある場合の URL |
| `provider` / `deployment` | URL だけで判別できないサービスとその提供形態。階層ファイルでは `provider` に対応する `profiles` のキーを使う |
| `acceptance_criteria_field` | 受け入れ条件を保持する専用フィールドの名前または実際の ID |
| `status_update.target` | チケット自身なら `ticket`、別の Project なら `tracking` |
| `status_update.value` | 実在する遷移先の状態名。実行時に確認して ID を解決する |
| `status_update.timing` | `none`（既定）、`on-start`（着手時）、`after-plan`（計画のレビュー準備が整った時点） |

認証には実行環境の接続を使い、トークンを設定やチケットに書かない。サービス別の手順がない接続先でも、指定した項目の本文と AC を取得できれば Issue を使える。Intake で書き込むには、未クローズ項目を検索・取得する権限と、今回行う作成・追記などの権限が必要になる。

## 作業項目と親子関係の決め方

1. 今回の明示指定、案件の階層設定（`hierarchy_file` 等）、同梱の標準設定の順に採用する。同梱例のないサービスでも、案件の設定で `profiles` にそのサービスのキーを定義できる。指定された設定を解決できない場合は、影響する操作だけを保留する。[標準設定とサービス別の例](../../openspec-intake/references/hierarchy.yaml)
2. `levels` は上位から順に並ぶ。`name` はプロファイル内で一意の呼称、`type` は接続先の項目種別、子の `parent_relation` は直上との関係を表す。`work_item` と同名の段が一つあることを確認し、今回扱う段の種類と関係を接続先の情報と照合する。
3. `work_item` で指定した段のチケットに AC を記載し、Issue に渡す。上位は親として扱い、下位の実装タスクは一括起票・取り込みの対象から外す。一段構成なら親の検索・作成・紐付けを省く。GitHub の標準例のように親も子も同じ `type` の場合は、親子関係や案件の分類、今回の指定から段を特定する。

`tracking` は追跡先の種類を表す。Project / board の URL と作成先のリポジトリ / プロジェクトを個別に特定する。階層の段によって作成先が異なる場合は、該当する段ごとの作成先をプロジェクトの指示や今回の指定から確かめる。追跡先が指定された場合だけ登録や表示を確認する。

`parent_relation` に案件独自の関係を使う場合は、どの関係を親子として採用するか、直接の親・子をどのフィールドやリンクから確認するかをプロジェクトの指示で揃える。Intake の紐付けと Issue の子の取得は同じ定義を使う。
