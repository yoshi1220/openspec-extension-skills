# GitHub での Intake

GitHub を使う場合に読む。ホストの特定、認証の確認、親 Issue の子や Project の取得は共通の手順に従う。**Status 更新操作は実行しない**。ホスト、所有者、リポジトリ、Project 番号は設定から決め、すべての `gh` 呼び出しに `GH_HOST=<host>` を指定する。[共通の GitHub 取得手順](../../openspec-issue/references/github.md)

以下の番号・ホスト等は、確認した値へ置き換える。タイトル等の自由文は、構造化引数か安全な CLI 引数配列で渡す。

## 書き込み前の照合

クローズされていない Issue だけを、`state=open` を指定して最後のページまで取得する。例として REST の結果を専用一時領域へ保存する。

```bash
GH_HOST="<host>" gh api --paginate --slurp \
  "repos/<owner>/<repo>/issues?state=open&per_page=100" \
  > "<temporary-directory>/issues.json"
```

REST の一覧には PR も含まれるため、`pull_request` を持つ要素を候補から除く。状態が `open` の Issue を対象に、番号・タイトル・ラベル・URL・更新日時で候補を絞って本文を読む。`gh issue list` や検索を使う場合も、`--state open` や `is:open` で同じ範囲に絞る。`--slurp` の結果は全ページをまとめ、途中のページ取得に失敗しても「残りなし」とは扱わない。

```bash
GH_HOST="<host>" gh issue view "<number>" --repo "<owner>/<repo>" \
  --json id,number,title,body,labels,state,url,updatedAt
```

新しい作業項目や親 Issue に分類が必要なら、プロジェクト規約と実在するラベルや Issue type を照合する。ラベル一覧は `GH_HOST="<host>" gh api --paginate --slurp "repos/<owner>/<repo>/labels?per_page=100"` で取得できる。たとえば `pbi` や `epic` は、そのラベルを使う案件でのみ指定する。分類のために新しいラベルを定義したり、既存チケットのラベルを変更したりしない。

親子階層が設定されていれば各段の直下の子を、追跡先が設定されていれば Project 項目を取得する。共通の取得手順で全ページを読み、Issue の状態で候補を絞る。親・子・関連 Issue は `OPEN` のものだけを調べ、`CLOSED` の本文を追加取得しない。Project の Status や項目の archive 状態を、Issue 自体の `OPEN` / `CLOSED` と混同しない。

DraftIssue を扱う運用では、クローズ相当の判定方法を確認する。判定できなければ候補から外す。sub-issue を使う段では、次の照会で直接の親と状態を確認する。クローズ済みの親の本文・子一覧は取得しない。

```bash
GH_HOST="<host>" gh api graphql \
  -H 'GraphQL-Features: sub_issues' \
  -f owner="<owner>" -f repo="<repo>" -F number="<number>" \
  -f query='
    query($owner: String!, $repo: String!, $number: Int!) {
      repository(owner: $owner, name: $repo) {
        issue(number: $number) {
          id number url state updatedAt
          parent { id number url state }
        }
      }
    }'
```

GraphQL に `errors` がある場合や、repository / issue 自体が null の場合は、親子関係がないとは判断しない。エラーなく対象 issue を取得でき、`parent` だけが null なら、親が未設定と判断できる。Enterprise で API が異なる場合は、そのサーバーの正式な同等 API を確認する。必要な機能が使えなければ紐付けは未対応とし、本文リンクだけで成功とは報告しない。

## 新規作成と追跡先への登録

新規の親 Issue と作業項目は [標準書式](ticket-format.md) またはプロジェクト書式で本文を用意する。作成直前にも、クローズされていない範囲で今回の要望と一致する既存チケットがないか確認する。

```bash
GH_HOST="<host>" gh issue create --repo "<owner>/<repo>" \
  --title "<title>" --body-file "<temporary-body-file>" \
  --label "<confirmed-label>"
```

`--label` は新規 Issue に付ける確認済みのラベルがある場合に指定する。同梱例の `type: Issue` は通常の Issue を表す。案件で組織の Issue type を指定する場合は、対応する CLI の `--type "<confirmed-type>"` または同等の操作を使う。返された URL から Issue を再取得し、number と GraphQL node ID を記録する。Issue type を指定した場合は反映も確認する。作成応答が不明なら、近い時刻・タイトル・本文等で照合してから判断し、同じ create を再送しない。

追跡先に Project が指定されている場合に登録する。まず URL / Issue ID で既存項目を照合し、登録済みなら追加を省く。既存項目が archived ならその状態を報告し、archive を解除しない。追跡先での表示が必要なら未完了として扱う。対象 Project はタイトルで曖昧に選ばず、URL の owner と番号で特定する。

```bash
GH_HOST="<host>" gh project item-add "<project-number>" \
  --owner "<project-owner>" --url "<issue-url>" --format json
```

Intake では `gh project item-edit` や Status 変更の mutation を呼ばない。新規登録時の既定値や Project 自動化による状態はサービス側の動作として確認・報告し、意図的な状態変更操作と混同しない。

GitHub Project URL しかなく作成先リポジトリが未確定なら、Issue を作る前に特定する。DraftIssue を選ぶ運用が明示されていなければ、Issue の代わりに draft item を作って番号を捏造しない。

## 親 Issue の sub-issue として紐付ける

この手順は sub-issue を使う隣接する段に適用する。一段構成なら親に関する照会と操作を省く。親と子の URL / node ID、現在の親、Issue の状態を照合する。親か子が `CLOSED` なら紐付けを止める。同じ親なら省略し、別の親がある場合は自動で移動しない。親がない場合だけ、確認済み node ID で追加する。

```bash
GH_HOST="<host>" gh api graphql \
  -H 'GraphQL-Features: sub_issues' \
  -f parentId="<parent-node-id>" -f childId="<child-node-id>" \
  -f query='
    mutation($parentId: ID!, $childId: ID!) {
      addSubIssue(input: {issueId: $parentId, subIssueId: $childId}) {
        issue { id number url }
        subIssue { id number url }
      }
    }'
```

`replaceParent: true` は指定しない。Issue 番号、REST の整数 ID、GraphQL node ID を混同しない。反映後は子の親と、親の子一覧を再取得して照合する。

## 既存本文への追記

編集直前に `gh issue view` で最新本文・状態・更新日時を再取得する。`CLOSED` に変わっていれば追記を止める。`OPEN` なら計画同期が必要かも再評価し、最新本文を保持したまま必要な行だけを加え、一時ファイルへ保存する。

```bash
GH_HOST="<host>" gh issue edit "<number>" --repo "<owner>/<repo>" \
  --body-file "<temporary-body-file>"
```

この操作は本文全体を置き換えるため、古い本文を使わない。`gh issue edit` が同時更新を確実に検出するとは想定せず、更新後に追記と既存内容の保持を確認する。今回の編集対象に親や関連チケットを含む場合も同じ手順で追記する。コメント、既存ラベル、担当者、状態を変更するオプションは付けない。

公式仕様: [Issue 一覧の状態指定](https://docs.github.com/en/rest/issues/issues#list-repository-issues)、[gh api](https://cli.github.com/manual/gh_api)、[gh issue create](https://cli.github.com/manual/gh_issue_create)、[gh issue edit](https://cli.github.com/manual/gh_issue_edit)、[Project 登録](https://cli.github.com/manual/gh_project_item-add)、[GraphQL addSubIssue / parent](https://docs.github.com/en/graphql/reference/issues)。Enterprise の対応状況は実行時に確認する。
