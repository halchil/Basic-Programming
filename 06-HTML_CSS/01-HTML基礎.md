# HTML基礎

## 概要
HTML（HyperText Markup Language）は、ウェブページを作成するための基本的なマークアップ言語です。この章では、HTMLの基本概念と構造について学びます。

## 学習目標
- HTMLの基本概念を理解する
- HTMLドキュメントの構造を理解する
- 基本的なHTML要素を使用できるようになる
- セマンティックHTMLの重要性を理解する

## 1. HTMLとは

### 1.1 HTMLの基本概念
HTMLは「HyperText Markup Language」の略で、ウェブページの構造を定義するマークアップ言語です。

**特徴：**
- マークアップ言語（プログラミング言語ではない）
- タグを使用してコンテンツを構造化
- ブラウザが解釈して表示
- セマンティック（意味的）な構造を重視

### 1.2 HTMLの役割
```html
<!-- HTMLは構造を定義する -->
<h1>見出し</h1>
<p>段落のテキスト</p>
<ul>
    <li>リスト項目1</li>
    <li>リスト項目2</li>
</ul>
```

## 2. HTMLドキュメントの構造

### 2.1 基本的なHTMLドキュメント
```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ページタイトル</title>
</head>
<body>
    <!-- ここにコンテンツが入る -->
</body>
</html>
```

### 2.2 各要素の説明

**DOCTYPE宣言：**
```html
<!DOCTYPE html>
```
- HTML5であることを宣言
- ブラウザにHTMLのバージョンを伝える

**html要素：**
```html
<html lang="ja">
```
- ドキュメントのルート要素
- `lang`属性で言語を指定

**head要素：**
```html
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ページタイトル</title>
</head>
```
- メタ情報を含む
- 文字エンコーディング、ビューポート、タイトルなどを設定

**body要素：**
```html
<body>
    <!-- 実際に表示されるコンテンツ -->
</body>
```
- ページに表示されるコンテンツを含む

## 3. 基本的なHTML要素

### 3.1 見出し要素
```html
<h1>最も重要な見出し</h1>
<h2>2番目に重要な見出し</h2>
<h3>3番目に重要な見出し</h3>
<h4>4番目に重要な見出し</h4>
<h5>5番目に重要な見出し</h5>
<h6>6番目に重要な見出し</h6>
```

**重要ポイント：**
- h1は1ページに1つだけ使用
- 階層構造を正しく使用
- SEO（検索エンジン最適化）に影響

### 3.2 段落要素
```html
<p>これは段落です。文章の塊を表現します。</p>
<p>別の段落です。段落間には自動的に余白が入ります。</p>
```

### 3.3 改行要素
```html
<p>1行目のテキスト<br>2行目のテキスト</p>
```

### 3.4 強調要素
```html
<p>これは<strong>重要な</strong>テキストです。</p>
<p>これは<em>強調された</em>テキストです。</p>
```

**使い分け：**
- `<strong>`: 重要性を強調
- `<em>`: 声調や感情を強調

## 4. リスト

### 4.1 順序付きリスト（Ordered List）
```html
<ol>
    <li>最初の項目</li>
    <li>2番目の項目</li>
    <li>3番目の項目</li>
</ol>
```

### 4.2 順序なしリスト（Unordered List）
```html
<ul>
    <li>項目1</li>
    <li>項目2</li>
    <li>項目3</li>
</ul>
```

### 4.3 定義リスト（Definition List）
```html
<dl>
    <dt>用語1</dt>
    <dd>用語1の説明</dd>
    <dt>用語2</dt>
    <dd>用語2の説明</dd>
</dl>
```

## 5. リンク

### 5.1 基本的なリンク
```html
<a href="https://www.example.com">外部リンク</a>
<a href="about.html">内部リンク</a>
<a href="#section1">ページ内リンク</a>
```

### 5.2 リンクの属性
```html
<a href="https://www.example.com" target="_blank" rel="noopener">
    新しいタブで開くリンク
</a>
```

**属性の説明：**
- `href`: リンク先のURL
- `target="_blank"`: 新しいタブで開く
- `rel="noopener"`: セキュリティ対策

## 6. 画像

### 6.1 基本的な画像
```html
<img src="image.jpg" alt="画像の説明">
```

### 6.2 画像の属性
```html
<img src="image.jpg" 
     alt="画像の説明" 
     width="300" 
     height="200"
     loading="lazy">
```

**属性の説明：**
- `src`: 画像ファイルのパス
- `alt`: 代替テキスト（アクセシビリティ）
- `width/height`: サイズ指定
- `loading="lazy"`: 遅延読み込み

## 7. セマンティックHTML

### 7.1 セマンティック要素の重要性
セマンティックHTMLは、コンテンツの意味を明確に表現するHTMLの書き方です。

**メリット：**
- 検索エンジンが理解しやすい
- スクリーンリーダーなどの支援技術に優しい
- コードの可読性が向上

### 7.2 主要なセマンティック要素
```html
<header>
    <h1>サイトタイトル</h1>
    <nav>
        <ul>
            <li><a href="index.html">ホーム</a></li>
            <li><a href="about.html">会社概要</a></li>
        </ul>
    </nav>
</header>

<main>
    <article>
        <h2>記事タイトル</h2>
        <p>記事の内容...</p>
    </article>
    
    <aside>
        <h3>関連情報</h3>
        <p>サイドバーの内容...</p>
    </aside>
</main>

<footer>
    <p>&copy; 2024 会社名</p>
</footer>
```

**要素の説明：**
- `<header>`: ヘッダー部分
- `<nav>`: ナビゲーション
- `<main>`: メインコンテンツ
- `<article>`: 独立した記事
- `<aside>`: 補足情報
- `<footer>`: フッター部分

## 8. フォーム

### 8.1 基本的なフォーム
```html
<form action="/submit" method="post">
    <label for="name">名前:</label>
    <input type="text" id="name" name="name" required>
    
    <label for="email">メール:</label>
    <input type="email" id="email" name="email" required>
    
    <button type="submit">送信</button>
</form>
```

### 8.2 入力フィールドの種類
```html
<!-- テキスト入力 -->
<input type="text" placeholder="テキストを入力">

<!-- パスワード -->
<input type="password" placeholder="パスワードを入力">

<!-- メールアドレス -->
<input type="email" placeholder="メールアドレスを入力">

<!-- 数値 -->
<input type="number" min="0" max="100">

<!-- チェックボックス -->
<input type="checkbox" id="agree" name="agree">
<label for="agree">同意する</label>

<!-- ラジオボタン -->
<input type="radio" id="male" name="gender" value="male">
<label for="male">男性</label>
<input type="radio" id="female" name="gender" value="female">
<label for="female">女性</label>

<!-- セレクトボックス -->
<select name="country">
    <option value="">国を選択</option>
    <option value="jp">日本</option>
    <option value="us">アメリカ</option>
    <option value="uk">イギリス</option>
</select>

<!-- テキストエリア -->
<textarea name="message" rows="4" cols="50" placeholder="メッセージを入力"></textarea>
```

## 9. テーブル

### 9.1 基本的なテーブル
```html
<table>
    <thead>
        <tr>
            <th>名前</th>
            <th>年齢</th>
            <th>職業</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>田中太郎</td>
            <td>25</td>
            <td>エンジニア</td>
        </tr>
        <tr>
            <td>佐藤花子</td>
            <td>30</td>
            <td>デザイナー</td>
        </tr>
    </tbody>
</table>
```

### 9.2 テーブルの構造
- `<table>`: テーブルの開始
- `<thead>`: ヘッダー部分
- `<tbody>`: ボディ部分
- `<tr>`: 行（Table Row）
- `<th>`: ヘッダーセル（Table Header）
- `<td>`: データセル（Table Data）

## 演習問題

### 演習1: 基本的なHTMLページの作成
以下の要件でHTMLページを作成してください：

**要件：**
- 適切なDOCTYPE宣言とHTML構造
- タイトル：「私の自己紹介」
- h1見出し：「私の自己紹介」
- 名前、年齢、趣味を含む段落
- 趣味を順序なしリストで表示
- プロフィール画像（alt属性付き）

**解答例：**
```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>私の自己紹介</title>
</head>
<body>
    <h1>私の自己紹介</h1>
    
    <img src="profile.jpg" alt="プロフィール写真" width="200" height="200">
    
    <p>こんにちは！私は田中太郎です。25歳で、プログラミングが趣味です。</p>
    
    <h2>趣味</h2>
    <ul>
        <li>プログラミング</li>
        <li>読書</li>
        <li>旅行</li>
        <li>料理</li>
    </ul>
</body>
</html>
```

### 演習2: セマンティックHTMLの実践
以下の要件でセマンティックHTMLを使用したページを作成してください：

**要件：**
- header、nav、main、aside、footerを使用
- ナビゲーションメニュー（ホーム、会社概要、お問い合わせ）
- メインコンテンツに記事
- サイドバーに関連リンク
- フッターに著作権情報

**解答例：**
```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>会社サイト</title>
</head>
<body>
    <header>
        <h1>株式会社サンプル</h1>
        <nav>
            <ul>
                <li><a href="index.html">ホーム</a></li>
                <li><a href="about.html">会社概要</a></li>
                <li><a href="contact.html">お問い合わせ</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <article>
            <h2>最新ニュース</h2>
            <p>新しいサービスがリリースされました...</p>
        </article>
    </main>

    <aside>
        <h3>関連リンク</h3>
        <ul>
            <li><a href="#">サービス一覧</a></li>
            <li><a href="#">採用情報</a></li>
        </ul>
    </aside>

    <footer>
        <p>&copy; 2024 株式会社サンプル. All rights reserved.</p>
    </footer>
</body>
</html>
```

### 演習3: フォームの作成
以下の要件でお問い合わせフォームを作成してください：

**要件：**
- 名前（必須）
- メールアドレス（必須、email型）
- 件名（必須）
- メッセージ（必須、テキストエリア）
- 送信ボタン
- 適切なlabel要素とfor属性

**解答例：**
```html
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>お問い合わせ</title>
</head>
<body>
    <h1>お問い合わせ</h1>
    
    <form action="/contact" method="post">
        <div>
            <label for="name">お名前 *</label>
            <input type="text" id="name" name="name" required>
        </div>
        
        <div>
            <label for="email">メールアドレス *</label>
            <input type="email" id="email" name="email" required>
        </div>
        
        <div>
            <label for="subject">件名 *</label>
            <input type="text" id="subject" name="subject" required>
        </div>
        
        <div>
            <label for="message">メッセージ *</label>
            <textarea id="message" name="message" rows="5" cols="50" required></textarea>
        </div>
        
        <button type="submit">送信</button>
    </form>
</body>
</html>
```

## まとめ

この章では、HTMLの基本概念と構造について学びました。

**重要なポイント：**
1. HTMLはマークアップ言語で、ウェブページの構造を定義する
2. 適切なDOCTYPE宣言とHTML構造が重要
3. セマンティックHTMLを使用して意味を明確に表現
4. アクセシビリティを考慮したalt属性やlabel要素の使用
5. フォームやテーブルなどの複雑な要素も基本構造を理解

**次のステップ：**
- CSS基礎でスタイリングを学ぶ
- レスポンシブデザインの理解
- 実践的なプロジェクトでのHTML活用

HTMLの基礎を理解できました！次はCSSでスタイリングを学んでいきましょう。 