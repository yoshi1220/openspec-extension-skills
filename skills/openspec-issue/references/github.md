# GitHub Issues / Projects の取り込み

GitHub を使う場合に読む。GitHub.com と GitHub Enterprise の両方を対象とし、ホスト、所有者、リポジトリ、Project 番号は接続先 URL から特定する。

以下の `<host>` などは、実行時に確認した値へ置き換える。**すべての gh 呼び出しに `GH_HOST=<host>` を指定する**。既定のホストに依存せず、本文やタイトルをシェルコードへ埋め込まない。

## チケット取得

```bash
GH_HOST="<host>" gh issue view "<number>" --repo "<owner>/<repo>" --json id,number,title,body,labels,state,url,updatedAt
GH_HOST="<host>" gh issue list --repo "<owner>/<repo>" --state open --limit 50 --json number,title,labels,url
```

取得できなければ、エラーと次の認証診断の結果を示して止まる。トークンを表示するオプションは使わない。

```bash
GH_HOST="<host>" gh auth status --hostname "<host>"
```

Project URL が入力されたら、項目の ID・種類・タイトル・リンク先を一覧で確認する。Issue へのリンクがあれば元の Issue を取得する。選んだ項目が draft item なら、`content.id`（DraftIssue の node ID）でタイトルと本文を取得し、要求として読む。Pull Request や閲覧できない項目を Issue として扱わず、Project 番号を Issue 番号に使わない。

## 親 Issue の子を取得する

選択した階層で sub-issue を使う段に適用する。子の情報は所属リポジトリと合わせて取得する。中間の段があれば同じ手順で直下の子をたどる。

```bash
GH_HOST="<host>" gh api graphql --paginate --slurp \
  -H 'GraphQL-Features: sub_issues' \
  -f owner="<owner>" -f repo="<repo>" -F number="<number>" \
  -f query='
    query($owner: String!, $repo: String!, $number: Int!, $endCursor: String) {
      repository(owner: $owner, name: $repo) {
        issue(number: $number) {
          subIssues(first: 100, after: $endCursor) {
            nodes { number title state url repository { nameWithOwner } }
            pageInfo { hasNextPage endCursor }
          }
        }
      }
    }'
```

`--slurp` はページの配列を返すので、各ページの `data.repository.issue.subIssues.nodes` をまとめる。子の本文・ラベルは所属リポジトリから追加取得する。案件が組織の Issue type で段を分けている場合は、対応する API の `issueType` も確認する。関係は API の情報を優先し、本文のタスクリストだけで sub-issue と判断しない。Enterprise が API に対応していなければ、結果を推測しない。

## Project と項目の読み取り

組織の Project URL なら以下を使う。ユーザー所有の Project なら `organization(login: $owner)` を `user(login: $owner)` に替える。

```bash
GH_HOST="<host>" gh api graphql --paginate --slurp \
  -f owner="<project-owner>" -F number="<project-number>" \
  -f query='
    query($owner: String!, $number: Int!, $endCursor: String) {
      organization(login: $owner) {
        projectV2(number: $number) {
          id title url
          fields(first: 100, after: $endCursor) {
            nodes {
              ... on ProjectV2SingleSelectField { id name options { id name } }
            }
            pageInfo { hasNextPage endCursor }
          }
        }
      }
    }'
```

返された URL を設定と照合して Project ID を特定する。候補の列挙や登録確認だけなら Project の `id title url` を取得する。その場合はクエリから `fields` と `$endCursor` の宣言を外し、ページ分割のない照会になるので `--paginate --slurp` を省く。状態更新を行う場合は `fields` の全ページから `Status` フィールドと遷移先の option ID も特定する。Status が別名ならプロジェクト設定で特定する。

Project の項目は次のクエリで取得する。入力が Project URL の場合の候補一覧にも使う。

```bash
GH_HOST="<host>" gh api graphql --paginate --slurp \
  -f projectId="<project-id>" \
  -f query='
    query($projectId: ID!, $endCursor: String) {
      node(id: $projectId) {
        ... on ProjectV2 {
          items(first: 100, after: $endCursor) {
            nodes {
              id isArchived
              content {
                __typename
                ... on Issue { id number title state url repository { nameWithOwner } }
                ... on DraftIssue { id title updatedAt }
                ... on PullRequest { id number title url }
              }
              fieldValueByName(name: "Status") {
                ... on ProjectV2ItemFieldSingleSelectValue { name optionId }
              }
            }
            pageInfo { hasNextPage endCursor }
          }
        }
      }
    }'
```

Status が別名なら、クエリのフィールド名も合わせる。通常の Issue は所属リポジトリと Issue URL で Project item を特定する。DraftIssue は Project URL と item ID の組で特定し、本文の取得にはその項目の `content.id` を使う。既存 change の照合や再開にも同じ出典を使う。

## Issue の着手時に Project Status を変更する

共通設定の `status_update.target` が `tracking` で、状態更新の条件を満たす場合に実行する。状態や選択肢を新しく追加しない。[状態更新の条件](status-update.md)

対象が未登録、archived、閲覧不能のいずれかなら更新保留とする。自動で Project に追加したり archive を解除したりしない。目的の option ID なら更新を省き、完了扱いの状態から戻す場合は再着手の指示を確認する。

```bash
GH_HOST="<host>" gh project item-edit \
  --project-id "<project-id>" --id "<item-id>" \
  --field-id "<status-field-id>" --single-select-option-id "<option-id>"
```

更新後は同じ item の Status を再取得する。HTTP の成否に加え、GraphQL の `errors` と `data` も確認する。一部しか取得できていなければ完全な一覧として使わず、複数項目の更新結果は 1 件ずつ記録する。認証失敗や権限不足は診断を示し、別ホストや別の書き込み API で回避しない。

公式仕様: [gh api（変数・ページネーション）](https://cli.github.com/manual/gh_api)、[Issue の GraphQL フィールド](https://docs.github.com/en/graphql/reference/issues)、[Project と DraftIssue のフィールド](https://docs.github.com/en/graphql/reference/projects)。Enterprise では対象サーバーの対応状況も確認する。
