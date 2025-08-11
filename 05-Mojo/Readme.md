# Mojo 基礎学習

## Mojoとは？

**Mojo**は、2023年にModular社によって開発された新しいプログラミング言語です。Pythonライクな文法を持ちながら、C++レベルの高性能を実現する言語です。

### Mojoの特徴

**Pythonライクな文法**
- Pythonに似た読みやすい文法
- 既存のPythonライブラリとの互換性
- 学習コストが低い

**高性能**
- C++レベルの実行速度
- コンパイル言語
- メモリ効率が良い
- 並列処理が得意

**AI・機械学習に特化**
- 数値計算に最適化
- 行列演算が高速
- 機械学習フレームワークとの連携

**多様な用途**
- **AI・機械学習**: 数値計算、モデル推論
- **科学技術計算**: シミュレーション、データ分析
- **高性能計算**: 並列処理、GPU活用
- **システムプログラミング**: 低レベル操作

### Mojoのバージョン

現在は**Mojo 0.4**以降が主流です（2024年現在）

## インストール手順

### 前提条件

Mojoをインストールするには、以下のいずれかが必要です：

- **macOS**: macOS 13.3以降
- **Linux**: Ubuntu 20.04以降
- **Windows**: WSL2（Windows Subsystem for Linux）

### macOSの場合

1. **Modular公式サイトにアクセス**
   - [modular.com/mojo](https://www.modular.com/mojo)にアクセス

2. **Mojo Playgroundにアクセス**
   - 現在、Mojoは主にMojo Playgroundで利用可能
   - ブラウザベースの開発環境

3. **ローカルインストール（開発版）**
   ```bash
   # Homebrewを使用
   brew install modular
   
   # または公式インストーラーを使用
   curl -s https://get.modular.com | sh -
   ```

### Linuxの場合

```bash
# 公式インストーラーを使用
curl -s https://get.modular.com | sh -

# 環境変数の設定
echo 'export MODULAR_HOME="$HOME/.modular"' >> ~/.bashrc
echo 'export PATH="$MODULAR_HOME/pkg/packages.modular.com_mojo/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Windowsの場合

1. **WSL2をインストール**
   ```powershell
   wsl --install
   ```

2. **Ubuntuをインストール**
   - Microsoft StoreからUbuntuをインストール

3. **WSL2でMojoをインストール**
   ```bash
   # WSL2のUbuntuで実行
   curl -s https://get.modular.com | sh -
   ```

## インストール確認

### バージョン確認

ターミナルで以下を実行：

```bash
mojo --version
```

**期待される出力例**:
```
mojo 0.4.0
```

### Mojo Playgroundの確認

1. **ブラウザでアクセス**
   - [playground.modular.com](https://playground.modular.com/)にアクセス

2. **アカウント作成**
   - 無料アカウントを作成

3. **最初のプログラムを実行**
   ```mojo
   print("Hello, Mojo!")
   ```

## 最初のプログラム

### Hello World

1. **ファイルを作成**
   - `hello.🔥`というファイルを作成（Mojoの拡張子は🔥）
   - 以下の内容を入力：

```mojo
fn main():
    print("Hello, World!")
```

2. **実行**
   ```bash
   mojo hello.🔥
   ```

**実行結果**:
```
Hello, World!
```

### プログラムの構造

```mojo
fn main():  # メイン関数
    # 処理
```

## 学習の進め方

このディレクトリには以下のトピック別ファイルがあります：

- [01-変数とデータ型](./01-変数とデータ型.md)
- [02-制御構造](./02-制御構造.md)
- [03-関数](./03-関数.md)
- [04-構造体とトレイト](./04-構造体とトレイト.md)
- [05-メモリ管理](./05-メモリ管理.md)
- [06-並列処理](./06-並列処理.md)

**順番に学習していきましょう！**

## Mojoの特徴的な機能

### 1. 型システム

```mojo
# 動的型付け（Pythonライク）
var x = 42
var y = "Hello"

# 静的型付け
let a: Int = 10
let b: String = "World"

# 型推論
let c = 3.14  # Float64型と推論される
```

### 2. 関数

```mojo
# 基本関数
fn add(a: Int, b: Int) -> Int:
    return a + b

# デフォルト引数
fn greet(name: String, greeting: String = "Hello") -> String:
    return greeting + ", " + name + "!"

# オーバーロード
fn process(x: Int) -> Int:
    return x * 2

fn process(x: String) -> String:
    return x + x

# 使用例
print(add(5, 3))  # 8
print(greet("Alice"))  # Hello, Alice!
print(process(10))  # 20
print(process("Hi"))  # HiHi
```

### 3. 構造体

```mojo
struct Point:
    var x: Float64
    var y: Float64
    
    fn __init__(inout self, x: Float64, y: Float64):
        self.x = x
        self.y = y
    
    fn distance(self, other: Point) -> Float64:
        let dx = self.x - other.x
        let dy = self.y - other.y
        return (dx * dx + dy * dy) ** 0.5

# 使用例
let p1 = Point(0.0, 0.0)
let p2 = Point(3.0, 4.0)
print(p1.distance(p2))  # 5.0
```

### 4. トレイト（インターフェース）

```mojo
trait Drawable:
    fn draw(self)

struct Circle:
    var radius: Float64
    
    fn __init__(inout self, radius: Float64):
        self.radius = radius
    
    fn draw(self):
        print("Drawing circle with radius:", self.radius)

struct Rectangle:
    var width: Float64
    var height: Float64
    
    fn __init__(inout self, width: Float64, height: Float64):
        self.width = width
        self.height = height
    
    fn draw(self):
        print("Drawing rectangle:", self.width, "x", self.height)

# 使用例
let shapes: DynamicVector[Drawable] = DynamicVector[Drawable]()
shapes.push_back(Circle(5.0))
shapes.push_back(Rectangle(10.0, 5.0))

for shape in shapes:
    shape.draw()
```

### 5. 並列処理

```mojo
from algorithm import vectorize
from memory import Buffer

fn parallel_add(a: Buffer[Float64], b: Buffer[Float64], result: Buffer[Float64]):
    @parameter
    fn add_elements(i: Int):
        result[i] = a[i] + b[i]
    
    vectorize[add_elements, 4](len(a))

# 使用例
let size = 1000
let a = Buffer[Float64](size)
let b = Buffer[Float64](size)
let result = Buffer[Float64](size)

# データを初期化
for i in range(size):
    a[i] = Float64(i)
    b[i] = Float64(i * 2)

# 並列で加算
parallel_add(a, b, result)
```

### 6. メモリ管理

```mojo
# 自動メモリ管理
fn create_buffer() -> Buffer[Int]:
    let buffer = Buffer[Int](100)
    for i in range(100):
        buffer[i] = i
    return buffer  # 自動的にメモリが管理される

# 手動メモリ管理
fn manual_memory():
    let ptr = Pointer[Int].alloc(100)
    # メモリを使用
    ptr.free()  # 明示的に解放
```

## 困った時の対処法

### よくある問題

**"mojo"コマンドが見つからない**
- PATHの設定を確認
- Mojoがインストールされているか確認
- 環境変数MODULAR_HOMEが設定されているか確認

**コンパイルエラー**
- 文法エラーを確認
- 型の不一致を確認
- インポートパスを確認

**実行時エラー**
- メモリアクセスエラーを確認
- 配列の境界を確認
- 並列処理の競合状態を確認

### 参考資料

- [Mojo公式ドキュメント](https://docs.modular.com/mojo/)
- [Mojo Playground](https://playground.modular.com/)
- [Mojo GitHub](https://github.com/modularml/mojo)

## Mojoの開発環境

### Mojo Playground（推奨）

**ブラウザベースの開発環境**
- オンラインでMojoを実行
- リアルタイムのエラー表示
- 豊富なサンプルコード
- 無料で利用可能

### ローカル開発環境

**VSCode**
- Mojo拡張機能をインストール
- シンタックスハイライト
- コード補完

**Vim/Emacs**
- Mojoプラグインをインストール
- 軽量で高速

### 便利なツール

```bash
# コードのフォーマット
mojo format file.🔥

# 型チェック
mojo check file.🔥

# 最適化レベルを指定してコンパイル
mojo -O3 file.🔥

# デバッグ情報を含めてコンパイル
mojo -g file.🔥
```

## Mojoの将来性

### 開発ロードマップ

- **2024年**: ローカル開発環境の一般公開
- **2025年**: パッケージマネージャーの導入
- **2026年**: エコシステムの拡大

### 期待される用途

- **AI・機械学習**: 高速なモデル推論
- **科学技術計算**: 数値シミュレーション
- **システムプログラミング**: 低レベル操作
- **Web開発**: 高性能なバックエンド

## MojoとPythonの比較

### 類似点

- 読みやすい文法
- 動的型付けのサポート
- 豊富な標準ライブラリ

### 相違点

| 特徴 | Python | Mojo |
|------|--------|------|
| 実行速度 | 遅い | 高速（C++レベル） |
| メモリ効率 | 低い | 高い |
| 並列処理 | 制限的 | 優れたサポート |
| 型システム | 動的 | 静的・動的両方 |
| コンパイル | インタープリタ | コンパイル |

**準備ができたら、次のトピックに進みましょう！** 