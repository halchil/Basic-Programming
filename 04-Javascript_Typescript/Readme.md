# JavaScript & TypeScript 基礎学習

## JavaScriptとは？

**JavaScript**は、1995年にBrendan Eichによって開発されたプログラミング言語です。Webブラウザで動作する動的型付け言語です。

### JavaScriptの特徴

**Web開発の標準**
- ブラウザで直接実行
- HTML/CSSと連携
- 動的型付け
- 関数型プログラミング

**多様な実行環境**
- **ブラウザ**: フロントエンド開発
- **Node.js**: サーバーサイド開発
- **React Native**: モバイルアプリ開発
- **Electron**: デスクトップアプリ開発

**多様な用途**
- **フロントエンド**: React、Vue、Angular
- **バックエンド**: Node.js、Express
- **モバイル**: React Native、Ionic
- **デスクトップ**: Electron、NW.js

## TypeScriptとは？

**TypeScript**は、2012年にMicrosoftによって開発されたJavaScriptのスーパーセットです。静的型付けを追加した言語です。

### TypeScriptの特徴

**型安全性**
- 静的型チェック
- コンパイル時エラー検出
- より安全なコード

**JavaScriptとの互換性**
- JavaScriptの全機能をサポート
- 段階的な移行が可能
- 既存のライブラリが使用可能

## インストール手順

### Node.jsのインストール

Node.jsをインストールすると、npm（Node Package Manager）も一緒にインストールされます。

#### Windowsの場合

1. **Node.js公式サイトにアクセス**
   - [nodejs.org](https://nodejs.org/)にアクセス

2. **LTS版をダウンロード**
   - "LTS"（Long Term Support）版を選択
   - 例：`node-v18.17.0-x64.msi`

3. **インストーラーを実行**
   - ダウンロードしたファイルをダブルクリック
   - デフォルト設定でインストール

#### macOSの場合

1. **Homebrewを使用（推奨）**
   ```bash
   # Homebrewのインストール（未インストールの場合）
   /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
   
   # Node.jsのインストール
   brew install node
   ```

2. **公式インストーラーを使用**
   - [nodejs.org](https://nodejs.org/)からダウンロード
   - .pkgファイルを実行

#### Linuxの場合

```bash
# Ubuntu/Debian
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# CentOS/RHEL
curl -fsSL https://rpm.nodesource.com/setup_lts.x | sudo bash -
sudo yum install -y nodejs
```

### TypeScriptのインストール

Node.jsをインストール後、TypeScriptをグローバルにインストール：

```bash
npm install -g typescript
```

## インストール確認

### バージョン確認

コマンドプロンプト（Windows）またはターミナル（Mac/Linux）で以下を実行：

```bash
# Node.jsのバージョン
node --version

# npmのバージョン
npm --version

# TypeScriptのバージョン
tsc --version
```

**期待される出力例**:
```
v18.17.0
9.6.7
Version 5.1.6
```

### 実行環境の確認

```bash
# Node.jsの実行
node
> console.log("Hello, Node.js!")
Hello, Node.js!
> .exit

# TypeScriptのコンパイル
echo 'console.log("Hello, TypeScript!");' > hello.ts
tsc hello.ts
node hello.js
```

## 最初のプログラム

### JavaScript（ブラウザ）

1. **HTMLファイルを作成**
   - `index.html`というファイルを作成
   - 以下の内容を入力：

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Hello World</title>
</head>
<body>
    <h1>JavaScript Hello World</h1>
    <script>
        console.log("Hello, World!");
        alert("Hello, World!");
    </script>
</body>
</html>
```

2. **ブラウザで実行**
   - ファイルをダブルクリックしてブラウザで開く
   - F12キーで開発者ツールを開き、コンソールを確認

### JavaScript（Node.js）

1. **ファイルを作成**
   - `hello.js`というファイルを作成
   - 以下の内容を入力：

```javascript
console.log("Hello, World!");
```

2. **実行**
   ```bash
   node hello.js
   ```

### TypeScript

1. **ファイルを作成**
   - `hello.ts`というファイルを作成
   - 以下の内容を入力：

```typescript
function greet(name: string): string {
    return `Hello, ${name}!`;
}

console.log(greet("World"));
```

2. **コンパイルと実行**
   ```bash
   # コンパイル
   tsc hello.ts
   
   # 実行
   node hello.js
   ```

## 学習の進め方

このディレクトリには以下のトピック別ファイルがあります：

### JavaScript
- [01-変数とデータ型](./01-変数とデータ型.md)
- [02-制御構造](./02-制御構造.md)
- [03-関数](./03-関数.md)
- [04-配列とオブジェクト](./04-配列とオブジェクト.md)
- [05-DOM操作](./05-DOM操作.md)
- [06-非同期処理](./06-非同期処理.md)

### TypeScript
- [07-TypeScript基礎](./07-TypeScript基礎.md)
- [08-型システム](./08-型システム.md)
- [09-インターフェースとクラス](./09-インターフェースとクラス.md)

**順番に学習していきましょう！**

## JavaScriptの特徴的な機能

### 1. 関数型プログラミング

```javascript
// 高階関数
const numbers = [1, 2, 3, 4, 5];

// map（変換）
const doubled = numbers.map(x => x * 2);
console.log(doubled); // [2, 4, 6, 8, 10]

// filter（フィルタリング）
const evenNumbers = numbers.filter(x => x % 2 === 0);
console.log(evenNumbers); // [2, 4]

// reduce（集約）
const sum = numbers.reduce((acc, x) => acc + x, 0);
console.log(sum); // 15

// アロー関数
const add = (a, b) => a + b;
console.log(add(5, 3)); // 8
```

### 2. オブジェクト指向プログラミング

```javascript
// クラス（ES6）
class Animal {
    constructor(name) {
        this.name = name;
    }
    
    speak() {
        console.log(`${this.name} makes a sound`);
    }
}

class Dog extends Animal {
    speak() {
        console.log(`${this.name} barks`);
    }
}

const dog = new Dog("Buddy");
dog.speak(); // Buddy barks

// プロトタイプベース
function Person(name) {
    this.name = name;
}

Person.prototype.greet = function() {
    console.log(`Hello, I'm ${this.name}`);
};

const person = new Person("Alice");
person.greet(); // Hello, I'm Alice
```

### 3. 非同期処理

```javascript
// Promise
function fetchData() {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            resolve("Data fetched successfully");
        }, 1000);
    });
}

fetchData()
    .then(data => console.log(data))
    .catch(error => console.error(error));

// async/await
async function getData() {
    try {
        const data = await fetchData();
        console.log(data);
    } catch (error) {
        console.error(error);
    }
}

getData();
```

### 4. モジュールシステム

```javascript
// ES6 Modules
// math.js
export function add(a, b) {
    return a + b;
}

export function subtract(a, b) {
    return a - b;
}

// main.js
import { add, subtract } from './math.js';

console.log(add(5, 3)); // 8
console.log(subtract(5, 3)); // 2
```

## TypeScriptの特徴的な機能

### 1. 静的型付け

```typescript
// 基本型
let name: string = "John";
let age: number = 25;
let isStudent: boolean = true;

// 配列
let numbers: number[] = [1, 2, 3, 4, 5];
let names: Array<string> = ["Alice", "Bob", "Charlie"];

// オブジェクト
interface Person {
    name: string;
    age: number;
    email?: string; // オプショナル
}

const person: Person = {
    name: "John",
    age: 25
};

// 関数
function greet(name: string): string {
    return `Hello, ${name}!`;
}

const greeting: string = greet("World");
```

### 2. インターフェース

```typescript
interface Animal {
    name: string;
    speak(): void;
}

interface Dog extends Animal {
    breed: string;
}

class Labrador implements Dog {
    constructor(public name: string, public breed: string) {}
    
    speak(): void {
        console.log("Woof!");
    }
}

const dog: Dog = new Labrador("Buddy", "Labrador");
dog.speak(); // Woof!
```

### 3. ジェネリクス

```typescript
// ジェネリック関数
function identity<T>(arg: T): T {
    return arg;
}

const num = identity<number>(42);
const str = identity<string>("Hello");

// ジェネリッククラス
class Container<T> {
    private value: T;
    
    constructor(value: T) {
        this.value = value;
    }
    
    getValue(): T {
        return this.value;
    }
}

const numberContainer = new Container<number>(42);
const stringContainer = new Container<string>("Hello");
```

## 困った時の対処法

### よくある問題

**"node"コマンドが見つからない**
- PATHの設定を確認
- Node.jsがインストールされているか確認

**"tsc"コマンドが見つからない**
- TypeScriptがグローバルにインストールされているか確認
- `npm install -g typescript`を実行

**モジュールエラー**
- `package.json`が存在するか確認
- `npm install`で依存関係をインストール

**型エラー**
- TypeScriptの型定義を確認
- `@types/`パッケージをインストール

### 参考資料

- [JavaScript公式ドキュメント](https://developer.mozilla.org/ja/docs/Web/JavaScript)
- [TypeScript公式ドキュメント](https://www.typescriptlang.org/docs/)
- [Node.js公式ドキュメント](https://nodejs.org/docs/)

## 開発環境

### 推奨エディタ

**VSCode**
- JavaScript/TypeScriptに最適
- 豊富な拡張機能
- 無料で高機能

**WebStorm（JetBrains）**
- JavaScript/TypeScript専用IDE
- 強力な機能とデバッグ機能

**Sublime Text**
- 軽量で高速
- プラグインで機能拡張

### 便利なツール

```bash
# プロジェクトの初期化
npm init

# 依存関係のインストール
npm install package-name

# 開発用依存関係のインストール
npm install --save-dev package-name

# スクリプトの実行
npm run script-name

# TypeScriptの監視モード
tsc --watch

# ESLint（コード品質チェック）
npm install -g eslint
eslint file.js
```

### プロジェクト構造

```
my-project/
├── src/
│   ├── index.ts
│   └── components/
├── dist/
├── node_modules/
├── package.json
├── tsconfig.json
└── README.md
```

### package.jsonの例

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "description": "My JavaScript/TypeScript project",
  "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js",
    "dev": "tsc --watch",
    "test": "jest"
  },
  "dependencies": {
    "express": "^4.18.2"
  },
  "devDependencies": {
    "typescript": "^5.1.6",
    "@types/node": "^20.4.5"
  }
}
```

**準備ができたら、次のトピックに進みましょう！** 