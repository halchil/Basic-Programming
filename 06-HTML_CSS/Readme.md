# HTML & CSS 基礎学習

## HTMLとは？

**HTML**（HyperText Markup Language）は、Webページの構造を定義するマークアップ言語です。1991年にTim Berners-Leeによって開発されました。

### HTMLの特徴

**Webページの骨格**
- 文書の構造を定義
- セマンティックなマークアップ
- アクセシビリティの向上
- SEO（検索エンジン最適化）に重要

**マークアップ言語**
- タグを使用して要素を定義
- 階層構造で文書を表現
- ブラウザが解釈して表示

## CSSとは？

**CSS**（Cascading Style Sheets）は、Webページのスタイル（見た目）を定義するスタイルシート言語です。1996年にW3Cによって標準化されました。

### CSSの特徴

**Webページのデザイン**
- レイアウトの制御
- 色やフォントの設定
- アニメーションの実装
- レスポンシブデザイン

**スタイルの分離**
- HTMLとCSSの分離
- 再利用可能なスタイル
- メンテナンス性の向上

## インストール手順

### 必要なもの

HTMLとCSSは特別なインストールは不要です。以下のものがあれば開発できます：

1. **テキストエディタ**
   - VSCode、Sublime Text、Atomなど

2. **Webブラウザ**
   - Chrome、Firefox、Safari、Edgeなど

3. **開発者ツール**
   - ブラウザに標準搭載

### 推奨エディタ

**VSCode**
- 無料で高機能
- HTML/CSSの拡張機能が豊富
- Live Server機能

**Sublime Text**
- 軽量で高速
- プラグインで機能拡張

**Atom**
- GitHubが開発
- 無料でオープンソース

## 最初のWebページ

### Hello World

1. **HTMLファイルを作成**
   - `index.html`というファイルを作成
   - 以下の内容を入力：

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hello World</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Hello, World!</h1>
    <p>これは私の最初のWebページです。</p>
</body>
</html>
```

2. **CSSファイルを作成**
   - `style.css`というファイルを作成
   - 以下の内容を入力：

```css
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 20px;
    background-color: #f0f0f0;
}

h1 {
    color: #333;
    text-align: center;
}

p {
    color: #666;
    line-height: 1.6;
}
```

3. **ブラウザで表示**
   - `index.html`ファイルをダブルクリック
   - またはブラウザでファイルを開く

## 学習の進め方

このディレクトリには以下のトピック別ファイルがあります：

### HTML
- [01-HTML基礎](./01-HTML基礎.md)
- [02-セマンティックHTML](./02-セマンティックHTML.md)
- [03-フォームとテーブル](./03-フォームとテーブル.md)

### CSS
- [04-CSS基礎](./04-CSS基礎.md)
- [05-レイアウト](./05-レイアウト.md)
- [06-レスポンシブデザイン](./06-レスポンシブデザイン.md)

**順番に学習していきましょう！**

## HTMLの特徴的な機能

### 1. セマンティックHTML

```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>セマンティックHTMLの例</title>
</head>
<body>
    <header>
        <h1>サイトのタイトル</h1>
        <nav>
            <ul>
                <li><a href="#home">ホーム</a></li>
                <li><a href="#about">概要</a></li>
                <li><a href="#contact">お問い合わせ</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <article>
            <h2>記事のタイトル</h2>
            <p>記事の内容...</p>
        </article>

        <aside>
            <h3>関連情報</h3>
            <p>サイドバーの内容...</p>
        </aside>
    </main>

    <footer>
        <p>&copy; 2024 サイト名</p>
    </footer>
</body>
</html>
```

### 2. フォーム

```html
<form action="/submit" method="POST">
    <fieldset>
        <legend>ユーザー情報</legend>
        
        <label for="name">名前:</label>
        <input type="text" id="name" name="name" required>
        
        <label for="email">メールアドレス:</label>
        <input type="email" id="email" name="email" required>
        
        <label for="age">年齢:</label>
        <input type="number" id="age" name="age" min="0" max="120">
        
        <label for="gender">性別:</label>
        <select id="gender" name="gender">
            <option value="">選択してください</option>
            <option value="male">男性</option>
            <option value="female">女性</option>
            <option value="other">その他</option>
        </select>
        
        <label>
            <input type="checkbox" name="newsletter">
            ニュースレターを受け取る
        </label>
        
        <button type="submit">送信</button>
    </fieldset>
</form>
```

### 3. テーブル

```html
<table>
    <thead>
        <tr>
            <th>商品名</th>
            <th>価格</th>
            <th>在庫</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>りんご</td>
            <td>150円</td>
            <td>50個</td>
        </tr>
        <tr>
            <td>バナナ</td>
            <td>100円</td>
            <td>30個</td>
        </tr>
        <tr>
            <td>オレンジ</td>
            <td>200円</td>
            <td>25個</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td colspan="2">合計</td>
            <td>105個</td>
        </tr>
    </tfoot>
</table>
```

## CSSの特徴的な機能

### 1. セレクタとプロパティ

```css
/* 要素セレクタ */
h1 {
    color: #333;
    font-size: 2em;
    text-align: center;
}

/* クラスセレクタ */
.highlight {
    background-color: yellow;
    padding: 5px;
}

/* IDセレクタ */
#header {
    background-color: #f8f9fa;
    border-bottom: 1px solid #ddd;
}

/* 子セレクタ */
nav > ul {
    list-style: none;
    padding: 0;
}

/* 疑似クラス */
a:hover {
    color: red;
    text-decoration: underline;
}

/* 疑似要素 */
p::first-letter {
    font-size: 2em;
    font-weight: bold;
}
```

### 2. レイアウト（Flexbox）

```css
.container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
}

.item {
    flex: 1;
    margin: 10px;
    padding: 20px;
    background-color: #f0f0f0;
    border-radius: 5px;
}

/* レスポンシブ */
@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }
    
    .item {
        flex: none;
        width: 100%;
    }
}
```

### 3. グリッドレイアウト

```css
.grid-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-gap: 20px;
    padding: 20px;
}

.grid-item {
    background-color: #e9ecef;
    padding: 20px;
    border-radius: 5px;
    text-align: center;
}

/* レスポンシブグリッド */
@media (max-width: 768px) {
    .grid-container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 480px) {
    .grid-container {
        grid-template-columns: 1fr;
    }
}
```

### 4. アニメーション

```css
/* キーフレームアニメーション */
@keyframes fadeIn {
    from {
        opacity: 0;
        transform: translateY(20px);
    }
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.animated {
    animation: fadeIn 1s ease-out;
}

/* ホバーエフェクト */
.button {
    background-color: #007bff;
    color: white;
    padding: 10px 20px;
    border: none;
    border-radius: 5px;
    transition: background-color 0.3s ease;
}

.button:hover {
    background-color: #0056b3;
    transform: scale(1.05);
}
```

## 困った時の対処法

### よくある問題

**HTMLが正しく表示されない**
- DOCTYPE宣言を確認
- タグの閉じ忘れを確認
- 文字エンコーディングを確認

**CSSが適用されない**
- ファイルパスを確認
- セレクタの記述を確認
- ブラウザのキャッシュをクリア

**レイアウトが崩れる**
- ブラウザの開発者ツールで確認
- CSSの優先度を確認
- レスポンシブデザインの設定を確認

### 参考資料

- [MDN Web Docs](https://developer.mozilla.org/ja/)
- [W3Schools](https://www.w3schools.com/)
- [CSS-Tricks](https://css-tricks.com/)

## 開発環境

### 推奨エディタ

**VSCode**
- HTML/CSSに最適
- Live Server機能
- 豊富な拡張機能

**Sublime Text**
- 軽量で高速
- プラグインで機能拡張

**Atom**
- GitHubが開発
- 無料でオープンソース

### 便利なツール

**Live Server**
- VSCodeの拡張機能
- ファイルの変更を自動でブラウザに反映

**Browser Sync**
- 複数ブラウザでの同期表示
- ファイルの変更を自動で反映

**CSS Preprocessors**
- Sass/SCSS
- Less
- Stylus

### 開発者ツール

**ブラウザの開発者ツール**
- F12キーで開く
- HTML/CSSの確認・編集
- レスポンシブデザインのテスト
- パフォーマンスの分析

## ベストプラクティス

### HTML

- セマンティックなタグを使用
- 適切な見出し構造
- アクセシビリティを考慮
- SEOを意識したマークアップ

### CSS

- クラス名は意味のある名前
- CSSの優先度を理解
- レスポンシブデザインを実装
- パフォーマンスを考慮

### 全般

- コードの可読性を重視
- コメントを適切に記述
- バージョン管理を使用
- テストを実施

## プロジェクト構造

```
my-website/
├── index.html
├── css/
│   ├── style.css
│   ├── layout.css
│   └── responsive.css
├── js/
│   └── script.js
├── images/
│   ├── logo.png
│   └── hero.jpg
└── README.md
```

## デプロイ

### 静的サイトホスティング

**GitHub Pages**
- 無料で利用可能
- Gitリポジトリから自動デプロイ

**Netlify**
- 無料プランあり
- ドラッグ&ドロップでデプロイ

**Vercel**
- 無料プランあり
- 自動デプロイ機能

**準備ができたら、次のトピックに進みましょう！** 