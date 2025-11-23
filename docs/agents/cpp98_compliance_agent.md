# C++98準拠子エージェント

## 専門領域
C++98規格の制約、使用可能な機能、コーディングベストプラクティス

## 対象者
C++98でft_ircを実装したい方、C++11以降の機能を使わずに実装する方法を学びたい方

---

## 1. C++98とは

### 1.1 概要

**C++98** (ISO/IEC 14882:1998) は、C++の最初の標準化規格です。

**制定年**: 1998年
**特徴**: C++11以降の多くの便利な機能がない

**ft_ircでC++98を使う理由**:
- 42schoolの課題要件
- 古い環境との互換性
- 基本的なC++スキルの習得

---

## 2. 使用禁止の機能（C++11以降）

### 2.1 C++11の機能（使用不可）

| 機能 | 例 | C++98での代替 |
|------|-----|--------------|
| auto型推論 | `auto x = 5;` | 明示的な型宣言 |
| nullptr | `ptr = nullptr;` | `ptr = NULL;` |
| ラムダ式 | `[](int x){ return x*2; }` | 関数オブジェクトまたは関数ポインタ |
| 範囲for | `for (auto& x : vec)` | イテレータ使用 |
| override/final | `virtual void f() override;` | コメントで明示 |
| スマートポインタ | `std::unique_ptr<T>` | 生ポインタ + RAII |
| std::array | `std::array<int, 5>` | C配列または `std::vector` |
| 右辺値参照 | `T&&` | コピー |
| 初期化リスト | `vector<int> v{1,2,3};` | `push_back()` |
| constexpr | `constexpr int x = 5;` | `const` または `#define` |
| static_assert | `static_assert(...)` | ランタイムassert |

### 2.2 禁止機能の例

```cpp
// ❌ C++11以降（使用不可）
auto it = map.begin();
for (auto& item : vector) { }
std::unique_ptr<Client> client(new Client());
vector<int> v{1, 2, 3};

// ✅ C++98（使用可能）
std::map<std::string, int>::iterator it = map.begin();
for (std::vector<int>::iterator it = vector.begin();
     it != vector.end(); ++it) { }
Client* client = new Client();
std::vector<int> v;
v.push_back(1);
v.push_back(2);
v.push_back(3);
```

---

## 3. C++98で使用可能な機能

### 3.1 STLコンテナ

| コンテナ | 用途 | 例 |
|---------|------|-----|
| `std::vector<T>` | 動的配列 | クライアントリスト |
| `std::map<K, V>` | キー・バリューペア | ニックネーム→クライアント |
| `std::string` | 文字列 | メッセージ、ニックネーム |
| `std::list<T>` | 双方向リスト | 頻繁な挿入/削除 |
| `std::set<T>` | 重複なし集合 | ユニークな要素 |
| `std::deque<T>` | 両端キュー | FIFO/LIFO |
| `std::pair<T1, T2>` | 2要素のペア | マップの要素 |

### 3.2 STLアルゴリズム

```cpp
#include <algorithm>

std::vector<int> vec;
vec.push_back(3);
vec.push_back(1);
vec.push_back(2);

// ソート
std::sort(vec.begin(), vec.end());

// 検索
std::vector<int>::iterator it = std::find(vec.begin(), vec.end(), 2);
if (it != vec.end()) {
    // 見つかった
}

// 削除
vec.erase(std::remove(vec.begin(), vec.end(), 1), vec.end());

// 変換
std::transform(vec.begin(), vec.end(), vec.begin(), std::negate<int>());
```

### 3.3 イテレータ

```cpp
// vector のイテレート
std::vector<Client*> clients;
for (std::vector<Client*>::iterator it = clients.begin();
     it != clients.end(); ++it) {
    Client* client = *it;
    client->sendMessage("Hello\r\n");
}

// map のイテレート
std::map<std::string, Client*> clients_by_nick;
for (std::map<std::string, Client*>::iterator it = clients_by_nick.begin();
     it != clients_by_nick.end(); ++it) {
    std::string nick = it->first;
    Client* client = it->second;
}

// const_iterator（読み取り専用）
for (std::vector<Client*>::const_iterator it = clients.begin();
     it != clients.end(); ++it) {
    // *it は const Client*
}
```

---

## 4. C++98での実装パターン

### 4.1 型推論の代替

```cpp
// ❌ C++11
auto it = map.find("key");

// ✅ C++98
std::map<std::string, int>::iterator it = map.find("key");

// ✅ C++98 (typedefで簡略化)
typedef std::map<std::string, int> StringIntMap;
StringIntMap::iterator it = map.find("key");
```

### 4.2 範囲forの代替

```cpp
std::vector<int> vec;

// ❌ C++11
for (int x : vec) {
    std::cout << x << std::endl;
}

// ✅ C++98
for (std::vector<int>::iterator it = vec.begin();
     it != vec.end(); ++it) {
    std::cout << *it << std::endl;
}

// ✅ C++98 (インデックスアクセス)
for (size_t i = 0; i < vec.size(); i++) {
    std::cout << vec[i] << std::endl;
}
```

### 4.3 初期化リストの代替

```cpp
// ❌ C++11
std::vector<int> vec{1, 2, 3};

// ✅ C++98
std::vector<int> vec;
vec.push_back(1);
vec.push_back(2);
vec.push_back(3);

// ✅ C++98 (配列を使った初期化)
int arr[] = {1, 2, 3};
std::vector<int> vec(arr, arr + 3);
```

### 4.4 nullptrの代替

```cpp
// ❌ C++11
Client* client = nullptr;

// ✅ C++98
Client* client = NULL;

// または
Client* client = 0;
```

### 4.5 ラムダ式の代替

```cpp
// ❌ C++11
std::sort(vec.begin(), vec.end(),
         [](int a, int b) { return a > b; });

// ✅ C++98 (関数オブジェクト)
struct GreaterThan {
    bool operator()(int a, int b) const {
        return a > b;
    }
};

std::sort(vec.begin(), vec.end(), GreaterThan());

// ✅ C++98 (関数ポインタ)
bool greaterThan(int a, int b) {
    return a > b;
}

std::sort(vec.begin(), vec.end(), greaterThan);
```

---

## 5. メモリ管理（C++98）

### 5.1 スマートポインタの代替

C++98には `std::unique_ptr` や `std::shared_ptr` がありません。

**代替案**:
1. **RAIIパターン**: クラスのデストラクタでリソース解放
2. **手動管理**: new/deleteを明示的に管理

```cpp
// ✅ C++98 (RAIIパターン)
class ClientManager {
private:
    std::vector<Client*> clients;

public:
    ~ClientManager() {
        // デストラクタですべてのクライアントを削除
        for (std::vector<Client*>::iterator it = clients.begin();
             it != clients.end(); ++it) {
            delete *it;
        }
        clients.clear();
    }

    void addClient(Client* client) {
        clients.push_back(client);
    }

    void removeClient(Client* client) {
        for (std::vector<Client*>::iterator it = clients.begin();
             it != clients.end(); ++it) {
            if (*it == client) {
                delete *it;
                clients.erase(it);
                return;
            }
        }
    }
};
```

### 5.2 メモリリーク防止

```cpp
// ❌ メモリリーク
Client* client = new Client(fd);
if (error) {
    return;  // メモリリーク！
}
delete client;

// ✅ 適切なエラーハンドリング
Client* client = new Client(fd);
if (error) {
    delete client;
    return;
}
delete client;

// ✅ 例外安全（RAIIクラス使用）
class ClientGuard {
private:
    Client* client;
public:
    ClientGuard(Client* c) : client(c) {}
    ~ClientGuard() { delete client; }
    Client* get() { return client; }
    Client* release() {
        Client* tmp = client;
        client = NULL;
        return tmp;
    }
};

ClientGuard guard(new Client(fd));
if (error) {
    return;  // ClientGuardのデストラクタが自動的にdeleteする
}
Client* client = guard.release();  // 所有権を移譲
```

---

## 6. 文字列操作（C++98）

### 6.1 std::string の基本

```cpp
#include <string>
#include <sstream>

std::string str = "Hello, World!";

// 長さ
size_t len = str.length();  // または str.size()

// 部分文字列
std::string sub = str.substr(0, 5);  // "Hello"

// 検索
size_t pos = str.find("World");
if (pos != std::string::npos) {
    // 見つかった
}

// 連結
str += " How are you?";
std::string result = str + " Fine!";

// 削除
str.erase(0, 7);  // "World!"

// 挿入
str.insert(0, "Hello, ");  // "Hello, World!"

// 置換
str.replace(0, 5, "Hi");  // "Hi, World!"
```

### 6.2 文字列分割（C++98）

```cpp
#include <sstream>
#include <vector>

std::vector<std::string> split(const std::string& str, char delimiter) {
    std::vector<std::string> tokens;
    std::string token;
    std::istringstream token_stream(str);

    while (std::getline(token_stream, token, delimiter)) {
        if (!token.empty()) {
            tokens.push_back(token);
        }
    }

    return tokens;
}

// 使用例
std::string line = "apple,banana,orange";
std::vector<std::string> fruits = split(line, ',');
```

### 6.3 数値変換（C++98）

```cpp
#include <sstream>
#include <cstdlib>

// 文字列 → 整数
int num = std::atoi("123");

// 文字列 → 整数（エラーチェック付き）
std::string str = "456";
std::istringstream iss(str);
int num;
if (!(iss >> num)) {
    // 変換失敗
}

// 整数 → 文字列
int num = 789;
std::ostringstream oss;
oss << num;
std::string str = oss.str();  // "789"
```

---

## 7. コンパイルとデバッグ

### 7.1 コンパイラオプション

```makefile
CXX = c++
CXXFLAGS = -Wall -Wextra -Werror -std=c++98

# C++98準拠チェック
$(CXX) $(CXXFLAGS) -pedantic -o ircserv src/*.cpp
```

**重要なフラグ**:
- `-std=c++98`: C++98標準に準拠
- `-Wall -Wextra -Werror`: すべての警告をエラーとして扱う
- `-pedantic`: 厳密な規格準拠をチェック

### 7.2 Valgrindでメモリリークチェック

```bash
# コンパイル（デバッグシンボル付き）
g++ -g -std=c++98 -o ircserv src/*.cpp

# Valgrind実行
valgrind --leak-check=full --show-leak-kinds=all ./ircserv 6667 password

# 期待される出力
# LEAK SUMMARY:
#    definitely lost: 0 bytes in 0 blocks
```

---

## 8. C++98のベストプラクティス

### 8.1 const正しさ

```cpp
class Client {
private:
    std::string nickname;

public:
    // const メンバ関数（オブジェクトを変更しない）
    std::string getNickname() const { return nickname; }
    int getFd() const { return fd; }

    // 非const メンバ関数（オブジェクトを変更する）
    void setNickname(const std::string& nick) { nickname = nick; }
};

// const参照（コピーを避ける）
void sendMessage(const std::string& message);

// const ポインタ
void processClient(const Client* client);
```

### 8.2 初期化リストの使用

```cpp
// ❌ コンストラクタ本体で初期化
Client::Client(int fd, const std::string& host) {
    this->fd = fd;           // 代入（非効率）
    this->hostname = host;   // 代入（非効率）
}

// ✅ 初期化リストで初期化
Client::Client(int fd, const std::string& host)
    : fd(fd), hostname(host) {  // 初期化（効率的）
}
```

### 8.3 仮想デストラクタ

```cpp
class Base {
public:
    virtual ~Base() {}  // 仮想デストラクタ（必須）
};

class Derived : public Base {
public:
    ~Derived() {}
};

// 正しくデストラクタが呼ばれる
Base* obj = new Derived();
delete obj;  // Derived::~Derived() → Base::~Base()
```

### 8.4 コピーコンストラクタと代入演算子

```cpp
class Client {
private:
    int fd;
    std::string* data;

public:
    // コピーコンストラクタ
    Client(const Client& other) : fd(other.fd) {
        if (other.data) {
            data = new std::string(*other.data);
        } else {
            data = NULL;
        }
    }

    // 代入演算子
    Client& operator=(const Client& other) {
        if (this != &other) {  // 自己代入チェック
            delete data;
            fd = other.fd;
            if (other.data) {
                data = new std::string(*other.data);
            } else {
                data = NULL;
            }
        }
        return *this;
    }

    ~Client() {
        delete data;
    }
};

// または、コピーを禁止
class Client {
private:
    Client(const Client&);              // 宣言のみ（定義なし）
    Client& operator=(const Client&);   // 宣言のみ（定義なし）
};
```

---

## 9. よくある間違い

### 9.1 C++11機能の誤用

```cpp
// ❌
auto it = vec.begin();

// ✅
std::vector<int>::iterator it = vec.begin();
```

### 9.2 イテレータの無効化

```cpp
// ❌ イテレータ無効化
std::vector<int> vec;
for (std::vector<int>::iterator it = vec.begin();
     it != vec.end(); ++it) {
    vec.push_back(10);  // イテレータが無効化される！
}

// ✅ インデックスを使用
for (size_t i = 0; i < vec.size(); i++) {
    vec.push_back(10);  // OK（ただし無限ループ）
}
```

### 9.3 文字列の終端チェック

```cpp
// ❌ 範囲外アクセス
std::string str = "Hello";
char c = str[10];  // 未定義動作

// ✅ at()でチェック
try {
    char c = str.at(10);
} catch (const std::out_of_range& e) {
    // エラー処理
}

// ✅ 範囲チェック
if (10 < str.length()) {
    char c = str[10];
}
```

---

## 10. チェックリスト

- [ ] C++11以降の機能を使用していない
- [ ] すべてのnewに対応するdeleteがある
- [ ] Valgrindでメモリリークなし
- [ ] イテレータを正しく使用
- [ ] const正しさを保っている
- [ ] 仮想デストラクタを適切に使用
- [ ] `-std=c++98`でコンパイル成功
- [ ] `-Wall -Wextra -Werror`で警告なし

---

## まとめ

C++98準拠の重要ポイント：

1. **使用禁止機能**: auto, nullptr, ラムダ式, 範囲for, スマートポインタ
2. **STL活用**: vector, map, string, イテレータ
3. **メモリ管理**: RAIIパターンで手動管理
4. **文字列操作**: std::string, std::ostringstream
5. **コンパイル**: `-std=c++98 -Wall -Wextra -Werror`

**次に進む**: [親エージェント - 実装開始](../irc_server_guide.md)
