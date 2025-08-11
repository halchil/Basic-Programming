# CSS基礎

## 概要
CSS（Cascading Style Sheets）は、HTMLで作成したウェブページの見た目を装飾するためのスタイルシート言語です。この章では、CSSの基本概念とスタイリングの方法について学びます。

## 学習目標
- CSSの基本概念を理解する
- CSSセレクタの使い方を習得する
- 基本的なCSSプロパティを使用できるようになる
- CSSの適用方法を理解する

## 1. CSSとは

### 1.1 CSSの基本概念
CSSは「Cascading Style Sheets」の略で、HTMLで作成したウェブページの見た目を装飾するための言語です。

**特徴：**
- スタイルシート言語（プログラミング言語ではない）
- HTMLと分離して記述可能
- 階層的なスタイル適用（カスケーディング）
- 再利用可能なスタイル定義

### 1.2 CSSの役割
```html
<!-- HTML（構造） -->
<h1>見出し</h1>
<p>段落のテキスト</p>

<!-- CSS（スタイル） -->
<style>
h1 {
    color: blue;
    font-size: 24px;
}
p {
    color: gray;
    line-height: 1.6;
}
</style>
```

## 2. CSSの適用方法

### 2.1 インラインCSS
HTML要素に直接スタイルを記述する方法です。

```html
<h1 style="color: blue; font-size: 24px;">見出し</h1>
<p style="color: gray; margin: 10px 0;">段落のテキスト</p>
```

**特徴：**
- 最も優先度が高い
- 再利用が困難
- 保守性が低い

### 2.2 内部CSS
HTMLファイルの`<head>`内に`<style>`タグで記述する方法です。

```html
<!DOCTYPE html>
<html>
<head>
    <style>
        h1 {
            color: blue;
            font-size: 24px;
        }
        p {
            color: gray;
            margin: 10px 0;
        }
    </style>
</head>
<body>
    <h1>見出し</h1>
    <p>段落のテキスト</p>
</body>
</html>
```

**特徴：**
- 1つのHTMLファイル内でのみ有効
- 外部ファイルの読み込みが不要
- ページ固有のスタイルに適している

### 2.3 外部CSS
別ファイル（.css）にスタイルを記述し、HTMLから読み込む方法です。

**style.css:**
```css
h1 {
    color: blue;
    font-size: 24px;
}
p {
    color: gray;
    margin: 10px 0;
}
```

**index.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>見出し</h1>
    <p>段落のテキスト</p>
</body>
</html>
```

**特徴：**
- 複数のHTMLファイルで再利用可能
- 保守性が高い
- 推奨される方法

## 3. CSSセレクタ

### 3.1 要素セレクタ
HTML要素名でスタイルを適用します。

```css
h1 {
    color: blue;
}
p {
    color: gray;
}
div {
    background-color: lightgray;
}
```

### 3.2 クラスセレクタ
クラス名でスタイルを適用します。

```css
.highlight {
    background-color: yellow;
}
.button {
    padding: 10px 20px;
    background-color: blue;
    color: white;
    border: none;
    border-radius: 5px;
}
```

**HTMLでの使用：**
```html
<p class="highlight">このテキストは黄色い背景になります</p>
<button class="button">ボタン</button>
```

### 3.3 IDセレクタ
ID名でスタイルを適用します。

```css
#header {
    background-color: darkblue;
    color: white;
    padding: 20px;
}
#main-content {
    max-width: 800px;
    margin: 0 auto;
}
```

**HTMLでの使用：**
```html
<div id="header">ヘッダー</div>
<div id="main-content">メインコンテンツ</div>
```

**注意：** IDは1つのページに1つだけ使用する必要があります。

### 3.4 子孫セレクタ
特定の要素の子孫要素にスタイルを適用します。

```css
/* div内のp要素にスタイルを適用 */
div p {
    color: blue;
}

/* header内のnav内のa要素にスタイルを適用 */
header nav a {
    color: white;
    text-decoration: none;
}
```

### 3.5 子セレクタ
直接の子要素にのみスタイルを適用します。

```css
/* divの直接の子要素であるpにのみスタイルを適用 */
div > p {
    color: blue;
}
```

### 3.6 疑似クラス
要素の状態に基づいてスタイルを適用します。

```css
/* リンクの状態 */
a:link {
    color: blue;
}
a:visited {
    color: purple;
}
a:hover {
    color: red;
    text-decoration: underline;
}
a:active {
    color: orange;
}

/* フォーム要素の状態 */
input:focus {
    border-color: blue;
    outline: none;
}
button:hover {
    background-color: darkblue;
}
```

### 3.7 疑似要素
要素の特定の部分にスタイルを適用します。

```css
/* 最初の文字 */
p::first-letter {
    font-size: 2em;
    color: red;
}

/* 最初の行 */
p::first-line {
    font-weight: bold;
}

/* 要素の前後にコンテンツを追加 */
h1::before {
    content: "★ ";
    color: gold;
}
h1::after {
    content: " ★";
    color: gold;
}
```

## 4. 基本的なCSSプロパティ

### 4.1 テキスト関連のプロパティ

**color（文字色）：**
```css
p {
    color: red;           /* 色名 */
    color: #ff0000;       /* 16進数 */
    color: rgb(255, 0, 0); /* RGB */
    color: rgba(255, 0, 0, 0.5); /* RGBA（透明度付き） */
}
```

**font-size（フォントサイズ）：**
```css
h1 {
    font-size: 24px;      /* ピクセル */
    font-size: 1.5em;     /* em（親要素に対する相対値） */
    font-size: 150%;      /* パーセント */
}
```

**font-family（フォントファミリー）：**
```css
body {
    font-family: Arial, sans-serif;
    font-family: "Times New Roman", serif;
    font-family: "Courier New", monospace;
}
```

**font-weight（フォントの太さ）：**
```css
p {
    font-weight: normal;   /* 通常 */
    font-weight: bold;     /* 太字 */
    font-weight: 100;      /* 数値（100-900） */
}
```

**text-align（テキストの配置）：**
```css
p {
    text-align: left;      /* 左揃え */
    text-align: center;    /* 中央揃え */
    text-align: right;     /* 右揃え */
    text-align: justify;   /* 両端揃え */
}
```

**text-decoration（テキストの装飾）：**
```css
a {
    text-decoration: none;     /* 装飾なし */
    text-decoration: underline; /* 下線 */
    text-decoration: overline;  /* 上線 */
    text-decoration: line-through; /* 取り消し線 */
}
```

### 4.2 背景関連のプロパティ

**background-color（背景色）：**
```css
body {
    background-color: lightblue;
    background-color: #f0f0f0;
    background-color: rgb(240, 240, 240);
}
```

**background-image（背景画像）：**
```css
body {
    background-image: url('background.jpg');
    background-repeat: no-repeat;    /* 繰り返しなし */
    background-position: center;     /* 中央配置 */
    background-size: cover;          /* カバー */
}
```

**background（一括指定）：**
```css
body {
    background: lightblue url('background.jpg') no-repeat center cover;
}
```

### 4.3 ボックスモデル

**margin（外側の余白）：**
```css
div {
    margin: 10px;         /* 上下左右 */
    margin: 10px 20px;    /* 上下 左右 */
    margin: 10px 20px 15px 25px; /* 上 右 下 左 */
    margin-top: 10px;     /* 上のみ */
    margin-right: 20px;   /* 右のみ */
    margin-bottom: 15px;  /* 下のみ */
    margin-left: 25px;    /* 左のみ */
}
```

**padding（内側の余白）：**
```css
div {
    padding: 10px;        /* 上下左右 */
    padding: 10px 20px;   /* 上下 左右 */
    padding: 10px 20px 15px 25px; /* 上 右 下 左 */
    padding-top: 10px;    /* 上のみ */
    padding-right: 20px;  /* 右のみ */
    padding-bottom: 15px; /* 下のみ */
    padding-left: 25px;   /* 左のみ */
}
```

**border（境界線）：**
```css
div {
    border: 2px solid black;     /* 太さ スタイル 色 */
    border-width: 2px;           /* 太さ */
    border-style: solid;         /* スタイル */
    border-color: black;         /* 色 */
    border-radius: 5px;          /* 角丸 */
}
```

**width/height（幅/高さ）：**
```css
div {
    width: 300px;         /* 固定幅 */
    width: 50%;           /* 親要素に対する割合 */
    height: 200px;        /* 固定高さ */
    height: auto;         /* 自動（内容に応じて） */
}
```

### 4.4 表示プロパティ

**display（表示方法）：**
```css
div {
    display: block;       /* ブロック要素 */
    display: inline;      /* インライン要素 */
    display: inline-block; /* インラインブロック要素 */
    display: none;        /* 非表示 */
}
```

**visibility（可視性）：**
```css
div {
    visibility: visible;  /* 表示 */
    visibility: hidden;   /* 非表示（スペースは残る） */
}
```

## 5. CSSの優先度（詳細度）

### 5.1 優先度のルール
CSSの優先度は以下の順序で決まります：

1. **インラインCSS**（最高優先度）
2. **IDセレクタ**
3. **クラスセレクタ、疑似クラス、属性セレクタ**
4. **要素セレクタ、疑似要素**

### 5.2 優先度の例
```css
/* 優先度: 1 */
p {
    color: blue;
}

/* 優先度: 10 */
.highlight {
    color: red;
}

/* 優先度: 100 */
#header {
    color: green;
}

/* 優先度: 1 + 10 = 11 */
p.highlight {
    color: orange;
}
```

### 5.3 !importantの使用
```css
p {
    color: blue !important; /* 最高優先度 */
}
```

**注意：** `!important`は最後の手段として使用し、乱用は避けましょう。

## 6. CSSの継承

### 6.1 継承の概念
子要素は親要素のスタイルを継承します。

```css
body {
    font-family: Arial, sans-serif;
    color: darkgray;
    line-height: 1.6;
}
```

この場合、`body`内のすべての要素がフォントファミリー、色、行間を継承します。

### 6.2 継承されないプロパティ
以下のプロパティは継承されません：
- `margin`
- `padding`
- `border`
- `background`
- `width`
- `height`

## 演習問題

### 演習1: 基本的なスタイリング
以下のHTMLに対してCSSを適用してください：

**HTML:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>演習1</title>
</head>
<body>
    <h1>ウェブサイトタイトル</h1>
    <p>これは段落です。</p>
    <div class="highlight">このdivはハイライトされます。</div>
    <button class="button">クリックしてください</button>
</body>
</html>
```

**要件：**
- h1を青色、24pxに設定
- pをグレー色、16pxに設定
- .highlightクラスに黄色い背景を設定
- .buttonクラスに青い背景、白い文字、10pxのパディングを設定

**解答例：**
```css
h1 {
    color: blue;
    font-size: 24px;
}

p {
    color: gray;
    font-size: 16px;
}

.highlight {
    background-color: yellow;
}

.button {
    background-color: blue;
    color: white;
    padding: 10px;
    border: none;
    border-radius: 5px;
}
```

### 演習2: ナビゲーションメニューの作成
以下のHTMLでナビゲーションメニューを作成してください：

**HTML:**
```html
<nav class="navbar">
    <ul>
        <li><a href="#">ホーム</a></li>
        <li><a href="#">会社概要</a></li>
        <li><a href="#">サービス</a></li>
        <li><a href="#">お問い合わせ</a></li>
    </ul>
</nav>
```

**要件：**
- ナビゲーションを横並びに配置
- リンクの下線を削除
- ホバー時に色が変わる
- 背景色を設定

**解答例：**
```css
.navbar {
    background-color: #333;
    padding: 15px 0;
}

.navbar ul {
    list-style: none;
    margin: 0;
    padding: 0;
    text-align: center;
}

.navbar li {
    display: inline;
    margin: 0 20px;
}

.navbar a {
    color: white;
    text-decoration: none;
    font-size: 16px;
}

.navbar a:hover {
    color: #ffd700;
}
```

### 演習3: カードレイアウトの作成
以下のHTMLでカードレイアウトを作成してください：

**HTML:**
```html
<div class="card">
    <img src="image.jpg" alt="カード画像">
    <div class="card-content">
        <h3>カードタイトル</h3>
        <p>カードの説明文がここに入ります。</p>
        <button class="card-button">詳細を見る</button>
    </div>
</div>
```

**要件：**
- カードに境界線と影を設定
- 画像をカードの幅に合わせる
- コンテンツに適切なパディングを設定
- ボタンにスタイルを適用

**解答例：**
```css
.card {
    border: 1px solid #ddd;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    max-width: 300px;
    overflow: hidden;
}

.card img {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.card-content {
    padding: 20px;
}

.card-content h3 {
    margin: 0 0 10px 0;
    color: #333;
}

.card-content p {
    color: #666;
    line-height: 1.5;
    margin-bottom: 15px;
}

.card-button {
    background-color: #007bff;
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 5px;
    cursor: pointer;
}

.card-button:hover {
    background-color: #0056b3;
}
```

## まとめ

この章では、CSSの基本概念とスタイリングの方法について学びました。

**重要なポイント：**
1. CSSはHTMLの見た目を装飾するスタイルシート言語
2. 外部CSSファイルの使用が推奨される
3. セレクタの種類と優先度を理解する
4. ボックスモデル（margin、padding、border）の概念
5. 継承とカスケーディングの仕組み

**次のステップ：**
- レイアウト（Flexbox、Grid）の学習
- レスポンシブデザインの実装
- アニメーションとトランジション

CSSの基礎を理解できました！次はレイアウトについて学んでいきましょう。 