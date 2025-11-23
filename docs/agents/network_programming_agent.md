# ネットワークプログラミング子エージェント

## 専門領域
TCP/IPネットワークプログラミングの基礎知識とソケットプログラミングの実装方法

## 対象者
ネットワークプログラミング初学者、IRCサーバー実装の基礎を学びたい方

---

## 1. TCP/IPの基礎

### 1.1 TCP/IPモデルの階層

```
アプリケーション層    | IRC, HTTP, FTP, SSH
トランスポート層      | TCP, UDP
インターネット層      | IP, ICMP
ネットワーク層        | Ethernet, Wi-Fi
```

**IRCサーバーで使用する層**:
- アプリケーション層: IRCプロトコル
- トランスポート層: TCP（信頼性のある通信）

### 1.2 TCPとUDPの違い

| 特徴 | TCP | UDP |
|------|-----|-----|
| 接続 | コネクション型 | コネクションレス |
| 信頼性 | 保証あり | 保証なし |
| 順序保証 | あり | なし |
| 速度 | 遅い | 速い |
| 用途 | Web, メール, **IRC** | ストリーミング, DNS |

**IRCでTCPを使う理由**:
- メッセージの確実な配信が必要
- メッセージの順序が重要
- 接続の維持が必要

### 1.3 IPアドレスとポート

**IPアドレス**: コンピュータの識別
- IPv4: `192.168.1.1`
- IPv6: `2001:0db8:85a3::8a2e:0370:7334`

**ポート番号**: アプリケーションの識別
- 範囲: 0-65535
- Well-known ports: 0-1023（例: HTTP=80, HTTPS=443）
- Registered ports: 1024-49151
- Dynamic ports: 49152-65535

**IRCの標準ポート**:
- 6667 (非暗号化)
- 6697 (SSL/TLS暗号化)

---

## 2. クライアント・サーバーモデル

### 2.1 基本概念

```
サーバー                     クライアント1
  |                             |
  |<--- 接続要求 --------------|
  |---- 接続確立 ------------->|
  |<--- データ送信 ------------|
  |---- データ受信 ----------->|
                           クライアント2
                                |
                    |<--- 接続要求 --|
                    |---- 接続確立 -->|
```

**サーバーの役割**:
1. 特定のポートで待機（リッスン）
2. クライアントからの接続を受け入れる
3. 複数のクライアントを同時に処理
4. データの中継と管理

**クライアントの役割**:
1. サーバーに接続
2. データの送受信
3. 接続の切断

### 2.2 IRCサーバーの動作フロー

```
1. サーバー起動
   ↓
2. ソケット作成
   ↓
3. ポートにバインド
   ↓
4. 接続待機（listen）
   ↓
5. クライアント接続受付（accept）
   ↓
6. データ送受信（send/recv）
   ↓
7. 接続終了（close）
```

---

## 3. ソケットプログラミング基礎

### 3.1 ソケットとは

ソケットは、ネットワーク通信のエンドポイント（端点）です。ファイルディスクリプタとして扱われ、ファイル操作と同様にread/writeできます。

**ソケットの種類**:
- **SOCK_STREAM**: TCP用（IRCで使用）
- **SOCK_DGRAM**: UDP用

### 3.2 必要なヘッダファイル（C++98）

```cpp
#include <sys/socket.h>    // socket, bind, listen, accept
#include <netinet/in.h>    // sockaddr_in, INADDR_ANY
#include <arpa/inet.h>     // inet_addr, inet_ntoa
#include <unistd.h>        // close, read, write
#include <fcntl.h>         // fcntl (ノンブロッキング設定用)
#include <poll.h>          // poll (多重化用)
// または
#include <sys/select.h>    // select (多重化用)
```

### 3.3 主要な関数

#### socket() - ソケット作成
```cpp
int socket(int domain, int type, int protocol);
```

**パラメータ**:
- `domain`: `AF_INET` (IPv4) または `AF_INET6` (IPv6)
- `type`: `SOCK_STREAM` (TCP)
- `protocol`: `0` (デフォルトプロトコル)

**使用例**:
```cpp
int server_fd = socket(AF_INET, SOCK_STREAM, 0);
if (server_fd < 0) {
    perror("socket failed");
    exit(EXIT_FAILURE);
}
```

#### bind() - ソケットをアドレスにバインド
```cpp
int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

**使用例**:
```cpp
struct sockaddr_in address;
address.sin_family = AF_INET;
address.sin_addr.s_addr = INADDR_ANY;  // すべてのインターフェースで待機
address.sin_port = htons(6667);        // ポート6667

if (bind(server_fd, (struct sockaddr *)&address, sizeof(address)) < 0) {
    perror("bind failed");
    exit(EXIT_FAILURE);
}
```

**重要な構造体**:
```cpp
struct sockaddr_in {
    short sin_family;        // AF_INET
    unsigned short sin_port; // ポート番号（ネットワークバイトオーダー）
    struct in_addr sin_addr; // IPアドレス
    char sin_zero[8];        // パディング
};
```

#### listen() - 接続待機
```cpp
int listen(int sockfd, int backlog);
```

**パラメータ**:
- `backlog`: 保留接続キューの最大長（通常10-128）

**使用例**:
```cpp
if (listen(server_fd, 10) < 0) {
    perror("listen failed");
    exit(EXIT_FAILURE);
}
```

#### accept() - 接続受け入れ
```cpp
int accept(int sockfd, struct sockaddr *addr, socklen_t *addrlen);
```

**使用例**:
```cpp
struct sockaddr_in client_address;
socklen_t client_len = sizeof(client_address);

int client_fd = accept(server_fd,
                       (struct sockaddr *)&client_address,
                       &client_len);
if (client_fd < 0) {
    perror("accept failed");
    // エラー処理
}

// クライアント情報の取得
char *client_ip = inet_ntoa(client_address.sin_addr);
int client_port = ntohs(client_address.sin_port);
printf("New connection from %s:%d\n", client_ip, client_port);
```

#### send() / recv() - データ送受信
```cpp
ssize_t send(int sockfd, const void *buf, size_t len, int flags);
ssize_t recv(int sockfd, void *buf, size_t len, int flags);
```

**使用例**:
```cpp
// 送信
const char *message = ":server 001 user :Welcome to the IRC Network\r\n";
ssize_t sent = send(client_fd, message, strlen(message), 0);
if (sent < 0) {
    perror("send failed");
}

// 受信
char buffer[512];
ssize_t received = recv(client_fd, buffer, sizeof(buffer) - 1, 0);
if (received < 0) {
    perror("recv failed");
} else if (received == 0) {
    // 接続が切断された
    printf("Connection closed by client\n");
} else {
    buffer[received] = '\0';  // NULL終端
    printf("Received: %s\n", buffer);
}
```

#### close() - 接続終了
```cpp
close(client_fd);
close(server_fd);
```

---

## 4. バイトオーダーの変換

ネットワーク通信では、バイトオーダー（エンディアン）の変換が必要です。

### 4.1 ホストバイトオーダー vs ネットワークバイトオーダー

- **ホストバイトオーダー**: CPUアーキテクチャ依存（リトルエンディアンまたはビッグエンディアン）
- **ネットワークバイトオーダー**: ビッグエンディアン（統一規格）

### 4.2 変換関数

```cpp
// Host TO Network Short (16ビット)
uint16_t htons(uint16_t hostshort);

// Host TO Network Long (32ビット)
uint32_t htonl(uint32_t hostlong);

// Network TO Host Short
uint16_t ntohs(uint16_t netshort);

// Network TO Host Long
uint32_t ntohl(uint32_t netlong);
```

**使用例**:
```cpp
// ポート番号の設定（ホスト → ネットワーク）
address.sin_port = htons(6667);

// クライアントポート番号の取得（ネットワーク → ホスト）
int client_port = ntohs(client_address.sin_port);
```

---

## 5. 簡単なエコーサーバーの実装例

以下は、C++98で実装した単純なTCPエコーサーバーです。IRCサーバーの基礎となります。

```cpp
#include <iostream>
#include <cstring>
#include <cstdlib>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <unistd.h>

#define PORT 6667
#define BUFFER_SIZE 512

int main() {
    int server_fd, client_fd;
    struct sockaddr_in server_addr, client_addr;
    socklen_t client_len;
    char buffer[BUFFER_SIZE];

    // 1. ソケット作成
    server_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (server_fd < 0) {
        perror("socket failed");
        exit(EXIT_FAILURE);
    }

    // ソケットオプション設定（アドレス再利用）
    int opt = 1;
    if (setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR,
                   &opt, sizeof(opt)) < 0) {
        perror("setsockopt failed");
        exit(EXIT_FAILURE);
    }

    // 2. アドレス構造体の設定
    std::memset(&server_addr, 0, sizeof(server_addr));
    server_addr.sin_family = AF_INET;
    server_addr.sin_addr.s_addr = INADDR_ANY;
    server_addr.sin_port = htons(PORT);

    // 3. バインド
    if (bind(server_fd, (struct sockaddr *)&server_addr,
             sizeof(server_addr)) < 0) {
        perror("bind failed");
        close(server_fd);
        exit(EXIT_FAILURE);
    }

    // 4. リッスン
    if (listen(server_fd, 10) < 0) {
        perror("listen failed");
        close(server_fd);
        exit(EXIT_FAILURE);
    }

    std::cout << "Server listening on port " << PORT << std::endl;

    // 5. 接続受け入れループ
    while (true) {
        client_len = sizeof(client_addr);
        client_fd = accept(server_fd, (struct sockaddr *)&client_addr,
                          &client_len);
        if (client_fd < 0) {
            perror("accept failed");
            continue;
        }

        // クライアント情報表示
        std::cout << "New connection from "
                  << inet_ntoa(client_addr.sin_addr) << ":"
                  << ntohs(client_addr.sin_port) << std::endl;

        // 6. データ受信とエコーバック
        while (true) {
            std::memset(buffer, 0, BUFFER_SIZE);
            ssize_t received = recv(client_fd, buffer, BUFFER_SIZE - 1, 0);

            if (received < 0) {
                perror("recv failed");
                break;
            } else if (received == 0) {
                std::cout << "Client disconnected" << std::endl;
                break;
            }

            buffer[received] = '\0';
            std::cout << "Received: " << buffer;

            // エコーバック
            if (send(client_fd, buffer, received, 0) < 0) {
                perror("send failed");
                break;
            }
        }

        // 7. クライアント接続終了
        close(client_fd);
    }

    // 8. サーバーソケット終了
    close(server_fd);
    return 0;
}
```

### コンパイルと実行

```bash
# コンパイル
g++ -Wall -Wextra -Werror -std=c++98 echo_server.cpp -o echo_server

# 実行
./echo_server

# 別のターミナルでテスト
telnet localhost 6667
# または
nc localhost 6667
```

---

## 6. エラーハンドリング

### 6.1 主要なエラーコード

```cpp
#include <errno.h>

// エラーチェックとメッセージ表示
if (recv(client_fd, buffer, size, 0) < 0) {
    switch (errno) {
        case EWOULDBLOCK:  // ノンブロッキングで読み取るデータなし
            // 後で再試行
            break;
        case ECONNRESET:   // 接続がリセットされた
            std::cerr << "Connection reset by peer" << std::endl;
            break;
        case ETIMEDOUT:    // タイムアウト
            std::cerr << "Connection timed out" << std::endl;
            break;
        default:
            perror("recv failed");
            break;
    }
}
```

### 6.2 エラーハンドリングのベストプラクティス

1. **すべてのシステムコールをチェック**
   ```cpp
   if (socket() < 0) { /* エラー処理 */ }
   if (bind() < 0) { /* エラー処理 */ }
   if (listen() < 0) { /* エラー処理 */ }
   ```

2. **リソースのクリーンアップ**
   ```cpp
   if (error) {
       close(client_fd);
       return;
   }
   ```

3. **詳細なログ出力**
   ```cpp
   std::cerr << "Error in accept(): " << strerror(errno) << std::endl;
   ```

---

## 7. ソケットオプション

### 7.1 SO_REUSEADDR - アドレス再利用

サーバー再起動時に「Address already in use」エラーを防ぎます。

```cpp
int opt = 1;
if (setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR,
               &opt, sizeof(opt)) < 0) {
    perror("setsockopt SO_REUSEADDR failed");
}
```

### 7.2 SO_REUSEPORT - ポート再利用（Linux 3.9+）

```cpp
int opt = 1;
if (setsockopt(server_fd, SOL_SOCKET, SO_REUSEPORT,
               &opt, sizeof(opt)) < 0) {
    perror("setsockopt SO_REUSEPORT failed");
}
```

### 7.3 SO_KEEPALIVE - キープアライブ

接続の生存確認を有効にします。

```cpp
int opt = 1;
if (setsockopt(client_fd, SOL_SOCKET, SO_KEEPALIVE,
               &opt, sizeof(opt)) < 0) {
    perror("setsockopt SO_KEEPALIVE failed");
}
```

### 7.4 TCP_NODELAY - Nagleアルゴリズム無効化

小さなパケットを即座に送信します（IRCに有用）。

```cpp
#include <netinet/tcp.h>

int opt = 1;
if (setsockopt(client_fd, IPPROTO_TCP, TCP_NODELAY,
               &opt, sizeof(opt)) < 0) {
    perror("setsockopt TCP_NODELAY failed");
}
```

---

## 8. よくある問題とトラブルシューティング

### 問題1: bind failed: Address already in use

**原因**: 前回のサーバープロセスが終了したが、ポートがまだ解放されていない

**解決策**:
```cpp
int opt = 1;
setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR, &opt, sizeof(opt));
```

または待機（通常1-2分）

### 問題2: Connection refused

**原因**: サーバーが起動していない、またはファイアウォールがブロック

**確認方法**:
```bash
# サーバーが待機しているか確認
netstat -tuln | grep 6667
# または
lsof -i :6667
```

### 問題3: Broken pipe

**原因**: クライアントが接続を切断した後にデータを送信しようとした

**解決策**:
```cpp
// 送信前に接続状態を確認
if (send(client_fd, buffer, size, MSG_NOSIGNAL) < 0) {
    if (errno == EPIPE) {
        // クライアントが切断済み
        close(client_fd);
    }
}
```

### 問題4: Too many open files

**原因**: ファイルディスクリプタの上限に達した

**確認方法**:
```bash
ulimit -n
```

**解決策**:
```bash
# 一時的に上限を増やす
ulimit -n 4096

# または /etc/security/limits.conf で永続的に設定
```

---

## 9. 学習チェックリスト

- [ ] TCP/IPモデルの各層を説明できる
- [ ] TCPとUDPの違いを理解している
- [ ] ソケットの概念を理解している
- [ ] socket(), bind(), listen(), accept()の役割を説明できる
- [ ] バイトオーダー変換の必要性を理解している
- [ ] エコーサーバーを実装できる
- [ ] 主要なソケットオプションを設定できる
- [ ] エラーハンドリングができる

---

## 10. 次のステップ

ネットワークプログラミングの基礎を理解したら、次のステップに進みます：

1. **ノンブロッキングI/Oの学習**
   - 参照: [ソケット/ノンブロッキングI/O子エージェント](socket_io_agent.md)

2. **IRCプロトコルの理解**
   - 参照: [IRCプロトコル子エージェント](irc_protocol_agent.md)

3. **実際のIRCサーバー実装**
   - 参照: [親エージェント - フェーズ2](../irc_server_guide.md#フェーズ2-サーバーの基本実装)

---

## 11. 参考資料

### 書籍
- "UNIX Network Programming" by W. Richard Stevens
- "TCP/IP Illustrated" by W. Richard Stevens

### オンラインリソース
- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
- [Linux Socket Programming](https://man7.org/linux/man-pages/man7/socket.7.html)

### マニュアルページ
```bash
man socket
man bind
man listen
man accept
man send
man recv
```

---

## まとめ

このエージェントでは、IRCサーバー実装に必要なネットワークプログラミングの基礎を学びました。重要なポイント：

1. **TCP/IP**: IRCはTCPを使用する信頼性のあるプロトコル
2. **ソケット**: ネットワーク通信のエンドポイント
3. **基本フロー**: socket → bind → listen → accept → send/recv → close
4. **エラーハンドリング**: すべてのシステムコールでエラーチェックが必須
5. **ソケットオプション**: SO_REUSEADDRなどで柔軟な設定が可能

次は、複数クライアントを効率的に処理するためのノンブロッキングI/Oを学習します。
