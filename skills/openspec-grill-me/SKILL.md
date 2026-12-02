---
name: openspec-grill-me
description: apply 前のアクティブな OpenSpec change を一問ずつレビューし、確定した判断を既存の仕様・design・tasks に反映する。propose や issue の後で、計画の曖昧な点を明確にし、成果物間の矛盾や受け入れ条件を確認したいときに使う。
metadata:
  author: yoshi1220
  version: "1.1.0"
  based_on: japanese/base/speckit-grill-me
---

# OpenSpec Grill Me

```text
$openspec-grill-me [<change-name>] [重点的に確認したい内容]
```

対象は apply 前のアクティブな change 1 件。名前の指定があれば優先し、省略された場合は直前の propose / issue で選んだ change を使う。会話で対象を特定できない場合は、候補が 1 件ならそれを使い、複数なら名前と状態を示して選択を待つ。

ユーザーが別の言語を指定しない限り、質問と説明は日本語にする。編集は選択した change の既存の差分仕様・design・tasks に限る。proposal は要求と範囲を確認するために読む。レビューのみの依頼では修正案を提示する。実装開始済みと分かった時点で面談を終える。

## 面談の進め方

各段階に入ったら対応する参照資料を開く。最初の質問は手順 1〜3 で準備し、保存と終了の手順はそれぞれの段階で参照する。

1. store、スキーマ、編集できる既存ファイルを確かめる。対象がなければ理由を伝える。Issue 由来ならチケットの AC 原文と ID を引き継ぐ。[対象の特定](references/resolve-change.md)
2. 明示された全目標を 6 観点と 10 カテゴリで確認する。同じ判断にはセッションを通じて一つの ID を使う。[初回スキャン](references/coverage.md)・[論点の照合](references/decision-matching.md)
3. 事実を先に調べ、前提がそろった論点から一問ずつ聞く。選択肢には推奨案と根拠を添え、自由入力も受け付ける。質問数に上限は設けず、ほかの目標の中核観点を確認してから派生論点を掘り下げる。[面談の進行](references/interview.md)
4. 回答や調査で論点が決まるたびに、関係する成果物を更新し、反映した内容を読み直して検証する。事実、受諾済みの回答、その回答から導いた帰結を区別する。レビューのみの場合は提案と未反映箇所を会話に残す。[確定事項の保存](references/record-decisions.md)
5. 質問と調査が尽きたら[再スキャンと終了の確認](references/finish.md)へ進む。新しい論点があれば面談に戻る。全論点が Clear / Resolved / Outstanding / Deferred になったら、保留理由と実装への影響を示し、ユーザーの納得を確認する。途中で中断の指示があれば同じ資料の「中断終了経路」に進む。

最後に対象成果物と AC の対応を検証し、変更箇所、保留事項、次に進める条件を報告する。面談の終了後は新しい指示を待つ。
