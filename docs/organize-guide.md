# organize-guide

daily-pilot のフォルダ整理（organize）の詳細手順。

### 起動
```
/daily-pilot organize [対象フォルダパス?]
```

### Step 0: フォルダ指定の解決

**Case 1: 引数あり**
- そのフォルダでスキャン（一時利用、config 変更なし）

**Case 2: 引数なし + config に organize_default_folder あり**
- config の organize_default_folder でスキャン（確認なし）

**Case 3: 引数なし + config に organize_default_folder なし（初回）**
- AI が Vault スキャンで INBOX らしいフォルダ（INBOX / 00_INBOX / inbox 等）を探索
- 見つかった: 「{パス} を使いますか？」確認 → yes で config 保存
- 見つからない or 「他を指定」: パス入力を求める → スキャン → 完了後「次回も default に？」確認

### Case 3-B: INBOX が見つからない or 「他を指定」

AI: 「整理したいフォルダのパスを教えてください」

→ ユーザー指定パスでスキャン実行

#### 【必須】完了後の default 化確認

organize 処理が完了したら、AI は **必ず** 以下を提示する:

```
{指定パス} で整理を完了しました。

次回 organize でもこのフォルダを default にしますか？

1. yes（config.organize_default_folder に保存、次回から確認なしで使う）
2. no（一時利用、config 変更なし）
```

- 「1」選択時 → `.daily-pilot-config.md` の `organize_default_folder` を更新
- 「2」選択時 → 一時利用扱い、config は変更しない

**この確認は必ず出すこと（スキップしない）。B-007 で発見されたバグの修正。**

### Step 0.5: config 整合性チェック
- config.organize_default_folder の存在確認
- 不在の場合は「別フォルダを指定 / INBOX 再探索 / キャンセル」を確認

### Step 1: スキャン
ファイル名・本文要約・更新日・繰り返し出るキーワードを抽出

### Step 2: プロジェクト候補の提示
- 候補ごとに根拠ファイルを示す
- 分類不可ファイルも報告

### Step 3: 1問1答で各候補の扱いを決定
各候補について:
- A. 新規プロジェクト登録
- B. 既存プロジェクトに紐づける
- C. スキップ
- D. 名前を変えて登録

### Step 4: 採用された候補ごとにファイル分類を提示
- project-owned (移動)
- shared-resource (移動せずリンク参照)
- external-source (URL/検索語のみ project.md に記録)
- pending (元の場所に残し organize-log に記録)

### Step 5: 一括処理
- フォルダ作成
- project-owned ファイル移動
- shared-resource/external-source は project.md に追記
- pending は元の場所のまま、organize-log に記録

### Step 6: 完了報告 + 未分類リスト + 今後の保存先ルール

### organize-log 形式
```markdown
# organize log 2026-05-24

## 対象フォルダ
Vault/INBOX

## 採用されたプロジェクト
- A社提案（新規作成）
- 学習計画（既存にマージ）

## 実行された操作
- 作成: Projects/A社提案/project.md
- 移動: INBOX/A社議事録-2026-05-20.md → Projects/A社提案/
- リンク参照追加: Projects/A社提案/project.md に Resources/共通営業テンプレート.md

## 残置されたファイル（未分類）
- INBOX/不明1.md

## 今後の保存先ルール（更新）
- A社案件の議事録/資料 → Projects/A社提案/
- 共通営業テンプレ → Resources/ から参照
```
