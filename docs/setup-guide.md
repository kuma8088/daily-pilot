# setup-guide

daily-pilot の初期設定（setup）とプロジェクト管理（project）の詳細手順。

## setup ブロック

### 起動
```
/daily-pilot setup
```

### 起動時の自動スキャン
AI が Vault をスキャンし、PARA フォルダ・Daily Note・プロジェクト候補を提示してから質問に入る。

### 質問フロー（1問1答、処理は全部終わってから一括）

**Q1: PARA フォルダ構成の確認（PARA 説明 + 選択肢）**

PARA 説明:
- Projects/  : 締切ある進行中の仕事（提案書、コース制作、契約交渉）
- Areas/     : 継続的な責任領域（経理、健康管理、家庭、チーム運営）
- Resources/ : 後で使うかもしれない参考資料（ブックマーク、リサーチ、Tips集）
- Archive/   : 終わった/休眠中のもの（過去案件、過去学習、完了プロジェクト）
- 詳しく → {PARA 解説動画 URL のプレースホルダー}

スキャン結果（あり / なし）を提示して選択:
- A. 既存の PARA フォルダを使う（不足分は作成）
- B. PARA で新規作成（すべて新規）
- C. PARA を使わない → Q1.5: project file の保存場所を指定（例: Vault/仕事/）

**Q2: Obsidian の Daily Notes コアプラグインを毎日使っていますか？**
- 「設定 > コアプラグイン > Daily notes で有効化するもの、YYYY-MM-DD.md が自動生成される機能」を明記
- yes / no で構成が分岐

**Q3: 使う情報源（複数可）**
- Obsidian Vault（必須）
- Gmail / Outlook
- Google Calendar / Outlook Calendar
- Google Drive / OneDrive / SharePoint
- Notion / Web 検索
- その他（Stripe / PayPal / Asana / Linear など、自由入力）

**Q4: 今進めている仕事のプロジェクト名は？**（日本語OK）
**Q5: そのプロジェクトの目的は？**（一言）
**Q6: 次に出す成果物があれば？**（なければ「なし」）
**Q7: 関係者は？**（なければ「なし」）
**Q8: 締切は？**（なければ「なし」）

**Q8.5: 他にも今進めているプロジェクトはありますか？**
- yes → 次の Q4-Q8 を繰り返す
- no  → Q9 へ

**Q9: 上記設定で実行して良いですか？**

### 一括処理（Q9 yes 後）
1. 不足 PARA フォルダ作成（C 選択時は除く）
2. `daily-pilot/{organize-log, notes}/` 作成
3. `.daily-pilot-config.md` に Q2/Q3 を記録
4. `Projects/{プロジェクト名}/project.md` を順次作成（日本語フォルダ名 + 英語 frontmatter）
5. setup summary 出力

### 命名規則
- プロジェクトファイル名: 日本語OK（例: `Projects/A社提案/project.md`）
- frontmatter は英語

### 設定永続化
- `daily-pilot/.daily-pilot-config.md` に保存
- 2 回目以降は config を黙って読む。「変更しますか」確認なし
- 変更したいときは `/daily-pilot setup` を明示再実行

### setup summary 出力例
```
## daily-pilot setup 完了
- PARA: Projects/, Areas/, Resources/, Archive/ (Vault/ 直下)
- daily-pilot/: organize-log/, notes/
- Daily Note 利用: yes
- 使う情報源: Obsidian, Gmail, Calendar, Drive
- 登録済みプロジェクト: A社提案
- 次にやること: /daily-pilot morning で今朝の準備を試す
```

## project ブロック

### 起動
```
/daily-pilot project                       # 引数なし → メニュー
/daily-pilot project add                   # 直接実行（上級者ショートカット）
/daily-pilot project update [プロジェクト名]
/daily-pilot project status [名前] [新status]
/daily-pilot project list
/daily-pilot project archive [プロジェクト名]
```

### 5 つの操作

**1. add**
setup の Q4-Q8 と同じフロー → project.md 作成 → 推奨セクション追加を促す
> 「project.md ができました。morning の精度を上げるには以下も追加すると効果的:
>  スケジュール / 課題 / 見ておくべき資料 / ニュース・情報源
>  今追加しますか？（yes / 後で / スキップ）」

### add 完了後（必須）: 推奨セクション追加の提案

project.md 作成完了後、AI は以下を **必ず** 提示する:

```
project.md ができました。

morning の精度を上げるには、以下の推奨項目も追加すると効果的:
- スケジュール / マイルストーン
- 課題
- 見ておくべき資料
- 日々のニュース・情報源

今追加しますか？

1. はい、項目を順に埋める（推奨）
2. 後で project update で個別に追加
3. スキップ
```

- 「1」選択時 → 各推奨項目を 1問1答で 埋める
- 「2」選択時 → setup フロー終了、ユーザーが後日 project update を実行
- 「3」選択時 → setup フロー終了

**この提案は必ず出すこと（スキップしない）。B-008 で発見されたバグの修正。**

**2. update**
更新項目:
1. 目的 / 2. 次に出す成果物 / 3. 関係者 / 4. 締切 / 5. 現状
6. 気づき追加 / 7. スケジュール / 8. 課題 / 9. 見ておくべき資料 / 10. ニュース・情報源
11. その他（自然言語）

**3. status**
- active / onhold / completed / archived
- archived 選択時は archive 操作に自動遷移

**4. list**
- active / onhold / completed / archived で分類表示
- `--status=active` で絞り込み

**5. archive**
- フォルダ移動（Projects/X/ → Archive/X/）
- config 整合性チェック
- もし organize_default_folder が移動対象だった場合は更新確認

### project.md 仕様

```markdown
---
project_id: a-company-proposal      # 必須
status: active                       # 必須
purpose: A社向けの提案の質を上げる    # 必須
next_deliverable: 提案書 v1          # 必須
stakeholders: [A社窓口, 上司]         # 必須
deadline: 2026-06-15                # 必須
created: 2026-05-24                 # 自動
---

# {プロジェクト名}

## 目的（詳細）

## スケジュール / マイルストーン  ★推奨（morning 精度の源）
- YYYY-MM-DD: 何をする

## 課題（現時点）  ★推奨

## 見ておくべき資料・ファイル  ★推奨

## 日々のニュース・情報源  ★推奨

## 履歴  ★自動蓄積（review が追記）

## 気づき・学び  ★自動蓄積（review が候補提示）
```

### config 影響時の対応
- archive 実行時、config.organize_default_folder が移動対象を指していた場合:
  - A. 移動先に更新
  - B. クリア（次回 organize で再設定）
  - C. このまま（次回 organize 時にエラー）

## Config 仕様

ファイル: `daily-pilot/.daily-pilot-config.md`

```yaml
---
setup_completed: true
para_layout:
  projects: Vault/Projects/
  areas: Vault/Areas/
  resources: Vault/Resources/
  archive: Vault/Archive/
projects_root: Vault/Projects/    # PARA 使わない時は別パス
daily_note_used: true
daily_note_path: Vault/Daily/
data_sources:
  - obsidian
  - gmail
  - google_calendar
  - google_drive
organize_default_folder: Vault/INBOX/
---
```

更新タイミング:
- 明示的指示があるときのみ
- 整合性チェックでフォルダ消失等を検出した場合のみ確認
