# ソケット/ノンブロッキングI/O子エージェント

## 専門領域
ノンブロッキングI/Oと多重化（poll/select/epoll/kqueue）による複数クライアント同時処理

## 対象者
複数のクライアントを効率的に処理するノンブロッキングサーバーの実装方法を学びたい方

---

## 1. ブロッキング vs ノンブロッキング

### 1.1 ブロッキングI/O（同期I/O）

**問題点**: 1つの操作が完了するまで処理が停止

```cpp
// ブロッキングaccept - クライアント接続まで待機
int client_fd = accept(server_fd, ...);  // ここでブロック

// ブロッキングrecv - データ受信まで待機
recv(client_fd, buffer, size, 0);  // ここでブロック
```

**結果**:
- 1クライアントしか処理できない
- 他のクライアントが待たされる
- スケーラビリティがない

### 1.2 ノンブロッキングI/O（非同期I/O）

**利点**: 操作が即座に戻り、複数のソケットを処理可能

```cpp
// ノンブロッキングモードに設定
fcntl(fd, F_SETFL, O_NONBLOCK);

// accept/recvが即座に戻る
int result = recv(client_fd, buffer, size, 0);
if (result < 0 && errno == EWOULDBLOCK) {
    // データがまだ到着していない - OK
}
```

**結果**:
- 複数のクライアントを同時処理
- 効率的なリソース使用
- スケーラブルなサーバー

---

## 2. ノンブロッキングモードの設定

### 2.1 fcntl()を使用

```cpp
#include <fcntl.h>

int setNonBlocking(int fd) {
    int flags = fcntl(fd, F_GETFL, 0);
    if (flags == -1) {
        perror("fcntl F_GETFL");
        return -1;
    }

    flags |= O_NONBLOCK;
    if (fcntl(fd, F_SETFL, flags) == -1) {
        perror("fcntl F_SETFL");
        return -1;
    }

    return 0;
}

// 使用例
int server_fd = socket(AF_INET, SOCK_STREAM, 0);
setNonBlocking(server_fd);

int client_fd = accept(server_fd, NULL, NULL);
if (client_fd >= 0) {
    setNonBlocking(client_fd);
}
```

### 2.2 ノンブロッキング操作の処理

```cpp
ssize_t result = recv(client_fd, buffer, size, 0);

if (result < 0) {
    if (errno == EWOULDBLOCK || errno == EAGAIN) {
        // データがまだない - 正常
        return;
    } else {
        // 実際のエラー
        perror("recv");
        close(client_fd);
    }
} else if (result == 0) {
    // 接続が切断された
    std::cout << "Client disconnected" << std::endl;
    close(client_fd);
} else {
    // データを受信した
    processData(buffer, result);
}
```

---

## 3. I/O多重化

複数のソケットを効率的に監視する方法。

### 3.1 select()

**最も古い方法**（POSIX準拠）

**制約**:
- ファイルディスクリプタの最大数: 1024（FD_SETSIZE）
- 毎回fd_setを再構築する必要がある
- O(n)の時間複雑度

```cpp
#include <sys/select.h>

void selectExample() {
    fd_set read_fds, write_fds;
    int max_fd = server_fd;

    while (true) {
        // fd_setの初期化（毎回必要）
        FD_ZERO(&read_fds);
        FD_ZERO(&write_fds);

        // サーバーソケットを監視
        FD_SET(server_fd, &read_fds);

        // すべてのクライアントソケットを監視
        for (size_t i = 0; i < clients.size(); i++) {
            int fd = clients[i].getFd();
            FD_SET(fd, &read_fds);
            if (fd > max_fd)
                max_fd = fd;
        }

        // タイムアウト設定（NULL = 無限待機）
        struct timeval timeout;
        timeout.tv_sec = 5;
        timeout.tv_usec = 0;

        // select呼び出し
        int activity = select(max_fd + 1, &read_fds, &write_fds,
                             NULL, &timeout);

        if (activity < 0) {
            perror("select");
            break;
        }

        // 新規接続チェック
        if (FD_ISSET(server_fd, &read_fds)) {
            int client_fd = accept(server_fd, NULL, NULL);
            if (client_fd >= 0) {
                setNonBlocking(client_fd);
                clients.push_back(Client(client_fd));
            }
        }

        // 既存クライアントのデータチェック
        for (size_t i = 0; i < clients.size(); i++) {
            int fd = clients[i].getFd();
            if (FD_ISSET(fd, &read_fds)) {
                handleClientData(clients[i]);
            }
        }
    }
}
```

### 3.2 poll() **（推奨）**

**利点**:
- ファイルディスクリプタ数の制限なし
- 構造体を再利用可能
- よりクリーンなAPI

**ft_ircに最適**

```cpp
#include <poll.h>
#include <vector>

class Server {
private:
    int server_fd;
    std::vector<struct pollfd> poll_fds;
    std::vector<Client*> clients;

public:
    void run() {
        // サーバーソケットをpoll配列に追加
        struct pollfd server_pollfd;
        server_pollfd.fd = server_fd;
        server_pollfd.events = POLLIN;  // 読み取り可能イベント
        server_pollfd.revents = 0;
        poll_fds.push_back(server_pollfd);

        while (true) {
            // poll呼び出し（-1 = タイムアウトなし）
            int poll_count = poll(&poll_fds[0], poll_fds.size(), -1);

            if (poll_count < 0) {
                perror("poll");
                break;
            }

            // イベントを処理
            for (size_t i = 0; i < poll_fds.size(); i++) {
                if (poll_fds[i].revents == 0)
                    continue;

                // エラーチェック
                if (poll_fds[i].revents & (POLLERR | POLLHUP | POLLNVAL)) {
                    if (i == 0) {
                        // サーバーソケットエラー
                        std::cerr << "Server socket error" << std::endl;
                        return;
                    } else {
                        // クライアントソケットエラー
                        handleClientDisconnect(i);
                        continue;
                    }
                }

                // 読み取り可能イベント
                if (poll_fds[i].revents & POLLIN) {
                    if (i == 0) {
                        // サーバーソケット: 新規接続
                        acceptNewClient();
                    } else {
                        // クライアントソケット: データ受信
                        handleClientData(i - 1);
                    }
                }

                // 書き込み可能イベント
                if (poll_fds[i].revents & POLLOUT) {
                    handleClientWrite(i - 1);
                }
            }
        }
    }

private:
    void acceptNewClient() {
        struct sockaddr_in client_addr;
        socklen_t client_len = sizeof(client_addr);

        int client_fd = accept(server_fd,
                              (struct sockaddr*)&client_addr,
                              &client_len);

        if (client_fd < 0) {
            if (errno != EWOULDBLOCK && errno != EAGAIN)
                perror("accept");
            return;
        }

        // ノンブロッキングに設定
        setNonBlocking(client_fd);

        // クライアントを追加
        Client* client = new Client(client_fd);
        clients.push_back(client);

        // pollfd構造体を追加
        struct pollfd client_pollfd;
        client_pollfd.fd = client_fd;
        client_pollfd.events = POLLIN;  // 最初は読み取りのみ
        client_pollfd.revents = 0;
        poll_fds.push_back(client_pollfd);

        std::cout << "New client connected: fd=" << client_fd << std::endl;
    }

    void handleClientData(size_t client_index) {
        Client* client = clients[client_index];
        char buffer[512];

        ssize_t received = recv(client->getFd(), buffer,
                               sizeof(buffer) - 1, 0);

        if (received < 0) {
            if (errno != EWOULDBLOCK && errno != EAGAIN) {
                perror("recv");
                handleClientDisconnect(client_index + 1);
            }
            return;
        }

        if (received == 0) {
            // クライアントが切断
            std::cout << "Client disconnected: fd="
                     << client->getFd() << std::endl;
            handleClientDisconnect(client_index + 1);
            return;
        }

        // データを処理
        buffer[received] = '\0';
        client->appendData(buffer, received);
    }

    void handleClientDisconnect(size_t poll_index) {
        size_t client_index = poll_index - 1;

        // ソケットをクローズ
        close(clients[client_index]->getFd());

        // クライアントを削除
        delete clients[client_index];
        clients.erase(clients.begin() + client_index);

        // pollfd配列から削除
        poll_fds.erase(poll_fds.begin() + poll_index);
    }

    void handleClientWrite(size_t client_index) {
        Client* client = clients[client_index];

        // 送信待ちデータがあれば送信
        if (client->hasPendingData()) {
            client->flushData();
        }
    }
};
```

### 3.3 epoll()（Linux専用）

**最も効率的**（Linux 2.6+）

**利点**:
- O(1)の時間複雑度
- 大量の接続に最適（数千〜数万）
- エッジトリガーとレベルトリガー

**欠点**:
- Linuxのみ（移植性が低い）

```cpp
#include <sys/epoll.h>

class Server {
private:
    int server_fd;
    int epoll_fd;
    std::map<int, Client*> clients;

public:
    void run() {
        // epollインスタンス作成
        epoll_fd = epoll_create1(0);
        if (epoll_fd < 0) {
            perror("epoll_create1");
            return;
        }

        // サーバーソケットを追加
        struct epoll_event event;
        event.events = EPOLLIN;  // 読み取り可能イベント
        event.data.fd = server_fd;

        if (epoll_ctl(epoll_fd, EPOLL_CTL_ADD, server_fd, &event) < 0) {
            perror("epoll_ctl");
            close(epoll_fd);
            return;
        }

        struct epoll_event events[MAX_EVENTS];

        while (true) {
            // epoll_wait（-1 = タイムアウトなし）
            int nfds = epoll_wait(epoll_fd, events, MAX_EVENTS, -1);

            if (nfds < 0) {
                perror("epoll_wait");
                break;
            }

            // イベント処理
            for (int i = 0; i < nfds; i++) {
                int fd = events[i].data.fd;

                // エラーチェック
                if (events[i].events & (EPOLLERR | EPOLLHUP)) {
                    if (fd == server_fd) {
                        std::cerr << "Server socket error" << std::endl;
                        return;
                    } else {
                        handleClientDisconnect(fd);
                        continue;
                    }
                }

                // 新規接続
                if (fd == server_fd) {
                    acceptNewClient();
                }
                // データ受信
                else if (events[i].events & EPOLLIN) {
                    handleClientData(fd);
                }
                // データ送信
                else if (events[i].events & EPOLLOUT) {
                    handleClientWrite(fd);
                }
            }
        }

        close(epoll_fd);
    }

private:
    void acceptNewClient() {
        int client_fd = accept(server_fd, NULL, NULL);
        if (client_fd < 0) {
            if (errno != EWOULDBLOCK && errno != EAGAIN)
                perror("accept");
            return;
        }

        setNonBlocking(client_fd);

        // epollに追加
        struct epoll_event event;
        event.events = EPOLLIN | EPOLLET;  // エッジトリガー
        event.data.fd = client_fd;

        if (epoll_ctl(epoll_fd, EPOLL_CTL_ADD, client_fd, &event) < 0) {
            perror("epoll_ctl");
            close(client_fd);
            return;
        }

        clients[client_fd] = new Client(client_fd);
        std::cout << "New client: fd=" << client_fd << std::endl;
    }

    void handleClientData(int fd) {
        Client* client = clients[fd];
        char buffer[512];

        while (true) {  // エッジトリガーのため、すべて読み取る
            ssize_t received = recv(fd, buffer, sizeof(buffer) - 1, 0);

            if (received < 0) {
                if (errno == EWOULDBLOCK || errno == EAGAIN)
                    break;  // すべて読み取った
                perror("recv");
                handleClientDisconnect(fd);
                return;
            }

            if (received == 0) {
                handleClientDisconnect(fd);
                return;
            }

            buffer[received] = '\0';
            client->appendData(buffer, received);
        }
    }

    void handleClientDisconnect(int fd) {
        epoll_ctl(epoll_fd, EPOLL_CTL_DEL, fd, NULL);
        close(fd);
        delete clients[fd];
        clients.erase(fd);
    }

    void handleClientWrite(int fd) {
        clients[fd]->flushData();

        // 送信完了後、書き込みイベントを無効化
        struct epoll_event event;
        event.events = EPOLLIN | EPOLLET;
        event.data.fd = fd;
        epoll_ctl(epoll_fd, EPOLL_CTL_MOD, fd, &event);
    }
};
```

### 3.4 kqueue()（BSD/macOS専用）

**BSD系で効率的**

```cpp
#include <sys/event.h>

int kq = kqueue();

struct kevent change_event;
EV_SET(&change_event, server_fd, EVFILT_READ, EV_ADD, 0, 0, NULL);

struct kevent event;
int nev = kevent(kq, &change_event, 1, &event, 1, NULL);
```

---

## 4. 比較とft_ircでの推奨

| 方法 | 最大FD | 効率 | 移植性 | 推奨度 |
|------|--------|------|--------|--------|
| select() | 1024 | 低 | 高 | △ |
| **poll()** | 無制限 | 中 | **高** | **◎** |
| epoll() | 無制限 | 高 | 低（Linux） | ○ |
| kqueue() | 無制限 | 高 | 低（BSD） | ○ |

**ft_ircでの推奨**: **poll()**
- 理由: 移植性が高く、中規模接続に十分な性能

---

## 5. 完全なpoll()実装例（C++98）

```cpp
#include <iostream>
#include <vector>
#include <map>
#include <cstring>
#include <cerrno>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <unistd.h>
#include <fcntl.h>
#include <poll.h>

class Client {
private:
    int fd;
    std::string read_buffer;
    std::string write_buffer;

public:
    Client(int client_fd) : fd(client_fd) {}

    int getFd() const { return fd; }

    void appendData(const char* data, size_t len) {
        read_buffer.append(data, len);
    }

    void queueWrite(const std::string& data) {
        write_buffer += data;
    }

    bool hasPendingWrite() const {
        return !write_buffer.empty();
    }

    ssize_t flushWrite() {
        if (write_buffer.empty())
            return 0;

        ssize_t sent = send(fd, write_buffer.c_str(),
                           write_buffer.length(), 0);

        if (sent > 0) {
            write_buffer.erase(0, sent);
        }

        return sent;
    }

    std::string getReadBuffer() const {
        return read_buffer;
    }

    void clearReadBuffer() {
        read_buffer.clear();
    }
};

class Server {
private:
    int server_fd;
    int port;
    std::vector<struct pollfd> poll_fds;
    std::map<int, Client*> clients;

    static int setNonBlocking(int fd) {
        int flags = fcntl(fd, F_GETFL, 0);
        if (flags == -1)
            return -1;
        return fcntl(fd, F_SETFL, flags | O_NONBLOCK);
    }

public:
    Server(int port) : server_fd(-1), port(port) {}

    ~Server() {
        cleanup();
    }

    bool initialize() {
        // ソケット作成
        server_fd = socket(AF_INET, SOCK_STREAM, 0);
        if (server_fd < 0) {
            perror("socket");
            return false;
        }

        // SO_REUSEADDR設定
        int opt = 1;
        if (setsockopt(server_fd, SOL_SOCKET, SO_REUSEADDR,
                      &opt, sizeof(opt)) < 0) {
            perror("setsockopt");
            close(server_fd);
            return false;
        }

        // ノンブロッキング設定
        if (setNonBlocking(server_fd) < 0) {
            perror("fcntl");
            close(server_fd);
            return false;
        }

        // バインド
        struct sockaddr_in addr;
        std::memset(&addr, 0, sizeof(addr));
        addr.sin_family = AF_INET;
        addr.sin_addr.s_addr = INADDR_ANY;
        addr.sin_port = htons(port);

        if (bind(server_fd, (struct sockaddr*)&addr, sizeof(addr)) < 0) {
            perror("bind");
            close(server_fd);
            return false;
        }

        // リッスン
        if (listen(server_fd, 10) < 0) {
            perror("listen");
            close(server_fd);
            return false;
        }

        // poll配列にサーバーソケットを追加
        struct pollfd server_pollfd;
        server_pollfd.fd = server_fd;
        server_pollfd.events = POLLIN;
        server_pollfd.revents = 0;
        poll_fds.push_back(server_pollfd);

        std::cout << "Server listening on port " << port << std::endl;
        return true;
    }

    void run() {
        while (true) {
            int poll_count = poll(&poll_fds[0], poll_fds.size(), -1);

            if (poll_count < 0) {
                perror("poll");
                break;
            }

            // 逆順で処理（削除時のインデックスずれ対策）
            for (int i = poll_fds.size() - 1; i >= 0; i--) {
                if (poll_fds[i].revents == 0)
                    continue;

                // エラーまたは切断
                if (poll_fds[i].revents & (POLLERR | POLLHUP | POLLNVAL)) {
                    if (i != 0) {  // クライアント
                        removeClient(i);
                    }
                    continue;
                }

                // 読み取り可能
                if (poll_fds[i].revents & POLLIN) {
                    if (i == 0) {
                        acceptNewClient();
                    } else {
                        handleClientRead(i);
                    }
                }

                // 書き込み可能
                if (poll_fds[i].revents & POLLOUT) {
                    if (i != 0) {
                        handleClientWrite(i);
                    }
                }
            }
        }
    }

private:
    void acceptNewClient() {
        struct sockaddr_in client_addr;
        socklen_t client_len = sizeof(client_addr);

        int client_fd = accept(server_fd,
                              (struct sockaddr*)&client_addr,
                              &client_len);

        if (client_fd < 0) {
            if (errno != EWOULDBLOCK && errno != EAGAIN)
                perror("accept");
            return;
        }

        setNonBlocking(client_fd);

        Client* client = new Client(client_fd);
        clients[client_fd] = client;

        struct pollfd client_pollfd;
        client_pollfd.fd = client_fd;
        client_pollfd.events = POLLIN;
        client_pollfd.revents = 0;
        poll_fds.push_back(client_pollfd);

        std::cout << "New client connected: fd=" << client_fd
                  << " from " << inet_ntoa(client_addr.sin_addr)
                  << ":" << ntohs(client_addr.sin_port) << std::endl;
    }

    void handleClientRead(int poll_index) {
        int fd = poll_fds[poll_index].fd;
        Client* client = clients[fd];
        char buffer[512];

        ssize_t received = recv(fd, buffer, sizeof(buffer) - 1, 0);

        if (received < 0) {
            if (errno != EWOULDBLOCK && errno != EAGAIN) {
                perror("recv");
                removeClient(poll_index);
            }
            return;
        }

        if (received == 0) {
            std::cout << "Client disconnected: fd=" << fd << std::endl;
            removeClient(poll_index);
            return;
        }

        buffer[received] = '\0';
        client->appendData(buffer, received);

        // エコーバック（テスト用）
        client->queueWrite(std::string(buffer, received));

        // 書き込みイベントを有効化
        poll_fds[poll_index].events |= POLLOUT;
    }

    void handleClientWrite(int poll_index) {
        int fd = poll_fds[poll_index].fd;
        Client* client = clients[fd];

        ssize_t sent = client->flushWrite();

        if (sent < 0) {
            if (errno != EWOULDBLOCK && errno != EAGAIN) {
                perror("send");
                removeClient(poll_index);
            }
            return;
        }

        // 送信完了したら書き込みイベントを無効化
        if (!client->hasPendingWrite()) {
            poll_fds[poll_index].events &= ~POLLOUT;
        }
    }

    void removeClient(int poll_index) {
        int fd = poll_fds[poll_index].fd;

        close(fd);
        delete clients[fd];
        clients.erase(fd);
        poll_fds.erase(poll_fds.begin() + poll_index);
    }

    void cleanup() {
        for (std::map<int, Client*>::iterator it = clients.begin();
             it != clients.end(); ++it) {
            close(it->first);
            delete it->second;
        }
        clients.clear();

        if (server_fd >= 0) {
            close(server_fd);
        }
    }
};

int main(int argc, char* argv[]) {
    if (argc != 2) {
        std::cerr << "Usage: " << argv[0] << " <port>" << std::endl;
        return 1;
    }

    int port = std::atoi(argv[1]);
    Server server(port);

    if (!server.initialize()) {
        return 1;
    }

    server.run();
    return 0;
}
```

---

## 6. ベストプラクティス

### 6.1 送信バッファリング

```cpp
class Client {
private:
    std::string send_buffer;

public:
    void queueMessage(const std::string& msg) {
        send_buffer += msg;
        if (send_buffer.substr(send_buffer.length() - 2) != "\r\n")
            send_buffer += "\r\n";
    }

    void flush(int poll_index, std::vector<struct pollfd>& poll_fds) {
        if (send_buffer.empty())
            return;

        ssize_t sent = send(fd, send_buffer.c_str(),
                           send_buffer.length(), 0);

        if (sent > 0) {
            send_buffer.erase(0, sent);
        }

        // まだ送信するデータがあればPOLLOUTを有効化
        if (!send_buffer.empty()) {
            poll_fds[poll_index].events |= POLLOUT;
        } else {
            poll_fds[poll_index].events &= ~POLLOUT;
        }
    }
};
```

### 6.2 受信バッファリング

```cpp
class Client {
private:
    std::string recv_buffer;

public:
    void appendData(const char* data, size_t len) {
        recv_buffer.append(data, len);

        // バッファサイズ制限（DoS対策）
        if (recv_buffer.length() > 4096) {
            recv_buffer.clear();
            // エラー処理
        }
    }

    std::vector<std::string> extractMessages() {
        std::vector<std::string> messages;
        size_t pos;

        while ((pos = recv_buffer.find("\r\n")) != std::string::npos) {
            std::string msg = recv_buffer.substr(0, pos + 2);
            recv_buffer.erase(0, pos + 2);
            messages.push_back(msg);
        }

        return messages;
    }
};
```

---

## 7. エラーハンドリング

```cpp
void handlePollEvents(int poll_index) {
    short revents = poll_fds[poll_index].revents;

    // エラーチェック
    if (revents & POLLERR) {
        std::cerr << "Poll error on fd " << poll_fds[poll_index].fd
                  << std::endl;
        removeClient(poll_index);
        return;
    }

    // 切断検出
    if (revents & POLLHUP) {
        std::cout << "Client hung up: fd " << poll_fds[poll_index].fd
                  << std::endl;
        removeClient(poll_index);
        return;
    }

    // 無効なFD
    if (revents & POLLNVAL) {
        std::cerr << "Invalid fd " << poll_fds[poll_index].fd
                  << std::endl;
        removeClient(poll_index);
        return;
    }
}
```

---

## 8. チェックリスト

- [ ] すべてのソケットをノンブロッキングに設定
- [ ] poll()で複数ソケットを監視
- [ ] EWOULDBLOCK/EAGAINエラーを適切に処理
- [ ] 送信バッファリングを実装
- [ ] 受信バッファリングを実装
- [ ] POLLINイベントで読み取り処理
- [ ] POLLOUTイベントで書き込み処理
- [ ] POLLERR/POLLHUP/POLLNVALを処理
- [ ] クライアント切断時にリソースを適切に解放

---

## 9. 参考資料

### マニュアルページ
```bash
man fcntl
man poll
man select
man epoll
man kqueue
```

### オンラインリソース
- [The C10K problem](http://www.kegel.com/c10k.html)
- [poll() tutorial](https://www.ibm.com/docs/en/i/7.3?topic=designs-using-poll-instead-select)

---

## まとめ

ノンブロッキングI/Oの重要ポイント：

1. **ノンブロッキングモード**: fcntl()でO_NONBLOCKを設定
2. **poll()**: 複数ソケットの効率的な監視（ft_ircに推奨）
3. **イベント駆動**: POLLIN/POLLOUTイベントに応じて処理
4. **バッファリング**: 送受信データを適切にバッファリング
5. **エラーハンドリング**: EWOULDBLOCK/EAGAINとPOLLERR/POLLHUPを処理

次は、受信したデータをIRCコマンドとして解析し処理する方法を学びます。

**次に進む**: [コマンドハンドラ子エージェント](command_handler_agent.md)
