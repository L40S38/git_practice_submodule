# Git コマンド練習ガイド

このガイドでは、実際にファイルを編集しながらGitコマンドを練習できます。

## 🚀 練習の開始

### 1. 練習環境のセットアップ

練習を始める前に、専用の作業ディレクトリを作成してGitリポジトリを初期化します。

#### セットアップ手順

**Step 1: practiceディレクトリに移動**
```cmd
# プロジェクトルートから practice ディレクトリに移動
cd practice
```

**Step 2: 練習用ディレクトリの作成**
```cmd
# 既存のtemp-repoがある場合は削除
if exist temp-repo rmdir /s /q temp-repo

# 新しい練習用ディレクトリを作成
mkdir temp-repo
cd temp-repo
```

**Step 3: Gitリポジトリの初期化**
```cmd
git init
```

**Step 4: サンプルファイルのコピー**
```cmd
# sample-projectフォルダからファイルをコピー
copy ..\sample-project\* .

# コピーされたファイルを確認
dir
```

コピーされるファイル：
- `app.py` - Python サンプルアプリケーション
- `config.json` - 設定ファイルサンプル
- `requirements.txt` - 依存関係リスト

**Step 5: 初期コミットの作成**
```cmd
git add .
git commit -m "Initial commit: Add sample project files"
```

**Step 6: セットアップ確認**
```cmd
# 現在のブランチ情報
git branch

# リポジトリの状態確認
git status

# コミット履歴の確認
git log --oneline

# 作業ディレクトリの確認
dir
```

**セットアップ完了の確認項目：**
- ✅ `temp-repo` ディレクトリが作成されている
- ✅ Gitリポジトリが初期化されている（`.git` フォルダの存在）
- ✅ サンプルファイル（3個）がコピーされている
- ✅ 初期コミットが作成されている
- ✅ `main` ブランチにいる

セットアップが完了したら、練習用ディレクトリに移動：

```cmd
cd temp-repo
```

## 📝 練習メニュー

### Level 1: 基本操作
- [A. ファイル編集とコミット](#a-ファイル編集とコミット)
- [B. ログとステータスの確認](#b-ログとステータスの確認)
- [C. 差分の確認](#c-差分の確認)

### Level 2: ブランチ操作
- [D. ブランチの作成と切り替え](#d-ブランチの作成と切り替え)
- [E. 並行開発の実践](#e-並行開発の実践)
- [F. ブランチのマージ](#f-ブランチのマージ)

### Level 3: 応用操作
- [G. リベースの実践](#g-リベースの実践)
- [H. コンフリクトの解決](#h-コンフリクトの解決)
- [I. 取り消し操作](#i-取り消し操作)

### Level 4: 高度な操作
- [J. Cherry-pick](#j-cherry-pick)
- [K. Stash](#k-stash)
- [L. Reflog](#l-reflog)

---

## Level 1: 基本操作

### A. ファイル編集とコミット

**目標**: ファイルを編集してコミットを作成する

1. **現在の状態を確認**
   ```cmd
   git status
   git log --oneline
   ```

2. **main.py を編集**
   - ファイルを開いて、`show_basic_info()` 関数を以下のように修正：
   ```python
   def show_basic_info():
       """基本情報を表示"""
       print("\n📋 基本情報:")
       print("- バージョン: 1.1.0")  # 1.0.0 から 1.1.0 に変更
       print("- 作成日: 2024年10月")
       print("- 目的: Git学習")
       print("- 更新日: 2024年10月28日")  # この行を追加
   ```

3. **変更を確認**
   ```cmd
   git status
   git diff
   ```

4. **変更をステージング**
   ```cmd
   git add main.py
   git status
   ```

5. **コミットを作成**
   ```cmd
   git commit -m "Update version to 1.1.0 and add update date"
   ```

6. **結果を確認**
   ```cmd
   git log --oneline
   git show HEAD
   ```

### B. ログとステータスの確認

**目標**: 様々な方法でリポジトリの状態を確認する

1. **様々なログ表示**
   ```cmd
   git log
   git log --oneline
   git log --graph --oneline
   git log --stat
   ```

2. **特定コミットの詳細**
   ```cmd
   git show HEAD
   git show HEAD~1
   ```

3. **ファイルの履歴**
   ```cmd
   git log main.py
   git log --patch main.py
   ```

### C. 差分の確認

**目標**: 様々な差分表示を理解する

1. **config.json を編集**
   - `"version": "1.1.0"` に変更
   - `"debug": false` に変更

2. **様々な差分表示**
   ```cmd
   git diff
   git diff --word-diff
   git diff --stat
   ```

3. **ステージング後の差分**
   ```cmd
   git add config.json
   git diff --staged
   git diff HEAD
   ```

4. **コミット**
   ```cmd
   git commit -m "Update config: version 1.1.0, disable debug"
   ```

---

## Level 2: ブランチ操作

### D. ブランチの作成と切り替え

**目標**: ブランチを使った並行開発を理解する

1. **現在のブランチ確認**
   ```cmd
   git branch
   git branch -v
   ```

2. **新しいブランチを作成**
   ```cmd
   git branch feature-auth
   git branch
   ```

3. **ブランチを切り替え**
   ```cmd
   git switch feature-auth
   git branch
   ```

4. **または作成と切り替えを同時に**
   ```cmd
   git switch -c feature-reports
   git branch
   ```

### E. 並行開発の実践

**目標**: 複数ブランチでの並行開発を体験する

1. **feature-auth ブランチで認証機能を実装**
   ```cmd
   git switch feature-auth
   ```
   
   main.py の `user_authentication()` 関数を実装：
   ```python
   def user_authentication():
       """ユーザー認証機能"""
       print("\n🔐 ユーザー認証")
       username = input("ユーザー名: ")
       password = input("パスワード: ")
       
       # 簡単な認証（デモ用）
       if username == "admin" and password == "password":
           print("✅ 認証成功")
           return True
       else:
           print("❌ 認証失敗")
           return False
   ```

2. **認証機能をコミット**
   ```cmd
   git add main.py
   git commit -m "Implement basic user authentication"
   ```

3. **feature-reports ブランチでレポート機能を実装**
   ```cmd
   git switch feature-reports
   ```
   
   main.py の `report_generation()` 関数を実装：
   ```python
   def report_generation():
       """レポート生成機能"""
       print("\n📊 レポート生成")
       print("=" * 30)
       
       # サンプルデータ
       data = {
           "総ユーザー数": 150,
           "今月の新規登録": 25,
           "アクティブユーザー": 120
       }
       
       for key, value in data.items():
           print(f"{key}: {value}")
   ```

4. **レポート機能をコミット**
   ```cmd
   git add main.py
   git commit -m "Implement report generation feature"
   ```

5. **ブランチ間の違いを確認**
   ```cmd
   git log --oneline --graph --all
   git diff feature-auth feature-reports
   ```

### F. ブランチのマージ

**目標**: 開発したブランチをmainにマージする

1. **mainブランチに戻る**
   ```cmd
   git switch main
   ```

2. **feature-auth をマージ**
   ```cmd
   git merge feature-auth
   git log --oneline --graph
   ```

3. **feature-reports をマージ**
   ```cmd
   git merge feature-reports
   ```
   
   ⚠️ **コンフリクトが発生します！** → [コンフリクト解決](#h-コンフリクトの解決)へ

---

## Level 3: 応用操作

### G. リベースの実践

**目標**: リベースによる履歴の整理を学ぶ

1. **新しいブランチを作成**
   ```cmd
   git switch -c feature-settings
   ```

2. **設定機能を段階的に実装**
   
   **第1段階**: 基本設定表示
   ```python
   def settings_management():
       """設定管理機能"""
       print("\n⚙️ 設定管理")
       print("現在の設定:")
       # 基本的な設定表示
       pass
   ```
   ```cmd
   git add main.py
   git commit -m "Add basic settings display"
   ```

   **第2段階**: 設定読み込み
   ```python
   def settings_management():
       """設定管理機能"""
       import json
       print("\n⚙️ 設定管理")
       
       try:
           with open('config.json', 'r', encoding='utf-8') as f:
               config = json.load(f)
           print("設定ファイルを読み込みました")
           print(f"アプリ名: {config['application']['name']}")
       except FileNotFoundError:
           print("設定ファイルが見つかりません")
   ```
   ```cmd
   git add main.py
   git commit -m "Add config file reading"
   ```

   **第3段階**: 機能統合
   main.py の `show_features()` に設定管理を追加し、`main()` で呼び出し
   ```cmd
   git add main.py
   git commit -m "Integrate settings into main menu"
   ```

3. **mainブランチを更新（他の開発者の作業をシミュレート）**
   ```cmd
   git switch main
   echo "# 変更履歴\n\n## v1.1.0\n- 認証機能追加\n- レポート機能追加" > CHANGELOG.md
   git add CHANGELOG.md
   git commit -m "Add changelog file"
   ```

4. **リベースで履歴を整理**
   ```cmd
   git switch feature-settings
   git rebase main
   ```

5. **インタラクティブリベースで履歴をクリーンアップ**
   ```cmd
   git rebase -i HEAD~3
   ```
   
   エディタで以下のように変更：
   ```
   pick abc123 Add basic settings display
   squash def456 Add config file reading
   squash ghi789 Integrate settings into main menu
   ```

6. **mainにマージ**
   ```cmd
   git switch main
   git merge feature-settings
   ```

### H. コンフリクトの解決

**目標**: マージコンフリクトの解決方法を学ぶ

コンフリクトが発生した場合：

1. **コンフリクトファイルを確認**
   ```cmd
   git status
   ```

2. **main.py を開いてコンフリクトマーカーを探す**
   ```python
   <<<<<<< HEAD
   # 現在のブランチの内容
   =======
   # マージしようとしているブランチの内容
   >>>>>>> feature-reports
   ```

3. **コンフリクトを手動で解決**
   - 両方の機能を統合
   - コンフリクトマーカーを削除

4. **解決後にコミット**
   ```cmd
   git add main.py
   git commit
   ```

### I. 取り消し操作

**目標**: 様々な取り消し操作を理解する

1. **直前のコミットを修正（ローカルのみ）**
   ```cmd
   git reset --soft HEAD~1
   # ファイルを修正
   git add .
   git commit -m "修正されたコミットメッセージ"
   ```

2. **特定のコミットをrevert**
   ```cmd
   git log --oneline
   git revert <commit-hash>
   ```

3. **ファイルの変更を取り消し**
   ```cmd
   # ファイルを編集してから
   git restore main.py
   ```

---

## Level 4: 高度な操作

### J. Cherry-pick

**目標**: 特定のコミットのみを他のブランチに適用する

1. **新しいブランチを作成**
   ```cmd
   git switch -c hotfix-security
   ```

2. **セキュリティ修正を実装**
   config.json でデバッグモードを無効化
   ```cmd
   git add config.json
   git commit -m "Security: Disable debug mode in production"
   ```

3. **mainブランチに特定のコミットのみ適用**
   ```cmd
   git switch main
   git cherry-pick hotfix-security
   ```

### K. Stash

**目標**: 作業の一時保存と復元を学ぶ

1. **作業中の変更を作る**
   main.py を編集（コミットしない）

2. **緊急作業のため変更を退避**
   ```cmd
   git stash push -m "作業中の新機能"
   ```

3. **緊急作業**
   ```cmd
   git switch -c urgent-fix
   # 緊急修正...
   git switch main
   ```

4. **元の作業を復元**
   ```cmd
   git stash list
   git stash pop
   ```

### L. Reflog

**目標**: 操作履歴から失った変更を復旧する

1. **危険な操作をシミュレート**
   ```cmd
   git reset --hard HEAD~2  # 注意：コミットが失われる
   ```

2. **reflogで操作履歴を確認**
   ```cmd
   git reflog
   ```

3. **失ったコミットを復旧**
   ```cmd
   git reset --hard HEAD@{1}  # reflogの番号を指定
   ```

## 🎉 練習完了！

すべてのレベルを完了したら、以下のコマンドで最終状態を確認：

```cmd
git log --oneline --graph --all
git branch -v
git status
```

おめでとうございます！Gitの主要機能をマスターしました！

## 🧹 後片付け

練習が終わったら、練習用ディレクトリを削除：

```cmd
cd ..
rmdir /s /q temp-repo
```