# ユーザー認証子エージェント

## 専門領域
IRCサーバーへの接続認証、ユーザー登録、セッション管理

## 対象者
ユーザー認証フローとセッション管理を実装したい方

---

## 1. 認証フローの概要

### 1.1 接続登録の流れ

```
クライアント接続
    ↓
1. PASS <password>  ← サーバーパスワード認証
    ↓
2. NICK <nickname>  ← ニックネーム設定
    ↓
3. USER <username> <hostname> <servername> <realname>
    ↓
認証完了判定
    ↓
Welcomeメッセージ送信（RPL_WELCOME）
    ↓
登録完了
```

**重要**: PASSは最初に実行する必要があります（NICK/USERの前）

---

## 2. Clientクラスの設計

### 2.1 認証状態の管理

```cpp
class Client {
private:
    int fd;
    std::string hostname;
    std::string nickname;
    std::string username;
    std::string realname;

    bool password_ok;      // PASS成功
    bool registered;       // 登録完了

    std::string recv_buffer;
    std::string send_buffer;

    std::vector<Channel*> channels;

public:
    Client(int client_fd, const std::string& host);
    ~Client();

    // ゲッター
    int getFd() const { return fd; }
    std::string getHostname() const { return hostname; }
    std::string getNickname() const { return nickname; }
    std::string getUsername() const { return username; }
    std::string getRealname() const { return realname; }

    bool isPasswordOk() const { return password_ok; }
    bool isRegistered() const { return registered; }

    // セッター
    void setNickname(const std::string& nick) { nickname = nick; }
    void setUsername(const std::string& user) { username = user; }
    void setRealname(const std::string& real) { realname = real; }
    void setPasswordOk(bool ok) { password_ok = ok; }
    void setRegistered(bool reg) { registered = reg; }

    // プレフィックス生成
    std::string getPrefix() const {
        return nickname + "!" + username + "@" + hostname;
    }

    // メッセージ送受信
    void sendMessage(const std::string& msg);
    void appendData(const char* data, size_t len);
    std::vector<std::string> extractMessages();

    // チャンネル管理
    void addChannel(Channel* channel);
    void removeChannel(Channel* channel);
    bool isInChannel(Channel* channel) const;
    std::vector<Channel*> getChannels() const { return channels; }
};
```

### 2.2 Clientクラスの実装

```cpp
Client::Client(int client_fd, const std::string& host)
    : fd(client_fd), hostname(host), nickname(""), username(""),
      realname(""), password_ok(false), registered(false) {
}

Client::~Client() {
    // チャンネルのクリーンアップは不要
    // (Channelオブジェクトはサーバーが管理)
}

void Client::sendMessage(const std::string& msg) {
    send_buffer += msg;
}

void Client::appendData(const char* data, size_t len) {
    recv_buffer.append(data, len);

    // バッファサイズ制限（DoS対策）
    if (recv_buffer.length() > 4096) {
        recv_buffer.clear();
        // エラー処理またはクライアント切断
    }
}

std::vector<std::string> Client::extractMessages() {
    std::vector<std::string> messages;
    size_t pos;

    while ((pos = recv_buffer.find("\r\n")) != std::string::npos) {
        std::string msg = recv_buffer.substr(0, pos + 2);
        recv_buffer.erase(0, pos + 2);
        messages.push_back(msg);
    }

    return messages;
}

void Client::addChannel(Channel* channel) {
    if (!isInChannel(channel)) {
        channels.push_back(channel);
    }
}

void Client::removeChannel(Channel* channel) {
    for (std::vector<Channel*>::iterator it = channels.begin();
         it != channels.end(); ++it) {
        if (*it == channel) {
            channels.erase(it);
            return;
        }
    }
}

bool Client::isInChannel(Channel* channel) const {
    for (std::vector<Channel*>::const_iterator it = channels.begin();
         it != channels.end(); ++it) {
        if (*it == channel)
            return true;
    }
    return false;
}
```

---

## 3. 認証コマンドの実装

### 3.1 PASS - パスワード認証

```cpp
void CommandHandler::handlePass(Client* client, const Command& cmd) {
    // 既に登録済みの場合
    if (client->isRegistered()) {
        sendError(client, ERR_ALREADYREGISTRED, "",
                 "You may not reregister");
        return;
    }

    // パラメータチェック
    if (cmd.params.empty()) {
        sendError(client, ERR_NEEDMOREPARAMS, "PASS",
                 "Not enough parameters");
        return;
    }

    const std::string& password = cmd.params[0];

    // パスワード検証
    if (password == server->getPassword()) {
        client->setPasswordOk(true);
        // 成功時は通常レスポンスなし
    } else {
        client->setPasswordOk(false);
        // エラーは登録完了時に送信（セキュリティ上の理由）
    }
}
```

**セキュリティのポイント**:
- パスワード不一致は即座にエラーを返さず、登録完了時にチェック
- タイミング攻撃を防ぐため

### 3.2 NICK - ニックネーム設定

```cpp
void CommandHandler::handleNick(Client* client, const Command& cmd) {
    // パラメータチェック
    if (cmd.params.empty()) {
        sendError(client, ERR_NONICKNAMEGIVEN, "",
                 "No nickname given");
        return;
    }

    const std::string& new_nick = cmd.params[0];

    // ニックネーム検証
    if (!isValidNickname(new_nick)) {
        sendError(client, ERR_ERRONEUSNICKNAME, new_nick,
                 "Erroneous nickname");
        return;
    }

    // 既存ニックネームチェック
    if (server->isNicknameInUse(new_nick) &&
        new_nick != client->getNickname()) {
        sendError(client, ERR_NICKNAMEINUSE, new_nick,
                 "Nickname is already in use");
        return;
    }

    // 古いニックネームを保存
    std::string old_nick = client->getNickname();

    // ニックネーム更新
    client->setNickname(new_nick);
    server->updateNickname(old_nick, new_nick, client);

    // ニックネーム変更通知（既に登録済みの場合）
    if (!old_nick.empty() && client->isRegistered()) {
        std::string msg = ":" + old_nick + "!" +
                         client->getUsername() + "@" +
                         client->getHostname() +
                         " NICK :" + new_nick + "\r\n";

        // 本人に送信
        client->sendMessage(msg);

        // 同じチャンネルのメンバーに送信
        server->broadcastToUserChannels(client, msg);
    }

    // 登録チェック
    checkRegistration(client);
}

bool CommandHandler::isValidNickname(const std::string& nick) {
    // 長さチェック
    if (nick.empty() || nick.length() > 9)
        return false;

    // 最初の文字は英字
    if (!std::isalpha(nick[0]))
        return false;

    // 残りは英数字、ハイフン、アンダースコア
    for (size_t i = 1; i < nick.length(); i++) {
        char c = nick[i];
        if (!std::isalnum(c) && c != '-' && c != '_')
            return false;
    }

    return true;
}
```

### 3.3 USER - ユーザー情報設定

```cpp
void CommandHandler::handleUser(Client* client, const Command& cmd) {
    // 既に登録済みの場合
    if (client->isRegistered()) {
        sendError(client, ERR_ALREADYREGISTRED, "",
                 "You may not reregister");
        return;
    }

    // パラメータチェック
    if (cmd.params.size() < 4) {
        sendError(client, ERR_NEEDMOREPARAMS, "USER",
                 "Not enough parameters");
        return;
    }

    // ユーザー情報設定
    // USER <username> <hostname> <servername> <realname>
    client->setUsername(cmd.params[0]);
    // cmd.params[1] と [2] は無視（現代のIRCでは使用されない）
    client->setRealname(cmd.params[3]);

    // 登録チェック
    checkRegistration(client);
}
```

### 3.4 登録完了チェック

```cpp
void CommandHandler::checkRegistration(Client* client) {
    // 既に登録済み
    if (client->isRegistered())
        return;

    // 登録条件の確認
    bool has_password = client->isPasswordOk();
    bool has_nick = !client->getNickname().empty();
    bool has_user = !client->getUsername().empty();

    // すべての条件を満たしているか
    if (!has_password || !has_nick || !has_user)
        return;

    // パスワード再チェック（遅延検証）
    if (!client->isPasswordOk()) {
        sendError(client, ERR_PASSWDMISMATCH, "",
                 "Password incorrect");
        // クライアントを切断
        server->disconnectClient(client);
        return;
    }

    // 登録完了
    client->setRegistered(true);

    // Welcomeメッセージ送信
    sendWelcome(client);
}
```

### 3.5 Welcomeメッセージ送信

```cpp
void CommandHandler::sendWelcome(Client* client) {
    std::string nick = client->getNickname();
    std::string user = client->getUsername();
    std::string host = client->getHostname();

    // 001 RPL_WELCOME
    std::ostringstream msg;
    msg << ":server 001 " << nick << " :Welcome to the IRC Network "
        << nick << "!" << user << "@" << host << "\r\n";
    client->sendMessage(msg.str());

    // 002 RPL_YOURHOST
    msg.str("");
    msg << ":server 002 " << nick
        << " :Your host is server, running version 1.0\r\n";
    client->sendMessage(msg.str());

    // 003 RPL_CREATED
    msg.str("");
    msg << ":server 003 " << nick
        << " :This server was created " << server->getCreationDate()
        << "\r\n";
    client->sendMessage(msg.str());

    // 004 RPL_MYINFO
    msg.str("");
    msg << ":server 004 " << nick
        << " server 1.0 o itkol\r\n";
    client->sendMessage(msg.str());
}
```

---

## 4. Serverクラスのユーザー管理

### 4.1 ニックネーム管理

```cpp
class Server {
private:
    std::map<std::string, Client*> clients_by_nick;
    std::vector<Client*> all_clients;

public:
    bool isNicknameInUse(const std::string& nick) const {
        return clients_by_nick.find(nick) != clients_by_nick.end();
    }

    Client* getClientByNick(const std::string& nick) {
        std::map<std::string, Client*>::iterator it =
            clients_by_nick.find(nick);

        if (it != clients_by_nick.end())
            return it->second;

        return NULL;
    }

    void updateNickname(const std::string& old_nick,
                       const std::string& new_nick,
                       Client* client) {
        // 古いニックネームを削除
        if (!old_nick.empty()) {
            clients_by_nick.erase(old_nick);
        }

        // 新しいニックネームを追加
        if (!new_nick.empty()) {
            clients_by_nick[new_nick] = client;
        }
    }

    void addClient(Client* client) {
        all_clients.push_back(client);
    }

    void removeClient(Client* client) {
        // ニックネームマップから削除
        std::string nick = client->getNickname();
        if (!nick.empty()) {
            clients_by_nick.erase(nick);
        }

        // all_clientsから削除
        for (std::vector<Client*>::iterator it = all_clients.begin();
             it != all_clients.end(); ++it) {
            if (*it == client) {
                all_clients.erase(it);
                break;
            }
        }
    }
};
```

### 4.2 クライアント切断処理

```cpp
void Server::disconnectClient(Client* client) {
    // QUITメッセージを同じチャンネルのメンバーに送信
    std::string quit_msg = ":" + client->getPrefix() +
                          " QUIT :Connection closed\r\n";

    broadcastToUserChannels(client, quit_msg);

    // すべてのチャンネルから削除
    std::vector<Channel*> channels = client->getChannels();
    for (std::vector<Channel*>::iterator it = channels.begin();
         it != channels.end(); ++it) {
        (*it)->removeMember(client);

        // チャンネルが空になったら削除
        if ((*it)->getMemberCount() == 0) {
            deleteChannel(*it);
        }
    }

    // クライアントを削除
    removeClient(client);

    // ソケットをクローズ
    close(client->getFd());

    // メモリ解放
    delete client;
}
```

---

## 5. タイムアウト管理

### 5.1 登録タイムアウト

接続後、一定時間内に登録しないクライアントを切断します。

```cpp
class Client {
private:
    time_t connect_time;

public:
    Client(int fd, const std::string& host)
        : fd(fd), hostname(host), connect_time(std::time(NULL)),
          password_ok(false), registered(false) {
    }

    time_t getConnectTime() const { return connect_time; }
};

class Server {
public:
    void checkTimeouts() {
        time_t now = std::time(NULL);
        const int REGISTRATION_TIMEOUT = 60;  // 60秒

        for (size_t i = 0; i < all_clients.size(); ) {
            Client* client = all_clients[i];

            // 未登録で60秒経過したクライアントを切断
            if (!client->isRegistered() &&
                (now - client->getConnectTime()) > REGISTRATION_TIMEOUT) {

                client->sendMessage(":server ERROR :Registration timeout\r\n");
                disconnectClient(client);
                // disconnectClientがvectorを変更するので++しない
            } else {
                ++i;
            }
        }
    }
};
```

### 5.2 PINGタイムアウト

定期的にPINGを送信し、応答がないクライアントを切断します。

```cpp
class Client {
private:
    time_t last_ping_time;
    time_t last_pong_time;

public:
    Client(int fd, const std::string& host)
        : fd(fd), hostname(host),
          last_ping_time(std::time(NULL)),
          last_pong_time(std::time(NULL)) {
    }

    void updatePingTime() { last_ping_time = std::time(NULL); }
    void updatePongTime() { last_pong_time = std::time(NULL); }

    time_t getLastPingTime() const { return last_ping_time; }
    time_t getLastPongTime() const { return last_pong_time; }
};

class Server {
public:
    void sendPings() {
        time_t now = std::time(NULL);
        const int PING_INTERVAL = 120;  // 120秒ごとにPING

        for (size_t i = 0; i < all_clients.size(); i++) {
            Client* client = all_clients[i];

            if (!client->isRegistered())
                continue;

            // 最後のPINGから120秒経過
            if ((now - client->getLastPingTime()) > PING_INTERVAL) {
                std::string ping_msg = ":server PING :server\r\n";
                client->sendMessage(ping_msg);
                client->updatePingTime();
            }
        }
    }

    void checkPingTimeouts() {
        time_t now = std::time(NULL);
        const int PONG_TIMEOUT = 180;  // 180秒

        for (size_t i = 0; i < all_clients.size(); ) {
            Client* client = all_clients[i];

            if (!client->isRegistered()) {
                ++i;
                continue;
            }

            // 最後のPONGから180秒経過
            if ((now - client->getLastPongTime()) > PONG_TIMEOUT) {
                client->sendMessage(":server ERROR :Ping timeout\r\n");
                disconnectClient(client);
                // disconnectClientがvectorを変更するので++しない
            } else {
                ++i;
            }
        }
    }
};

// PONGハンドラー
void CommandHandler::handlePong(Client* client, const Command& cmd) {
    client->updatePongTime();
}
```

---

## 6. セキュリティ考慮事項

### 6.1 DoS対策

```cpp
// バッファサイズ制限
void Client::appendData(const char* data, size_t len) {
    recv_buffer.append(data, len);

    // 最大4KB制限
    if (recv_buffer.length() > 4096) {
        recv_buffer.clear();
        // エラー送信または切断
    }
}

// 接続数制限
class Server {
private:
    static const int MAX_CLIENTS = 1000;

public:
    void acceptNewClient() {
        if (all_clients.size() >= MAX_CLIENTS) {
            int temp_fd = accept(server_fd, NULL, NULL);
            if (temp_fd >= 0) {
                std::string error = ":server ERROR :Server is full\r\n";
                send(temp_fd, error.c_str(), error.length(), 0);
                close(temp_fd);
            }
            return;
        }

        // 通常の接続処理
        // ...
    }
};
```

### 6.2 レート制限

```cpp
class Client {
private:
    std::vector<time_t> command_times;

public:
    bool checkRateLimit() {
        time_t now = std::time(NULL);
        const int MAX_COMMANDS_PER_SECOND = 5;

        // 古いタイムスタンプを削除
        while (!command_times.empty() &&
               (now - command_times.front()) > 1) {
            command_times.erase(command_times.begin());
        }

        // コマンド数チェック
        if (command_times.size() >= MAX_COMMANDS_PER_SECOND) {
            return false;  // レート制限超過
        }

        // 新しいタイムスタンプを追加
        command_times.push_back(now);
        return true;
    }
};
```

---

## 7. チェックリスト

- [ ] Clientクラス実装
- [ ] PASS認証実装
- [ ] NICK設定実装
- [ ] USER設定実装
- [ ] 登録完了判定実装
- [ ] Welcomeメッセージ送信
- [ ] ニックネーム重複チェック
- [ ] ニックネーム変更通知
- [ ] 登録タイムアウト実装
- [ ] PING/PONGタイムアウト実装
- [ ] DoS対策実装

---

## まとめ

ユーザー認証の重要ポイント：

1. **3段階認証**: PASS → NICK → USER
2. **遅延検証**: パスワードエラーは登録完了時に通知
3. **タイムアウト**: 登録タイムアウトとPINGタイムアウト
4. **セキュリティ**: DoS対策とレート制限
5. **状態管理**: 登録完了フラグで状態を追跡

**次に進む**: [C++98準拠子エージェント](cpp98_compliance_agent.md)
