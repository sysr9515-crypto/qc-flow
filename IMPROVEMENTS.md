# QC Flow 改善記録

別のAIや開発者が後から見て「何を・なぜ・どう変えたか」が分かるようにする記録です。
新しい改善は上に追記してください（日付、変更内容、理由、変更ファイル、コミット）。

## 2026-12-16 グラフを上、表を下に配置

- 実施者: Muse（Sakoの依頼「上にグラフ下に表がいい」）
- 変更ファイル: `index.html` のみ（CSS追記のみ、ロジック変更なし）
- 変更内容: `.work` を2カラム（左=データ入力表、右=グラフ）から1カラムに変更し、`.work .preview{order:-1}` でグラフ（プレビュー）を上、データ入力表を下に配置。全画面幅で上下配置になる。
- コミット: `9480f46`（Layout: graph on top, data table below）

## 2026-12-16 下部フローティングタブバー（アイコンのみ）

- 実施者: Muse（Sakoの依頼）
- 依頼内容: 上（左側）にあった道具選択タブを下に移し、半透明で浮かせて、マーク（アイコン）のみで選択できるようにする。イメージはLINEの下部タブバーのような丸い浮遊バー。
- 変更ファイル: `index.html` のみ（CSS追記＋タブ生成部の属性追加）。機能・データ処理のロジックは変更なし。
- 変更内容:
  - `aside`（道具選択）を画面下部に固定した半透明の丸いバーに変更。`backdrop-filter: blur(20px) saturate(1.5)` のすりガラス風、`border-radius: 999px`、下から14px浮かせて中央配置（最大幅680px、スマホでは画面幅−16px）。
  - タブは文字を消してアイコンのみ表示（`.tool>span{display:none}`）。7つの道具＋ガイド（電球アイコン）が横一列に等分で並ぶ。
  - 選択中タブは楕円形にハイライト（`--active` の半透明背景）。
  - アイコンだけでも分かるよう、タブボタンに `title` と `aria-label`（道具名、多言語対応の `t()` 経由）を追加。ホバー／長押しで道具名が出る。
  - 左カラムが無くなったため `#layout` を1カラム化し、バーと重ならないよう `body` に下余白（104px、スマホ92px）を追加。
  - ダークモードでも追従するよう、色は既存のCSS変数（`--surface` / `--edge` / `--active` / `--hover`）を `color-mix` で半透明化して使用。
- 確認: JS構文チェック（node --check）OK。push後、公開ページ https://sysr9515-crypto.github.io/qc-flow/ に反映を確認。
- コミット: `4f5694a`（Move tool tabs to floating translucent bottom bar (icon only)）
- 注意: オフライン版ZIP（`QCFlow-Share.zip`）は未更新。ZIP内の `QCFlow.html` は旧レイアウトのままなので、次にZIPを作り直すときにこの変更を取り込むこと。

## それ以前（記録開始前の主なコミット）

- 2026-12-12 `59fc85b` Add multilingual QR sharing with PNG download and link copy
- 2026-12-12 `eff213e` Publish multilingual QC Flow with editable charts and offline package
