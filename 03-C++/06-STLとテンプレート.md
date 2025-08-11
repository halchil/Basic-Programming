# 06-STLとテンプレート

## STL（Standard Template Library）とは

STLは、C++の標準ライブラリの一部で、汎用的なデータ構造とアルゴリズムを提供するテンプレートライブラリです。再利用可能で効率的なコードを書くことができます。

## テンプレートの基本

### 1. 関数テンプレート

```cpp
#include <iostream>
using namespace std;

// 関数テンプレート
template<typename T>
T max(T a, T b) {
    return (a > b) ? a : b;
}

// 複数の型パラメータを持つテンプレート
template<typename T1, typename T2>
void printPair(T1 first, T2 second) {
    cout << "First: " << first << ", Second: " << second << endl;
}

int main() {
    // 整数での使用
    cout << "max(5, 3): " << max(5, 3) << endl;
    
    // 浮動小数点数での使用
    cout << "max(3.14, 2.71): " << max(3.14, 2.71) << endl;
    
    // 文字列での使用
    cout << "max(\"apple\", \"banana\"): " << max("apple", "banana") << endl;
    
    // 複数型のテンプレート
    printPair(42, "Hello");
    printPair(3.14, 100);
    
    return 0;
}
```

### 2. クラステンプレート

```cpp
#include <iostream>
using namespace std;

// クラステンプレート
template<typename T>
class Stack {
private:
    T* data;
    int top;
    int capacity;
    
public:
    Stack(int size = 10) {
        capacity = size;
        data = new T[capacity];
        top = -1;
    }
    
    ~Stack() {
        delete[] data;
    }
    
    void push(T value) {
        if (top < capacity - 1) {
            data[++top] = value;
            cout << value << " をプッシュしました" << endl;
        } else {
            cout << "スタックが満杯です" << endl;
        }
    }
    
    T pop() {
        if (top >= 0) {
            T value = data[top--];
            cout << value << " をポップしました" << endl;
            return value;
        } else {
            cout << "スタックが空です" << endl;
            return T();
        }
    }
    
    bool isEmpty() {
        return top == -1;
    }
    
    int size() {
        return top + 1;
    }
};

int main() {
    // 整数のスタック
    Stack<int> intStack(5);
    intStack.push(10);
    intStack.push(20);
    intStack.push(30);
    
    cout << "スタックサイズ: " << intStack.size() << endl;
    
    while (!intStack.isEmpty()) {
        intStack.pop();
    }
    
    cout << endl;
    
    // 文字列のスタック
    Stack<string> stringStack(3);
    stringStack.push("Hello");
    stringStack.push("World");
    stringStack.push("C++");
    
    cout << "スタックサイズ: " << stringStack.size() << endl;
    
    while (!stringStack.isEmpty()) {
        stringStack.pop();
    }
    
    return 0;
}
```

## STLコンテナ

### 1. vector（動的配列）

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    // vectorの宣言と初期化
    vector<int> numbers = {5, 2, 8, 1, 9, 3};
    
    // 要素の追加
    numbers.push_back(7);
    numbers.push_back(4);
    
    // 要素の表示
    cout << "vectorの内容: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // サイズと容量
    cout << "サイズ: " << numbers.size() << endl;
    cout << "容量: " << numbers.capacity() << endl;
    
    // 要素へのアクセス
    cout << "最初の要素: " << numbers.front() << endl;
    cout << "最後の要素: " << numbers.back() << endl;
    cout << "3番目の要素: " << numbers[2] << endl;
    
    // ソート
    sort(numbers.begin(), numbers.end());
    cout << "ソート後: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // 要素の削除
    numbers.pop_back();
    cout << "最後の要素を削除後: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    return 0;
}
```

### 2. list（双方向リスト）

```cpp
#include <iostream>
#include <list>
using namespace std;

int main() {
    // listの宣言と初期化
    list<int> numbers = {1, 2, 3, 4, 5};
    
    // 要素の追加
    numbers.push_back(6);
    numbers.push_front(0);
    
    // 要素の表示
    cout << "listの内容: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // イテレータを使用した操作
    auto it = numbers.begin();
    advance(it, 3); // 3番目の位置に移動
    numbers.insert(it, 100);
    
    cout << "100を挿入後: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // 要素の削除
    numbers.remove(100);
    cout << "100を削除後: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    return 0;
}
```

### 3. map（連想配列）

```cpp
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main() {
    // mapの宣言と初期化
    map<string, int> scores;
    
    // 要素の追加
    scores["田中"] = 85;
    scores["佐藤"] = 92;
    scores["山田"] = 78;
    scores["鈴木"] = 96;
    
    // 要素の表示
    cout << "成績一覧:" << endl;
    for (const auto& pair : scores) {
        cout << pair.first << ": " << pair.second << "点" << endl;
    }
    
    // 要素の検索
    string name = "田中";
    auto it = scores.find(name);
    if (it != scores.end()) {
        cout << name << "の成績: " << it->second << "点" << endl;
    } else {
        cout << name << "は見つかりません" << endl;
    }
    
    // 要素の更新
    scores["田中"] = 90;
    cout << "更新後の" << name << "の成績: " << scores[name] << "点" << endl;
    
    // 要素の削除
    scores.erase("山田");
    cout << "山田を削除後の要素数: " << scores.size() << endl;
    
    return 0;
}
```

### 4. set（集合）

```cpp
#include <iostream>
#include <set>
using namespace std;

int main() {
    // setの宣言と初期化
    set<int> numbers = {5, 2, 8, 1, 9, 3, 5, 2}; // 重複は自動的に除去される
    
    // 要素の表示
    cout << "setの内容: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // 要素の追加
    numbers.insert(7);
    numbers.insert(4);
    
    cout << "要素追加後: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // 要素の検索
    int searchNum = 8;
    if (numbers.find(searchNum) != numbers.end()) {
        cout << searchNum << " が見つかりました" << endl;
    } else {
        cout << searchNum << " が見つかりません" << endl;
    }
    
    // 要素の削除
    numbers.erase(5);
    cout << "5を削除後: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    return 0;
}
```

## STLアルゴリズム

### 1. 基本的なアルゴリズム

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>
using namespace std;

int main() {
    vector<int> numbers = {5, 2, 8, 1, 9, 3, 7, 4, 6};
    
    cout << "元の配列: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // ソート
    sort(numbers.begin(), numbers.end());
    cout << "昇順ソート: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // 逆順ソート
    sort(numbers.begin(), numbers.end(), greater<int>());
    cout << "降順ソート: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // 逆順
    reverse(numbers.begin(), numbers.end());
    cout << "逆順: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // 合計
    int sum = accumulate(numbers.begin(), numbers.end(), 0);
    cout << "合計: " << sum << endl;
    
    // 最大値・最小値
    auto maxIt = max_element(numbers.begin(), numbers.end());
    auto minIt = min_element(numbers.begin(), numbers.end());
    cout << "最大値: " << *maxIt << endl;
    cout << "最小値: " << *minIt << endl;
    
    // 要素の検索
    int searchNum = 8;
    auto findIt = find(numbers.begin(), numbers.end(), searchNum);
    if (findIt != numbers.end()) {
        cout << searchNum << " は " << (findIt - numbers.begin()) << "番目にあります" << endl;
    } else {
        cout << searchNum << " は見つかりません" << endl;
    }
    
    return 0;
}
```

### 2. 条件付きアルゴリズム

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

// 偶数かどうかを判定する関数
bool isEven(int num) {
    return num % 2 == 0;
}

// 5より大きいかどうかを判定する関数
bool isGreaterThan5(int num) {
    return num > 5;
}

int main() {
    vector<int> numbers = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
    
    cout << "元の配列: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    // 偶数の数を数える
    int evenCount = count_if(numbers.begin(), numbers.end(), isEven);
    cout << "偶数の数: " << evenCount << endl;
    
    // 5より大きい数の数を数える
    int greaterThan5Count = count_if(numbers.begin(), numbers.end(), isGreaterThan5);
    cout << "5より大きい数の数: " << greaterThan5Count << endl;
    
    // 偶数のみを表示
    cout << "偶数: ";
    for (int num : numbers) {
        if (isEven(num)) {
            cout << num << " ";
        }
    }
    cout << endl;
    
    // 条件に合う要素を削除
    numbers.erase(remove_if(numbers.begin(), numbers.end(), isEven), numbers.end());
    cout << "偶数を削除後: ";
    for (int num : numbers) {
        cout << num << " ";
    }
    cout << endl;
    
    return 0;
}
```

## 演習問題

### 演習1: 関数テンプレート

```cpp
#include <iostream>
using namespace std;

// 以下の関数テンプレートを実装してください
// 1. 2つの値を交換する関数 swap
// 2. 配列の要素を表示する関数 printArray
// 3. 配列の要素の合計を計算する関数 sumArray

int main() {
    // 関数テンプレートをテストしてください
    
    return 0;
}
```

### 演習2: vectorの操作

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> numbers = {5, 2, 8, 1, 9, 3, 7, 4, 6};
    
    // 以下の操作を実装してください
    // 1. vectorの要素を昇順にソート
    // 2. 重複する要素を削除
    // 3. 偶数のみを抽出して新しいvectorを作成
    // 4. 各要素を2倍にする
    
    return 0;
}
```

### 演習3: mapの使用

```cpp
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main() {
    // 学生の成績を管理するmapを作成してください
    // 1. 複数の学生の成績を追加
    // 2. 平均点を計算
    // 3. 最高点の学生を表示
    // 4. 80点以上の学生を表示
    
    return 0;
}
```

### 演習4: クラステンプレート

```cpp
#include <iostream>
using namespace std;

// Queue（キュー）クラステンプレートを作成してください
// メンバ関数: enqueue（要素追加）、dequeue（要素削除）、isEmpty、size

int main() {
    // Queueクラスをテストしてください
    
    return 0;
}
```

## 確認テスト

以下の問題に答えてください：

1. テンプレートの利点を説明してください。
2. STLコンテナの種類を3つ挙げ、それぞれの特徴を説明してください。
3. vectorとlistの違いを説明してください。
4. mapとsetの違いを説明してください。
5. 以下のコードの出力結果を予想してください：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> v = {3, 1, 4, 1, 5, 9, 2, 6};
    sort(v.begin(), v.end());
    v.erase(unique(v.begin(), v.end()), v.end());
    
    for (int num : v) {
        cout << num << " ";
    }
    return 0;
}
```

## 実践例: 学生管理システム

```cpp
#include <iostream>
#include <vector>
#include <map>
#include <algorithm>
#include <string>
using namespace std;

// 学生クラス
class Student {
private:
    string name;
    int id;
    map<string, int> scores;
    
public:
    Student(string n, int i) : name(n), id(i) {}
    
    string getName() const { return name; }
    int getId() const { return id; }
    
    void addScore(string subject, int score) {
        scores[subject] = score;
    }
    
    int getScore(string subject) const {
        auto it = scores.find(subject);
        return (it != scores.end()) ? it->second : -1;
    }
    
    double getAverage() const {
        if (scores.empty()) return 0.0;
        
        int sum = 0;
        for (const auto& pair : scores) {
            sum += pair.second;
        }
        return static_cast<double>(sum) / scores.size();
    }
    
    void display() const {
        cout << "ID: " << id << ", 名前: " << name << endl;
        cout << "成績: ";
        for (const auto& pair : scores) {
            cout << pair.first << ":" << pair.second << "点 ";
        }
        cout << endl;
        cout << "平均点: " << getAverage() << "点" << endl;
        cout << "------------------------" << endl;
    }
};

// 学生管理クラス
class StudentManager {
private:
    vector<Student> students;
    
public:
    void addStudent(string name, int id) {
        students.emplace_back(name, id);
        cout << name << " を追加しました" << endl;
    }
    
    void addScore(int id, string subject, int score) {
        for (auto& student : students) {
            if (student.getId() == id) {
                student.addScore(subject, score);
                cout << "ID " << id << " の " << subject << " の成績を " << score << "点 に設定しました" << endl;
                return;
            }
        }
        cout << "ID " << id << " の学生が見つかりません" << endl;
    }
    
    void displayAllStudents() const {
        cout << "学生一覧:" << endl;
        cout << "================================" << endl;
        for (const auto& student : students) {
            student.display();
        }
    }
    
    void displayTopStudents(int count = 3) const {
        vector<Student> sortedStudents = students;
        sort(sortedStudents.begin(), sortedStudents.end(),
             [](const Student& a, const Student& b) {
                 return a.getAverage() > b.getAverage();
             });
        
        cout << "成績上位 " << count << "名:" << endl;
        cout << "================================" << endl;
        for (int i = 0; i < min(count, static_cast<int>(sortedStudents.size())); i++) {
            cout << (i + 1) << "位: ";
            sortedStudents[i].display();
        }
    }
    
    void searchStudent(int id) const {
        for (const auto& student : students) {
            if (student.getId() == id) {
                cout << "検索結果:" << endl;
                student.display();
                return;
            }
        }
        cout << "ID " << id << " の学生が見つかりません" << endl;
    }
    
    double getClassAverage() const {
        if (students.empty()) return 0.0;
        
        double sum = 0.0;
        for (const auto& student : students) {
            sum += student.getAverage();
        }
        return sum / students.size();
    }
};

int main() {
    StudentManager manager;
    
    // 学生を追加
    manager.addStudent("田中太郎", 1001);
    manager.addStudent("佐藤花子", 1002);
    manager.addStudent("山田次郎", 1003);
    manager.addStudent("鈴木美咲", 1004);
    
    cout << endl;
    
    // 成績を設定
    manager.addScore(1001, "数学", 85);
    manager.addScore(1001, "英語", 92);
    manager.addScore(1001, "国語", 78);
    
    manager.addScore(1002, "数学", 90);
    manager.addScore(1002, "英語", 88);
    manager.addScore(1002, "国語", 95);
    
    manager.addScore(1003, "数学", 75);
    manager.addScore(1003, "英語", 82);
    manager.addScore(1003, "国語", 80);
    
    manager.addScore(1004, "数学", 96);
    manager.addScore(1004, "英語", 85);
    manager.addScore(1004, "国語", 88);
    
    cout << endl;
    
    // 全学生を表示
    manager.displayAllStudents();
    
    cout << endl;
    
    // 成績上位者を表示
    manager.displayTopStudents(3);
    
    cout << endl;
    
    // 学生を検索
    manager.searchStudent(1002);
    
    cout << endl;
    
    // クラス平均を表示
    cout << "クラス平均: " << manager.getClassAverage() << "点" << endl;
    
    return 0;
}
```

この例では、STLコンテナ（vector、map）とアルゴリズム（sort、min）を活用して、実用的な学生管理システムを作成しています。テンプレートとSTLの組み合わせにより、型安全で効率的なコードを実現しています。 