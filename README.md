# 近代史の復習ノート

中学生の高校入試対策用、四択クイズのサイトです。範囲は明治後半から第二次世界大戦の前までです。

公開ページ: https://asurain2023.github.io/kindaishi-note/

## 問題の増やし方

`questions.csv` に1行ずつ足します。列は次のとおりです。

| 列 | 内容 |
|---|---|
| id | 問題の番号。重複させず、公開後は変えない（生徒の記録がこの番号に結びつくため） |
| unit | 単元名 |
| question | 問題文 |
| answer | 正解 |
| wrong1〜wrong3 | 不正解の選択肢 |
| explanation | 解説 |

Googleスプレッドシートで編集する場合は、CSV形式でダウンロードし、`questions.csv` という名前で上書きしてください。
