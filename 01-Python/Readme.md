# Python 基礎学習

## Pythonとは？

**Python**は、1991年にGuido van Rossumによって開発されたプログラミング言語です。

### Pythonの特徴

**初心者に優しい**
- 読みやすい文法（英語に近い）
- インデント（字下げ）で構造を表現
- 豊富なライブラリ（追加機能）

**多様な用途**
- **Web開発**: Django, Flask
- **データ分析**: pandas, numpy
- **AI・機械学習**: TensorFlow, PyTorch
- **自動化**: ファイル操作、Webスクレイピング
- **ゲーム開発**: Pygame
- **デスクトップアプリ**: tkinter, PyQt

### Pythonのバージョン

現在は**Python 3**が主流です（Python 2は2020年にサポート終了）

## インストール手順

### Windowsの場合

1. **Python公式サイトにアクセス**
   - [python.org](https://www.python.org/downloads/)にアクセス

2. **最新版をダウンロード**
   - "Download Python 3.x.x"をクリック
   - 最新版（2024年現在は3.12.x）を選択

3. **インストーラーを実行**
   - ダウンロードしたファイルをダブルクリック
   - **重要**: "Add Python to PATH"にチェックを入れる
   - "Install Now"をクリック

4. **インストール完了**
   - "Close"をクリック

### macOSの場合

1. **Homebrewを使用（推奨）**
   ```bash
   # Homebrewのインストール（未インストールの場合）
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   
   # Pythonのインストール
   brew install python
   ```

2. **公式インストーラーを使用**
   - [python.org](https://www.python.org/downloads/)からダウンロード
   - .pkgファイルを実行

### Linuxの場合

多くのディストリビューションにはPythonが標準でインストールされています。

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install python3 python3-pip

# CentOS/RHEL
sudo yum install python3 python3-pip
```

## インストール確認

### バージョン確認

コマンドプロンプト（Windows）またはターミナル（Mac/Linux）で以下を実行：

```bash
python --version
# または
python3 --version
```

**期待される出力例**:
```
Python 3.12.0
```

### 対話型シェルの起動

```bash
python
# または
python3
```

**起動すると以下のようになります**:
```
Python 3.12.0 (main, Oct 2 2023, 13:34:43) 
[GCC 9.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>>
```

**終了するには**:
```python
>>> exit()
# または Ctrl+D (Mac/Linux), Ctrl+Z (Windows)
```

## 最初のプログラム

### Hello World

対話型シェルで以下を入力してみてください：

```python
>>> print("Hello, World!")
```

**出力**:
```
Hello, World!
```

### ファイルに保存して実行

1. **ファイルを作成**
   - エディタで`hello.py`というファイルを作成
   - 以下の内容を入力：

```python
print("Hello, World!")
print("Pythonを始めました！")
```

2. **実行**
   ```bash
   python hello.py
   # または
   python3 hello.py
   ```

## 学習の進め方

このディレクトリには以下のトピック別ファイルがあります：

- [01-変数とデータ型](./01-変数とデータ型.md)
- [02-条件分岐](./02-条件分岐.md)
- [03-繰り返し処理](./03-繰り返し処理.md)
- [04-関数](./04-関数.md)
- [05-リストと辞書](./05-リストと辞書.md)
- [06-ファイル操作](./06-ファイル操作.md)

**順番に学習していきましょう！**

## 困った時の対処法

### よくある問題

**"python"コマンドが見つからない**
- Windows: PATHの設定を確認
- Mac/Linux: `python3`を使用

**インデントエラー**
- スペースとタブを混在させない
- 4つのスペースを使用（推奨）

**モジュールが見つからない**
- `pip install モジュール名`でインストール

### 参考資料

- [Python公式ドキュメント](https://docs.python.org/ja/)
- [Python公式チュートリアル](https://docs.python.org/ja/3/tutorial/)

**準備ができたら、次のトピックに進みましょう！**
