# Go 基礎学習

## Goとは？

**Go**（Golang）は、2009年にGoogleによって開発されたプログラミング言語です。

### Goの特徴

**シンプルで効率的**
- 読みやすい文法（C言語ライク）
- 高速なコンパイル
- 豊富な標準ライブラリ
- ガベージコレクション

**並行処理が得意**
- goroutine（軽量スレッド）
- channel（通信機能）
- 並行処理が簡単に書ける

**多様な用途**
- **Webサービス**: マイクロサービス、API
- **システムツール**: CLIアプリケーション
- **クラウドサービス**: Docker、Kubernetes
- **ネットワークアプリ**: サーバー、プロキシ
- **DevOpsツール**: CI/CD、監視ツール

### Goのバージョン

現在は**Go 1.21**以降が主流です（2024年現在）

## インストール手順

### Windowsの場合

1. **Go公式サイトにアクセス**
   - [golang.org/dl](https://golang.org/dl/)にアクセス

2. **Windows版をダウンロード**
   - "Windows"セクションから最新版をダウンロード
   - 例：`go1.21.5.windows-amd64.msi`

3. **インストーラーを実行**
   - ダウンロードしたファイルをダブルクリック
   - デフォルト設定でインストール

4. **環境変数の確認**
   - インストール後、自動的にPATHが設定されます

### macOSの場合

1. **Homebrewを使用（推奨）**
   ```bash
   # Homebrewのインストール（未インストールの場合）
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   
   # Goのインストール
   brew install go
   ```

2. **公式インストーラーを使用**
   - [golang.org/dl](https://golang.org/dl/)からダウンロード
   - .pkgファイルを実行

### Linuxの場合

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install golang-go

# CentOS/RHEL
sudo yum install golang

# または公式バイナリを使用
wget https://golang.org/dl/go1.21.5.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.21.5.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc
```

## インストール確認

### バージョン確認

コマンドプロンプト（Windows）またはターミナル（Mac/Linux）で以下を実行：

```bash
go version
```

**期待される出力例**:
```
go version go1.21.5 windows/amd64
```

### 環境変数の確認

```bash
# Goのインストール場所
go env GOROOT

# Goのワークスペース
go env GOPATH

# Goのモジュールモード
go env GOMOD
```

## Goのワークスペース

### 基本的なディレクトリ構造

```
$HOME/go/
├── bin/          # 実行ファイル
├── pkg/          # パッケージオブジェクト
└── src/          # ソースコード（Go 1.11以降は任意）
```

### Go Modules（推奨）

Go 1.11以降では、Go Modulesを使用します：

```bash
# 新しいプロジェクトを作成
mkdir myproject
cd myproject

# Go Modulesを初期化
go mod init myproject

# 依存関係を管理
go mod tidy
```

## 最初のプログラム

### Hello World

1. **ファイルを作成**
   - `hello.go`というファイルを作成
   - 以下の内容を入力：

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

2. **実行**
   ```bash
   go run hello.go
   ```

**実行結果**:
```
Hello, World!
```

### プログラムの構造

```go
package main        // パッケージ宣言

import "fmt"        // インポート

func main() {       // メイン関数
    // 処理
}
```

## 学習の進め方

このディレクトリには以下のトピック別ファイルがあります：

- [01-変数とデータ型](./01-変数とデータ型.md)
- [02-制御構造](./02-制御構造.md)
- [03-関数](./03-関数.md)
- [04-構造体とメソッド](./04-構造体とメソッド.md)
- [05-スライスとマップ](./05-スライスとマップ.md)
- [06-並行処理](./06-並行処理.md)

**順番に学習していきましょう！**

## Goの特徴的な機能

### 1. 並行処理（goroutine）

```go
package main

import (
    "fmt"
    "time"
)

func say(s string) {
    for i := 0; i < 5; i++ {
        time.Sleep(100 * time.Millisecond)
        fmt.Println(s)
    }
}

func main() {
    go say("world")  // goroutineで実行
    say("hello")
}
```

### 2. インターフェース

```go
package main

import "fmt"

type Animal interface {
    Speak() string
}

type Dog struct{}

func (d Dog) Speak() string {
    return "Woof!"
}

type Cat struct{}

func (c Cat) Speak() string {
    return "Meow!"
}

func main() {
    animals := []Animal{Dog{}, Cat{}}
    for _, animal := range animals {
        fmt.Println(animal.Speak())
    }
}
```

### 3. エラーハンドリング

```go
package main

import (
    "fmt"
    "os"
)

func main() {
    file, err := os.Open("file.txt")
    if err != nil {
        fmt.Println("エラー:", err)
        return
    }
    defer file.Close()
    fmt.Println("ファイルを開きました")
}
```

## 困った時の対処法

### よくある問題

**"go"コマンドが見つからない**
- PATHの設定を確認
- インストールが完了しているか確認

**モジュールエラー**
- `go mod init`でモジュールを初期化
- `go mod tidy`で依存関係を整理

**コンパイルエラー**
- 文法エラーを確認
- インポートパスを確認

### 参考資料

- [Go公式ドキュメント](https://golang.org/doc/)
- [Go公式チュートリアル](https://tour.golang.org/)
- [Go by Example](https://gobyexample.com/)

## Goの開発環境

### 推奨エディタ

**GoLand（JetBrains）**
- Go専用のIDE
- 豊富な機能とデバッグ機能

**VSCode**
- Go拡張機能をインストール
- 無料で高機能

**Vim/Emacs**
- Goプラグインをインストール
- 軽量で高速

### 便利なツール

```bash
# コードのフォーマット
go fmt

# コードの静的解析
go vet

# テストの実行
go test

# ベンチマークの実行
go test -bench=.

# 依存関係の整理
go mod tidy
```

**準備ができたら、次のトピックに進みましょう！**
