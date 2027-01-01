# 論文知見ノート

週次新着論文チェック（cron `paper-watch-weekly`）で報告した論文の知見を蓄積するページ。
公開URL: https://sota1965.github.io/k-/

## 構成
- `index.html` — ページ本体（静的）
- `papers.json` — 論文データ（配列）。ページが読み込んで新しい順に表示する

## 論文の追加方法
`papers.json` の配列に次の形式のオブジェクトを追加して push する。

```json
{
  "report_date": "2027-01-07",
  "field": "野球",
  "title_en": "英語原文タイトル",
  "title_ja": "短い日本語の言い換え",
  "journal": "掲載誌",
  "summary": "概要",
  "findings": "知見（分かったこと）",
  "limitations": "限界・注意点",
  "url": "https://...",
  "field_note": "現場への読み替え（なければ空文字）"
}
```

- `field` は「野球」「鍼灸・あん摩」「S&C」「スポーツ医学」のいずれか。野球関連は「野球」を優先
- 知見は抄録ベース。数値・効果量は報告文のまま正確に転記し、作らない
- 要点が未記入の場合は summary / findings を空文字にする（ページ上で「要点未記入」と表示される）
