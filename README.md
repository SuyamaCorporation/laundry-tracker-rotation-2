# 洗濯ローテーション・トラッカー

- **スラグ**: 62-laundry-tracker-rotation
- **カテゴリ**: B:lifestyle / バケット: practical
- **スコア**: F10 N6 V8 FUN5 R1 = 8.3

## 機能要旨
衣類カテゴリ別（シャツ/タオル/シーツ/ジーンズ/パジャマ/バスマット 等）の最終洗濯日と推奨頻度を管理。推奨頻度との差分から「本日洗うべきリスト」を自動算出し、超過アイテムは赤シャドウで強調する。

## 使い方
1. 既定 6 アイテム + 推奨頻度（日数）が初期表示
2. 「洗濯した」ボタンを押すと最終洗濯日が今日になる
3. 推奨頻度を経過したアイテムは「本日洗濯すべきアイテム」セクションに自動表示
4. 「アイテム追加」フォームでカスタム衣類を登録可能

## localStorage キー
- `laundry-tracker-rotation:items`

## ビジュアル要件
- 配色: indigo-900 / blue-300（夜の洗面所イメージ）
- 背景: 斜めグラデーション（indigo-950 → blue-300）
- アニメ: 洗濯機ドラム（CSS only・spin 3s linear infinite）

## a11y
- 全 input/button に `aria-label`
- 本日リストは `aria-live="polite"`
- ボタンは Tab/Enter で操作可

## 外部依存
- Tailwind CDN のみ

## 起動方法
`index.html` をブラウザで開く（オフライン動作可）
