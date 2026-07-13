# pptx視認性改善プロジェクト セットアップ指示書

> この指示書をリポジトリ直下に置き、Claude Codeに「pptx-improver-setup.md を読んでセットアップして」と指示してください。
> セットアップ完了後はこのファイルは不要です（CLAUDE.mdが引き継ぎます）。

---

## プロジェクトの目的

Salesforce導入案件の既存資料（業務フロー図などの.pptx）の視認性を改善する。
方針: pptxを一度だけJSONに抽出し、以降はJSONとスクリプトだけを扱うことでトークン消費を抑え、ルールベースで一貫した品質の資料を出力する。

## Step 1: ディレクトリ構成を作成する

```
.
├── CLAUDE.md              # デザインルール＋作業手順（Step 2で作成）
├── input/                 # 元のpptxを置く場所
├── extracted/             # 抽出したJSON（スライド単位）
├── scripts/
│   ├── extract.py         # pptx → JSON 抽出
│   ├── render.py          # 確認用PNG出力
│   └── rebuild.py         # ルール適用してpptxを修正
├── output/                # 改善後のpptx
├── preview/               # 確認用PNG
└── reference/             # 「良い例」スライドのJSON（Few-shot用）
```

## Step 2: CLAUDE.md を作成する

以下の内容でCLAUDE.mdを作成すること。
（色・フォント・数値は初期値。お客様のブランドガイドラインが判明したら差し替える）

```markdown
# このプロジェクトについて
Salesforce導入案件の業務フロー図（pptx）の視認性改善。
処理フロー: input/のpptx → scripts/extract.py でJSON化
→ ルール違反を報告 → 承認後 scripts/rebuild.py で適用 → output/へ出力。

# 最重要ルール
- 業務内容のテキスト（文言）を勝手に変更しない。変更は見た目のみ。
- 全スライドへの一括適用の前に、必ず1スライドで試行し承認を得る。
- extracted/ のJSONを読む際は、対象スライドのファイルだけを読む。
  デッキ全体を一度にコンテキストへ入れない。

# デザインルール
## フォント
- 本文: Meiryo UI 14pt以上。14pt未満は14ptに引き上げる
- タイトル: 24pt、太字

## 配色（この4色以外使用禁止）
- 通常プロセス: #4472C4（白文字）
- 判断分岐: #ED7D31（白文字）
- システム自動処理: #70AD47（白文字）
- 注釈・補足: #F2F2F2（黒文字 #333333）

## レイアウト
- シェイプは0.25インチグリッドにスナップ
- 箱同士の間隔は最低0.3インチ
- コネクタはすべて直交（elbow）・矢印付き
- 1スライドの箱は最大12個。超える場合は分割を提案する

## 禁止事項
- グラデーション、影の多用
- フリーフォーム矢印
- 5色以上の使用

# 作業手順
1. extracted/ の対象JSONを読み、ルール違反をスライドごとにリストアップして報告する
2. ユーザーの承認後、rebuild.py を修正・実行して適用する
3. 確認が必要なスライドのみ render.py でPNG化する
4. レイアウト判断に迷ったら reference/good_example.json の間隔・構成に合わせる
```

## Step 3: scripts/extract.py を作成する

python-pptx を使用。要件:

- input/ 内のpptxを読み、スライドごとに extracted/slide_01.json 形式で出力
- シェイプごとに抽出する情報:
  - id、種別（矩形/角丸矩形/矢印/テキストボックス/コネクタ等）
  - テキスト内容
  - 位置（left, top）とサイズ（width, height）※EMU値のままでよい
  - 塗り色、枠線色（RGB hex）
  - フォントサイズ（pt）、フォント名、太字有無
- コネクタは接続元・接続先のシェイプIDを記録する
- グループ化されたシェイプは再帰的に展開する（フロー図はグループ化されていることが多い）
- 取得できない属性（テーマ継承色など）は null とし、エラーで止めない
- デッキ全体のサマリ（スライド数、スライドごとのシェイプ数・タイトル）を
  extracted/_summary.json にも出力する

注意: SmartArtや画像として貼られたフロー図はpython-pptxで中身が取れない。
extract実行時にそのようなスライドを検出したら、警告としてリストアップすること
（該当スライドは別途PNG化して人間＋AIで構造を書き起こす）。

## Step 4: scripts/render.py を作成する

- LibreOffice headless を使って指定スライドのみPNG化する
  （`soffice --headless --convert-to png`。未インストールなら
  `sudo apt install -y libreoffice` を案内する）
- 日本語フォント対応: WSL2のLibreOfficeにはMeiryo UIが無く、
  そのままでは文字化け・豆腐になる。以下のいずれかを実施すること:
  - `sudo apt install -y fonts-noto-cjk` を入れ、プレビューは近似フォントと割り切る
  - 忠実なプレビューが必要なら、Windows側フォントをWSLから参照する設定を追加する
    （/etc/fonts/local.conf に /mnt/c/Windows/Fonts を追加し `fc-cache -fv`）
- 出力先は preview/、横幅は1000px程度に抑える（トークン節約のため低解像度でよい）
- 引数でスライド番号を指定できるようにする（全スライド出力はオプション扱い）

## Step 5: scripts/rebuild.py を作成する

方式A（元pptxの直接修正）を基本とする:

- input/ のpptxをコピーして開き、CLAUDE.mdのデザインルール違反箇所のみ書き換えて
  output/ に保存する
- 実装する修正（初期スコープ）:
  1. フォントサイズの引き上げ（14pt未満 → 14pt）
  2. 塗り色を4色パレットの最も近い色に正規化（ΔEなど単純な色距離でよい）
  3. 文字色を背景色に応じて白/黒に自動設定
- 適用対象スライドを引数で指定できるようにする（まず1枚で試すため）
- 適用した変更のログ（何を何から何へ変えたか）を標準出力に出す

レイアウト再配置（グリッドスナップ、コネクタの直交化）は第2段階とし、
初期スコープが安定してから追加する。

## Step 6: 動作確認の手順（セットアップ後に実施）

1. input/ にpptxを置く → extract.py 実行
2. extracted/_summary.json と警告を確認
3. 代表的な1スライドのJSONを読み、ルール違反リストを報告
4. 承認後、そのスライドだけ rebuild.py を適用
5. render.py でPNG化し、仕上がりを確認
6. 問題なければ全スライドへ展開
7. 完成した1枚のJSONを reference/good_example.json として保存

## 補足（実行環境: Windows 11 + WSL2）

- リポジトリはWSL2側のファイルシステム（~/ 配下）に置くこと。
  /mnt/c/ 配下（Windows側）で作業するとファイルI/Oが極端に遅くなる。
  input/へのpptx投入はエクスプローラーのアドレスバーに `\\wsl$` と入力して
  WSL側フォルダへコピーするか、`cp /mnt/c/Users/<name>/Downloads/xxx.pptx input/` で行う
- 依存パッケージ: python-pptx。uvで管理する
  （`uv init` → `uv add python-pptx`、実行は `uv run scripts/extract.py`）
- 会話でpptxを直接生成・再生成しない。生成は必ずスクリプト経由で行う
  （トークン節約と再現性のため）
- 新しいデッキが来たときの定常運用は「input/に置く → 抽出 → 違反リスト確認
  → 承認 → 適用 → 気になるスライドのみPNG確認」のみ
