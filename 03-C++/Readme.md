# C++ 基礎学習

## C++とは？

**C++**は、1979年にBjarne Stroustrupによって開発されたプログラミング言語です。C言語を拡張してオブジェクト指向プログラミングを追加した言語です。

### C++の特徴

**高性能**
- コンパイル言語（高速実行）
- メモリ管理の制御
- ハードウェアに近い操作
- 効率的なコード生成

**多様なパラダイム**
- 手続き型プログラミング
- オブジェクト指向プログラミング
- ジェネリックプログラミング（テンプレート）
- 関数型プログラミング

**多様な用途**
- **システムプログラミング**: OS、ドライバー
- **ゲーム開発**: Unreal Engine、Unity
- **組み込みシステム**: IoT、マイコン
- **金融システム**: 高速取引、数値計算
- **デスクトップアプリ**: Qt、MFC

### C++のバージョン

現在は**C++17**、**C++20**が主流です（2024年現在）

## インストール手順

### Windowsの場合

1. **Visual Studio Community（推奨）**
   - [Visual Studio公式サイト](https://visualstudio.microsoft.com/ja/)にアクセス
   - "Visual Studio Community"をダウンロード
   - インストーラーで"C++によるデスクトップ開発"を選択

2. **MinGW-w64**
   - [MSYS2公式サイト](https://www.msys2.org/)からダウンロード
   - インストール後、パッケージマネージャーでgccをインストール

3. **Clang**
   - [LLVM公式サイト](https://llvm.org/)からダウンロード
   - またはChocolateyでインストール

### macOSの場合

1. **Xcode Command Line Tools**
   ```bash
   xcode-select --install
   ```

2. **Homebrewを使用**
   ```bash
   # Homebrewのインストール（未インストールの場合）
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   
   # GCCのインストール
   brew install gcc
   
   # Clangは標準でインストール済み
   ```

### Linuxの場合

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install build-essential

# CentOS/RHEL
sudo yum groupinstall "Development Tools"

# または個別にインストール
sudo apt install g++ cmake make
```

## インストール確認

### バージョン確認

コマンドプロンプト（Windows）またはターミナル（Mac/Linux）で以下を実行：

```bash
# GCCの場合
g++ --version

# Clangの場合
clang++ --version
```

**期待される出力例**:
```
g++ (Ubuntu 11.4.0-1ubuntu1~22.04) 11.4.0
Copyright (C) 2021 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.
```

### コンパイラの確認

```bash
# どのコンパイラが使用可能か確認
which g++
which clang++

# コンパイラの詳細情報
g++ -v
```

## 最初のプログラム

### Hello World

1. **ファイルを作成**
   - `hello.cpp`というファイルを作成
   - 以下の内容を入力：

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

2. **コンパイルと実行**
   ```bash
   # コンパイル
   g++ hello.cpp -o hello
   
   # 実行
   ./hello  # Linux/Mac
   hello.exe  # Windows
   ```

**実行結果**:
```
Hello, World!
```

### プログラムの構造

```cpp
#include <iostream>    // ヘッダーファイルのインクルード

int main() {           // メイン関数
    // 処理
    return 0;          // 戻り値
}
```

## 学習の進め方

このディレクトリには以下のトピック別ファイルがあります：

- [01-変数とデータ型](./01-変数とデータ型.md)
- [02-制御構造](./02-制御構造.md)
- [03-関数](./03-関数.md)
- [04-配列とポインタ](./04-配列とポインタ.md)
- [05-クラスとオブジェクト](./05-クラスとオブジェクト.md)
- [06-テンプレートとSTL](./06-テンプレートとSTL.md)

**順番に学習していきましょう！**

## C++の特徴的な機能

### 1. オブジェクト指向プログラミング

```cpp
#include <iostream>
#include <string>

class Animal {
private:
    std::string name;
    
public:
    Animal(const std::string& n) : name(n) {}
    
    virtual void speak() const {
        std::cout << "Some sound" << std::endl;
    }
    
    std::string getName() const {
        return name;
    }
};

class Dog : public Animal {
public:
    Dog(const std::string& n) : Animal(n) {}
    
    void speak() const override {
        std::cout << "Woof!" << std::endl;
    }
};

int main() {
    Dog dog("Buddy");
    dog.speak();  // Woof!
    return 0;
}
```

### 2. テンプレート

```cpp
#include <iostream>

template<typename T>
T add(T a, T b) {
    return a + b;
}

template<typename T>
class Container {
private:
    T data;
    
public:
    Container(T value) : data(value) {}
    
    T getValue() const {
        return data;
    }
};

int main() {
    std::cout << add(5, 3) << std::endl;        // 8
    std::cout << add(3.14, 2.86) << std::endl;  // 6.0
    
    Container<int> intContainer(42);
    Container<std::string> strContainer("Hello");
    
    std::cout << intContainer.getValue() << std::endl;  // 42
    std::cout << strContainer.getValue() << std::endl;  // Hello
    
    return 0;
}
```

### 3. スマートポインタ

```cpp
#include <iostream>
#include <memory>

class Resource {
public:
    Resource() {
        std::cout << "Resource created" << std::endl;
    }
    
    ~Resource() {
        std::cout << "Resource destroyed" << std::endl;
    }
    
    void use() {
        std::cout << "Resource used" << std::endl;
    }
};

int main() {
    // unique_ptr（所有権は1つ）
    std::unique_ptr<Resource> ptr1 = std::make_unique<Resource>();
    ptr1->use();
    
    // shared_ptr（複数の所有者）
    std::shared_ptr<Resource> ptr2 = std::make_shared<Resource>();
    std::shared_ptr<Resource> ptr3 = ptr2;  // 共有
    ptr2->use();
    ptr3->use();
    
    return 0;
}
```

### 4. STL（Standard Template Library）

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <string>

int main() {
    // ベクター
    std::vector<int> numbers = {3, 1, 4, 1, 5, 9, 2, 6};
    
    // ソート
    std::sort(numbers.begin(), numbers.end());
    
    // 表示
    for (int num : numbers) {
        std::cout << num << " ";
    }
    std::cout << std::endl;
    
    // 文字列
    std::string text = "Hello, C++!";
    std::cout << "Length: " << text.length() << std::endl;
    std::cout << "Substring: " << text.substr(0, 5) << std::endl;
    
    return 0;
}
```

## 困った時の対処法

### よくある問題

**"g++"コマンドが見つからない**
- PATHの設定を確認
- コンパイラがインストールされているか確認

**コンパイルエラー**
- 文法エラーを確認
- ヘッダーファイルのインクルードを確認
- リンクエラーの場合はライブラリを確認

**実行時エラー**
- メモリリークの確認
- ポインタの使用を確認
- 配列の境界を確認

### 参考資料

- [C++公式ドキュメント](https://isocpp.org/)
- [cppreference.com](https://en.cppreference.com/)
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/)

## C++の開発環境

### 推奨エディタ

**Visual Studio**
- Microsoftの統合開発環境
- 強力なデバッグ機能
- IntelliSense（コード補完）

**CLion（JetBrains）**
- C++専用のIDE
- 豊富な機能とデバッグ機能

**VSCode**
- C++拡張機能をインストール
- 無料で高機能

**Qt Creator**
- Qtアプリケーション開発に特化
- クロスプラットフォーム

### 便利なツール

```bash
# コードのフォーマット
clang-format -i source.cpp

# 静的解析
clang-tidy source.cpp

# メモリリーク検出（Valgrind）
valgrind --leak-check=full ./program

# プロファイリング（gprof）
g++ -pg source.cpp -o program
./program
gprof program
```

### ビルドシステム

**Make**
```makefile
CXX = g++
CXXFLAGS = -std=c++17 -Wall -Wextra

program: main.cpp
	$(CXX) $(CXXFLAGS) -o program main.cpp

clean:
	rm -f program
```

**CMake**
```cmake
cmake_minimum_required(VERSION 3.10)
project(MyProject)

set(CMAKE_CXX_STANDARD 17)

add_executable(program main.cpp)
```

## C++の標準規格

### 主要なバージョン

- **C++98/C++03**: 最初の標準規格
- **C++11**: モダンC++の始まり
- **C++14**: 小さな改善
- **C++17**: 重要な機能追加
- **C++20**: 最新の標準規格

### コンパイル時の標準指定

```bash
# C++11
g++ -std=c++11 source.cpp

# C++14
g++ -std=c++14 source.cpp

# C++17
g++ -std=c++17 source.cpp

# C++20
g++ -std=c++20 source.cpp
```

**準備ができたら、次のトピックに進みましょう！** 