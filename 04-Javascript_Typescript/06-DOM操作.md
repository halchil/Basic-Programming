# 06-DOM操作

## 概要

DOM（Document Object Model）は、HTMLドキュメントをJavaScriptで操作するための仕組みです。Webページの要素を動的に変更したり、ユーザーの操作に応答したりすることができます。

## DOMとは

DOMは、HTMLドキュメントをツリー構造で表現したものです。各HTML要素はノード（節点）として扱われ、親子関係で階層化されています。

```html
<!DOCTYPE html>
<html>
<head>
    <title>DOMの例</title>
</head>
<body>
    <div id="container">
        <h1>タイトル</h1>
        <p>段落</p>
    </div>
</body>
</html>
```

このHTMLのDOM構造：
```
document
└── html
    ├── head
    │   └── title
    └── body
        └── div#container
            ├── h1
            └── p
```

## 要素の選択

### 基本的な選択方法
```javascript
// IDで要素を選択
let elementById = document.getElementById('container');

// クラス名で要素を選択（最初の要素）
let elementByClass = document.getElementsByClassName('my-class')[0];

// タグ名で要素を選択
let elementsByTag = document.getElementsByTagName('p');

// CSSセレクタで要素を選択（最初の要素）
let elementBySelector = document.querySelector('.my-class');

// CSSセレクタで要素を選択（すべての要素）
let elementsBySelectorAll = document.querySelectorAll('.my-class');
```

### より詳細な選択例
```javascript
// 複数の要素を選択
let allParagraphs = document.querySelectorAll('p');
let allButtons = document.querySelectorAll('button');

// 特定の条件で要素を選択
let firstDiv = document.querySelector('div');
let divWithClass = document.querySelector('div.container');
let elementWithId = document.querySelector('#myId');

// 複雑なセレクタ
let nestedElement = document.querySelector('div.container p');
let directChild = document.querySelector('div > p');
let adjacentSibling = document.querySelector('h1 + p');
```

## 要素の内容を変更

### テキストコンテンツの変更
```javascript
// innerHTML（HTMLタグを含む）
let element = document.getElementById('content');
element.innerHTML = '<strong>太字のテキスト</strong>';

// textContent（テキストのみ）
element.textContent = 'プレーンテキスト';

// innerText（表示されるテキストのみ）
element.innerText = '表示テキスト';
```

### 属性の操作
```javascript
let image = document.querySelector('img');

// 属性を設定
image.setAttribute('src', 'new-image.jpg');
image.setAttribute('alt', '新しい画像');

// 属性を取得
let src = image.getAttribute('src');
let alt = image.getAttribute('alt');

// 属性を削除
image.removeAttribute('alt');

// プロパティとして直接アクセス
image.src = 'another-image.jpg';
image.alt = '別の画像';
```

### クラスの操作
```javascript
let element = document.getElementById('myElement');

// クラスを追加
element.classList.add('new-class');
element.classList.add('another-class', 'third-class');

// クラスを削除
element.classList.remove('old-class');

// クラスの切り替え
element.classList.toggle('active');

// クラスの存在確認
if (element.classList.contains('active')) {
    console.log('activeクラスが含まれています');
}

// クラスを置き換え
element.classList.replace('old-class', 'new-class');
```

## 要素の作成と追加

### 新しい要素を作成
```javascript
// 要素を作成
let newDiv = document.createElement('div');
let newParagraph = document.createElement('p');
let newButton = document.createElement('button');

// 内容を設定
newDiv.innerHTML = '<h2>新しいセクション</h2>';
newParagraph.textContent = '新しい段落です';
newButton.textContent = 'クリックしてください';

// 属性を設定
newDiv.setAttribute('class', 'new-section');
newButton.setAttribute('type', 'button');
```

### 要素をDOMに追加
```javascript
let container = document.getElementById('container');

// 末尾に追加
container.appendChild(newDiv);

// 特定の位置に挿入
let referenceElement = document.querySelector('.reference');
container.insertBefore(newParagraph, referenceElement);

// 最初の子要素として追加
container.prepend(newButton);

// 最後の子要素として追加
container.append(newDiv);
```

### 要素の削除
```javascript
let elementToRemove = document.getElementById('remove-me');

// 要素を削除
elementToRemove.remove();

// 親要素から削除
let parent = elementToRemove.parentNode;
parent.removeChild(elementToRemove);
```

## イベント処理

### 基本的なイベントリスナー
```javascript
let button = document.getElementById('myButton');

// クリックイベント
button.addEventListener('click', function(event) {
    console.log('ボタンがクリックされました');
    console.log('イベントオブジェクト:', event);
});

// マウスオーバーイベント
button.addEventListener('mouseover', function() {
    console.log('マウスがボタンの上にあります');
});

// マウスアウトイベント
button.addEventListener('mouseout', function() {
    console.log('マウスがボタンから離れました');
});
```

### フォームイベント
```javascript
let form = document.getElementById('myForm');
let input = document.getElementById('myInput');

// フォーム送信
form.addEventListener('submit', function(event) {
    event.preventDefault(); // デフォルトの送信を防ぐ
    console.log('フォームが送信されました');
});

// 入力値の変更
input.addEventListener('input', function(event) {
    console.log('入力値が変更されました:', event.target.value);
});

// フォーカス
input.addEventListener('focus', function() {
    console.log('入力フィールドにフォーカスしました');
});

// フォーカスアウト
input.addEventListener('blur', function() {
    console.log('入力フィールドからフォーカスが外れました');
});
```

### キーボードイベント
```javascript
let textarea = document.getElementById('myTextarea');

// キーを押した時
textarea.addEventListener('keydown', function(event) {
    console.log('キーが押されました:', event.key);
    
    // Enterキーが押された場合
    if (event.key === 'Enter') {
        console.log('Enterキーが押されました');
    }
});

// キーを離した時
textarea.addEventListener('keyup', function(event) {
    console.log('キーが離されました:', event.key);
});
```

## スタイルの操作

### CSSスタイルの変更
```javascript
let element = document.getElementById('myElement');

// スタイルを直接設定
element.style.backgroundColor = 'red';
element.style.color = 'white';
element.style.fontSize = '16px';
element.style.padding = '10px';

// 複数のスタイルを一度に設定
Object.assign(element.style, {
    backgroundColor: 'blue',
    color: 'white',
    fontSize: '18px',
    padding: '15px'
});
```

### CSSクラスの切り替え
```javascript
let element = document.getElementById('myElement');

// クラスを追加してスタイルを適用
element.classList.add('highlight');

// 条件に応じてクラスを切り替え
if (element.classList.contains('active')) {
    element.classList.remove('active');
} else {
    element.classList.add('active');
}

// トグルで簡単に切り替え
element.classList.toggle('active');
```

## 実践的な例

### 動的なリスト作成
```javascript
// データ配列
let items = ['りんご', 'みかん', 'バナナ', 'ぶどう'];

// リストを作成
function createList(items) {
    let ul = document.createElement('ul');
    
    items.forEach(item => {
        let li = document.createElement('li');
        li.textContent = item;
        
        // クリックイベントを追加
        li.addEventListener('click', function() {
            this.classList.toggle('selected');
        });
        
        ul.appendChild(li);
    });
    
    return ul;
}

// リストをページに追加
let container = document.getElementById('list-container');
let list = createList(items);
container.appendChild(list);
```

### フォームの動的検証
```javascript
let form = document.getElementById('contact-form');
let emailInput = document.getElementById('email');
let passwordInput = document.getElementById('password');

// メールアドレスの検証
emailInput.addEventListener('input', function() {
    let email = this.value;
    let emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    
    if (emailRegex.test(email)) {
        this.classList.remove('error');
        this.classList.add('valid');
    } else {
        this.classList.remove('valid');
        this.classList.add('error');
    }
});

// パスワードの強度チェック
passwordInput.addEventListener('input', function() {
    let password = this.value;
    let strength = 0;
    
    if (password.length >= 8) strength++;
    if (/[A-Z]/.test(password)) strength++;
    if (/[a-z]/.test(password)) strength++;
    if (/[0-9]/.test(password)) strength++;
    if (/[^A-Za-z0-9]/.test(password)) strength++;
    
    // クラスを更新
    this.classList.remove('weak', 'medium', 'strong');
    if (strength <= 2) {
        this.classList.add('weak');
    } else if (strength <= 4) {
        this.classList.add('medium');
    } else {
        this.classList.add('strong');
    }
});
```

### モーダルウィンドウ
```javascript
// モーダルを作成
function createModal(title, content) {
    let modal = document.createElement('div');
    modal.className = 'modal';
    modal.innerHTML = `
        <div class="modal-content">
            <div class="modal-header">
                <h2>${title}</h2>
                <span class="close">&times;</span>
            </div>
            <div class="modal-body">
                ${content}
            </div>
        </div>
    `;
    
    // 閉じるボタンのイベント
    let closeBtn = modal.querySelector('.close');
    closeBtn.addEventListener('click', function() {
        modal.remove();
    });
    
    // モーダル外クリックで閉じる
    modal.addEventListener('click', function(event) {
        if (event.target === modal) {
            modal.remove();
        }
    });
    
    return modal;
}

// モーダルを表示
function showModal(title, content) {
    let modal = createModal(title, content);
    document.body.appendChild(modal);
}

// 使用例
let button = document.getElementById('show-modal');
button.addEventListener('click', function() {
    showModal('確認', '本当に削除しますか？');
});
```

## TypeScriptでのDOM操作

### 型安全な要素選択
```typescript
// 要素の型を指定
let button: HTMLButtonElement = document.getElementById('myButton') as HTMLButtonElement;
let input: HTMLInputElement = document.getElementById('myInput') as HTMLInputElement;
let div: HTMLDivElement = document.getElementById('myDiv') as HTMLDivElement;

// イベントハンドラーの型
button.addEventListener('click', (event: MouseEvent) => {
    console.log('クリックされました');
});

input.addEventListener('input', (event: Event) => {
    let target = event.target as HTMLInputElement;
    console.log('入力値:', target.value);
});
```

### インターフェースを使用した要素管理
```typescript
interface TodoItem {
    id: number;
    text: string;
    completed: boolean;
}

class TodoList {
    private todos: TodoItem[] = [];
    private container: HTMLElement;

    constructor(containerId: string) {
        this.container = document.getElementById(containerId) as HTMLElement;
    }

    addTodo(text: string): void {
        const todo: TodoItem = {
            id: Date.now(),
            text,
            completed: false
        };
        
        this.todos.push(todo);
        this.render();
    }

    toggleTodo(id: number): void {
        const todo = this.todos.find(t => t.id === id);
        if (todo) {
            todo.completed = !todo.completed;
            this.render();
        }
    }

    private render(): void {
        this.container.innerHTML = '';
        
        this.todos.forEach(todo => {
            const todoElement = document.createElement('div');
            todoElement.className = `todo-item ${todo.completed ? 'completed' : ''}`;
            todoElement.innerHTML = `
                <input type="checkbox" ${todo.completed ? 'checked' : ''}>
                <span>${todo.text}</span>
            `;
            
            const checkbox = todoElement.querySelector('input') as HTMLInputElement;
            checkbox.addEventListener('change', () => {
                this.toggleTodo(todo.id);
            });
            
            this.container.appendChild(todoElement);
        });
    }
}

// 使用例
const todoList = new TodoList('todo-container');
todoList.addTodo('買い物に行く');
todoList.addTodo('本を読む');
```

## 演習問題

### 演習1: 基本的な要素操作
```javascript
// 以下のHTMLがあるとします
// <div id="container">
//     <h1>タイトル</h1>
//     <p>段落</p>
// </div>

// 1. タイトルの色を赤に変更してください
let title = document.querySelector('h1');
title.style.color = 'red';

// 2. 段落のテキストを変更してください
let paragraph = document.querySelector('p');
paragraph.textContent = '新しい段落のテキストです';

// 3. 新しいボタンを追加してください
let button = document.createElement('button');
button.textContent = 'クリックしてください';
document.getElementById('container').appendChild(button);
```

### 演習2: イベント処理
```javascript
// ボタンクリックで要素の表示/非表示を切り替える
let toggleButton = document.getElementById('toggle-button');
let targetElement = document.getElementById('target-element');

toggleButton.addEventListener('click', function() {
    if (targetElement.style.display === 'none') {
        targetElement.style.display = 'block';
        toggleButton.textContent = '非表示';
    } else {
        targetElement.style.display = 'none';
        toggleButton.textContent = '表示';
    }
});
```

### 演習3: 動的なリスト作成
```javascript
// 配列のデータからリストを作成する
let fruits = ['りんご', 'みかん', 'バナナ', 'ぶどう'];

function createFruitList(fruits) {
    let ul = document.createElement('ul');
    
    fruits.forEach(fruit => {
        let li = document.createElement('li');
        li.textContent = fruit;
        li.addEventListener('click', function() {
            this.style.textDecoration = 'line-through';
        });
        ul.appendChild(li);
    });
    
    return ul;
}

let container = document.getElementById('fruit-container');
container.appendChild(createFruitList(fruits));
```

### 演習4: フォーム検証
```javascript
// 名前とメールアドレスの検証
let nameInput = document.getElementById('name');
let emailInput = document.getElementById('email');
let submitButton = document.getElementById('submit');

function validateForm() {
    let isValid = true;
    
    // 名前の検証
    if (nameInput.value.trim().length < 2) {
        nameInput.classList.add('error');
        isValid = false;
    } else {
        nameInput.classList.remove('error');
    }
    
    // メールアドレスの検証
    let emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(emailInput.value)) {
        emailInput.classList.add('error');
        isValid = false;
    } else {
        emailInput.classList.remove('error');
    }
    
    return isValid;
}

submitButton.addEventListener('click', function(event) {
    event.preventDefault();
    
    if (validateForm()) {
        alert('フォームが送信されました！');
    } else {
        alert('入力内容を確認してください。');
    }
});
```

### 演習5: TypeScriptでのDOM操作
```typescript
// カウンターアプリケーション
interface Counter {
    count: number;
    element: HTMLElement;
    increment(): void;
    decrement(): void;
    updateDisplay(): void;
}

class CounterApp implements Counter {
    count: number = 0;
    element: HTMLElement;

    constructor(containerId: string) {
        this.element = document.getElementById(containerId) as HTMLElement;
        this.createUI();
    }

    private createUI(): void {
        this.element.innerHTML = `
            <h2>カウンター</h2>
            <div class="counter-display">${this.count}</div>
            <button id="increment">+</button>
            <button id="decrement">-</button>
            <button id="reset">リセット</button>
        `;

        // イベントリスナーを追加
        (this.element.querySelector('#increment') as HTMLButtonElement)
            .addEventListener('click', () => this.increment());
        
        (this.element.querySelector('#decrement') as HTMLButtonElement)
            .addEventListener('click', () => this.decrement());
        
        (this.element.querySelector('#reset') as HTMLButtonElement)
            .addEventListener('click', () => this.reset());
    }

    increment(): void {
        this.count++;
        this.updateDisplay();
    }

    decrement(): void {
        this.count--;
        this.updateDisplay();
    }

    reset(): void {
        this.count = 0;
        this.updateDisplay();
    }

    updateDisplay(): void {
        const display = this.element.querySelector('.counter-display') as HTMLElement;
        display.textContent = this.count.toString();
    }
}

// 使用例
const counter = new CounterApp('counter-container');
```

## 確認テスト

以下の問題に答えてください：

1. `getElementById`と`querySelector`の違いを説明してください。
2. `innerHTML`と`textContent`の違いを説明してください。
3. イベントリスナーを削除する方法を説明してください。
4. `appendChild`と`insertBefore`の違いを説明してください。
5. 以下のコードの出力結果を答えてください：
   ```javascript
   let div = document.createElement('div');
   div.innerHTML = '<p>Hello <strong>World</strong></p>';
   console.log(div.textContent);
   console.log(div.innerHTML);
   ```

## 実践的な例

### 画像ギャラリー
```javascript
class ImageGallery {
    constructor(containerId) {
        this.container = document.getElementById(containerId);
        this.images = [
            'image1.jpg',
            'image2.jpg',
            'image3.jpg',
            'image4.jpg'
        ];
        this.currentIndex = 0;
        this.createGallery();
    }

    createGallery() {
        // メイン画像表示エリア
        let mainImage = document.createElement('div');
        mainImage.className = 'main-image';
        mainImage.innerHTML = `<img src="${this.images[0]}" alt="メイン画像">`;
        
        // ナビゲーションボタン
        let prevButton = document.createElement('button');
        prevButton.textContent = '前へ';
        prevButton.addEventListener('click', () => this.previous());
        
        let nextButton = document.createElement('button');
        nextButton.textContent = '次へ';
        nextButton.addEventListener('click', () => this.next());
        
        // サムネイル一覧
        let thumbnails = document.createElement('div');
        thumbnails.className = 'thumbnails';
        
        this.images.forEach((image, index) => {
            let thumb = document.createElement('img');
            thumb.src = image;
            thumb.className = index === 0 ? 'thumbnail active' : 'thumbnail';
            thumb.addEventListener('click', () => this.goTo(index));
            thumbnails.appendChild(thumb);
        });
        
        // 要素を組み立て
        this.container.appendChild(mainImage);
        this.container.appendChild(prevButton);
        this.container.appendChild(nextButton);
        this.container.appendChild(thumbnails);
    }

    updateDisplay() {
        let mainImg = this.container.querySelector('.main-image img');
        mainImg.src = this.images[this.currentIndex];
        
        // サムネイルのアクティブ状態を更新
        let thumbnails = this.container.querySelectorAll('.thumbnail');
        thumbnails.forEach((thumb, index) => {
            thumb.classList.toggle('active', index === this.currentIndex);
        });
    }

    next() {
        this.currentIndex = (this.currentIndex + 1) % this.images.length;
        this.updateDisplay();
    }

    previous() {
        this.currentIndex = this.currentIndex === 0 ? 
            this.images.length - 1 : this.currentIndex - 1;
        this.updateDisplay();
    }

    goTo(index) {
        this.currentIndex = index;
        this.updateDisplay();
    }
}

// 使用例
const gallery = new ImageGallery('gallery-container');
```

### ドラッグ&ドロップ機能
```javascript
class DragAndDrop {
    constructor(containerId) {
        this.container = document.getElementById(containerId);
        this.draggedElement = null;
        this.createDraggableItems();
    }

    createDraggableItems() {
        let items = ['アイテム1', 'アイテム2', 'アイテム3', 'アイテム4'];
        
        items.forEach(item => {
            let div = document.createElement('div');
            div.className = 'draggable-item';
            div.textContent = item;
            div.draggable = true;
            
            // ドラッグ開始
            div.addEventListener('dragstart', (e) => {
                this.draggedElement = div;
                div.classList.add('dragging');
            });
            
            // ドラッグ終了
            div.addEventListener('dragend', (e) => {
                div.classList.remove('dragging');
                this.draggedElement = null;
            });
            
            this.container.appendChild(div);
        });
        
        // ドロップエリアの設定
        this.container.addEventListener('dragover', (e) => {
            e.preventDefault();
        });
        
        this.container.addEventListener('drop', (e) => {
            e.preventDefault();
            if (this.draggedElement) {
                this.container.appendChild(this.draggedElement);
            }
        });
    }
}

// 使用例
const dragDrop = new DragAndDrop('drag-drop-container');
```

## まとめ

- DOMはHTMLドキュメントをJavaScriptで操作するための仕組みです
- 要素の選択、内容の変更、属性の操作が可能です
- イベントリスナーでユーザーの操作に応答できます
- 動的に要素を作成・削除・移動できます
- TypeScriptでは型安全性を保ちながらDOM操作ができます

これでJavaScriptとTypeScriptの基礎的な内容を学びました。実際のプロジェクトでこれらの知識を活用してください。 