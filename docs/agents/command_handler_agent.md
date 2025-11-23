# コマンドハンドラ子エージェント

## 専門領域
IRCコマンドのパース、ディスパッチ、実行、およびエラーハンドリング

## 対象者
IRCコマンドの処理ロジックを実装したい方

---

## 1. コマンドハンドラの設計

### 1.1 アーキテクチャ

```
受信データ → メッセージパーサー → コマンドディスパッチャー → 個別コマンドハンドラー → レスポンス送信
```

**責務の分離**:
1. **パーサー**: IRCメッセージを構造体に変換
2. **ディスパッチャー**: コマンドを適切なハンドラーに振り分け
3. **ハンドラー**: 個別のコマンドロジックを実行
4. **バリデーター**: パラメータの検証

---

## 2. コマンドハンドラの実装

### 2.1 Command構造体

```cpp
struct Command {
    std::string prefix;
    std::string name;
    std::vector<std::string> params;
    Client* sender;

    Command() : sender(NULL) {}
};
```

### 2.2 CommandHandlerクラス

```cpp
class CommandHandler {
private:
    Server* server;

    // コマンドハンドラー関数のtypedef
    typedef void (CommandHandler::*CommandFunc)(Client*, const Command&);

    // コマンドマップ
    std::map<std::string, CommandFunc> command_map;

public:
    CommandHandler(Server* srv) : server(srv) {
        registerCommands();
    }

private:
    void registerCommands() {
        command_map["PASS"] = &CommandHandler::handlePass;
        command_map["NICK"] = &CommandHandler::handleNick;
        command_map["USER"] = &CommandHandler::handleUser;
        command_map["JOIN"] = &CommandHandler::handleJoin;
        command_map["PART"] = &CommandHandler::handlePart;
        command_map["PRIVMSG"] = &CommandHandler::handlePrivmsg;
        command_map["NOTICE"] = &CommandHandler::handleNotice;
        command_map["KICK"] = &CommandHandler::handleKick;
        command_map["INVITE"] = &CommandHandler::handleInvite;
        command_map["TOPIC"] = &CommandHandler::handleTopic;
        command_map["MODE"] = &CommandHandler::handleMode;
        command_map["QUIT"] = &CommandHandler::handleQuit;
        command_map["PING"] = &CommandHandler::handlePing;
        command_map["PONG"] = &CommandHandler::handlePong;
    }

public:
    void execute(Client* client, const Command& cmd) {
        // コマンドを大文字に変換（C++98）
        std::string upper_cmd = cmd.name;
        for (size_t i = 0; i < upper_cmd.length(); i++) {
            upper_cmd[i] = std::toupper(upper_cmd[i]);
        }

        // コマンドマップで検索
        std::map<std::string, CommandFunc>::iterator it =
            command_map.find(upper_cmd);

        if (it != command_map.end()) {
            // コマンドを実行
            (this->*(it->second))(client, cmd);
        } else {
            // 不明なコマンド
            sendError(client, ERR_UNKNOWNCOMMAND, upper_cmd,
                     "Unknown command");
        }
    }

private:
    // 以下、各コマンドハンドラーの実装...
    void handlePass(Client* client, const Command& cmd);
    void handleNick(Client* client, const Command& cmd);
    void handleUser(Client* client, const Command& cmd);
    void handleJoin(Client* client, const Command& cmd);
    void handlePart(Client* client, const Command& cmd);
    void handlePrivmsg(Client* client, const Command& cmd);
    void handleKick(Client* client, const Command& cmd);
    void handleInvite(Client* client, const Command& cmd);
    void handleTopic(Client* client, const Command& cmd);
    void handleMode(Client* client, const Command& cmd);
    void handleQuit(Client* client, const Command& cmd);
    void handlePing(Client* client, const Command& cmd);
    void handlePong(Client* client, const Command& cmd);
    void handleNotice(Client* client, const Command& cmd);

    void sendError(Client* client, int code,
                  const std::string& param,
                  const std::string& message);
};
```

---

## 3. 個別コマンドの実装

### 3.1 PASS - パスワード認証

```cpp
void CommandHandler::handlePass(Client* client, const Command& cmd) {
    // パラメータチェック
    if (cmd.params.empty()) {
        sendError(client, ERR_NEEDMOREPARAMS, "PASS",
                 "Not enough parameters");
        return;
    }

    // 既に登録済みか確認
    if (client->isRegistered()) {
        sendError(client, ERR_ALREADYREGISTRED, "",
                 "You may not reregister");
        return;
    }

    // パスワード検証
    const std::string& password = cmd.params[0];
    if (password == server->getPassword()) {
        client->setPasswordOk(true);
    } else {
        client->setPasswordOk(false);
        sendError(client, ERR_PASSWDMISMATCH, "",
                 "Password incorrect");
    }
}
```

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
    if (server->isNicknameInUse(new_nick)) {
        sendError(client, ERR_NICKNAMEINUSE, new_nick,
                 "Nickname is already in use");
        return;
    }

    // 古いニックネームを保存
    std::string old_nick = client->getNickname();

    // ニックネーム更新
    client->setNickname(new_nick);
    server->updateNickname(old_nick, new_nick, client);

    // ニックネーム変更通知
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
    // パラメータチェック
    if (cmd.params.size() < 4) {
        sendError(client, ERR_NEEDMOREPARAMS, "USER",
                 "Not enough parameters");
        return;
    }

    // 既に登録済みか確認
    if (client->isRegistered()) {
        sendError(client, ERR_ALREADYREGISTRED, "",
                 "You may not reregister");
        return;
    }

    // ユーザー情報設定
    client->setUsername(cmd.params[0]);
    client->setRealname(cmd.params[3]);

    // 登録チェック
    checkRegistration(client);
}

void CommandHandler::checkRegistration(Client* client) {
    // 登録条件: PASS成功、NICK設定、USER設定
    if (!client->isRegistered() &&
        client->isPasswordOk() &&
        !client->getNickname().empty() &&
        !client->getUsername().empty()) {

        client->setRegistered(true);

        // Welcomeメッセージ送信
        sendWelcome(client);
    }
}

void CommandHandler::sendWelcome(Client* client) {
    std::string nick = client->getNickname();

    // 001 RPL_WELCOME
    std::ostringstream msg;
    msg << ":server 001 " << nick << " :Welcome to the IRC Network "
        << nick << "!" << client->getUsername() << "@"
        << client->getHostname() << "\r\n";
    client->sendMessage(msg.str());

    // 002 RPL_YOURHOST
    msg.str("");
    msg << ":server 002 " << nick
        << " :Your host is server, running version 1.0\r\n";
    client->sendMessage(msg.str());

    // 003 RPL_CREATED
    msg.str("");
    msg << ":server 003 " << nick
        << " :This server was created 2025-01-01\r\n";
    client->sendMessage(msg.str());

    // 004 RPL_MYINFO
    msg.str("");
    msg << ":server 004 " << nick
        << " :server 1.0 o itkol\r\n";
    client->sendMessage(msg.str());
}
```

### 3.4 JOIN - チャンネル参加

```cpp
void CommandHandler::handleJoin(Client* client, const Command& cmd) {
    // 認証チェック
    if (!client->isRegistered()) {
        sendError(client, ERR_NOTREGISTERED, "",
                 "You have not registered");
        return;
    }

    // パラメータチェック
    if (cmd.params.empty()) {
        sendError(client, ERR_NEEDMOREPARAMS, "JOIN",
                 "Not enough parameters");
        return;
    }

    // チャンネル名とキーのパース
    std::vector<std::string> channels = split(cmd.params[0], ',');
    std::vector<std::string> keys;
    if (cmd.params.size() > 1) {
        keys = split(cmd.params[1], ',');
    }

    // 各チャンネルに参加
    for (size_t i = 0; i < channels.size(); i++) {
        std::string channel_name = channels[i];
        std::string key = (i < keys.size()) ? keys[i] : "";

        joinChannel(client, channel_name, key);
    }
}

void CommandHandler::joinChannel(Client* client,
                                 const std::string& channel_name,
                                 const std::string& key) {
    // チャンネル名検証
    if (!isValidChannelName(channel_name)) {
        sendError(client, ERR_NOSUCHCHANNEL, channel_name,
                 "No such channel");
        return;
    }

    // チャンネル取得または作成
    Channel* channel = server->getChannel(channel_name);
    bool is_new_channel = false;

    if (channel == NULL) {
        channel = server->createChannel(channel_name);
        is_new_channel = true;
    }

    // モードチェック
    if (!is_new_channel) {
        // invite-only チェック
        if (channel->hasMode('i') && !channel->isInvited(client)) {
            sendError(client, ERR_INVITEONLYCHAN, channel_name,
                     "Cannot join channel (+i)");
            return;
        }

        // キーチェック
        if (channel->hasMode('k')) {
            if (key != channel->getKey()) {
                sendError(client, ERR_BADCHANNELKEY, channel_name,
                         "Cannot join channel (+k)");
                return;
            }
        }

        // ユーザー数制限チェック
        if (channel->hasMode('l')) {
            if (channel->getMemberCount() >= channel->getLimit()) {
                sendError(client, ERR_CHANNELISFULL, channel_name,
                         "Cannot join channel (+l)");
                return;
            }
        }
    }

    // チャンネルに追加
    channel->addMember(client);
    client->addChannel(channel);

    // 新規チャンネルの場合、作成者をオペレーターに
    if (is_new_channel) {
        channel->addOperator(client);
    }

    // JOIN通知を全メンバーに送信
    std::string join_msg = ":" + client->getPrefix() +
                          " JOIN :" + channel_name + "\r\n";
    channel->broadcast(join_msg);

    // トピック送信
    if (channel->hasTopic()) {
        sendChannelTopic(client, channel);
    } else {
        sendNoTopic(client, channel_name);
    }

    // メンバーリスト送信
    sendNamesList(client, channel);
}

bool CommandHandler::isValidChannelName(const std::string& name) {
    if (name.empty() || name.length() > 50)
        return false;

    // # または & で始まる
    if (name[0] != '#' && name[0] != '&')
        return false;

    // スペース、コンマ、コロン禁止
    for (size_t i = 1; i < name.length(); i++) {
        char c = name[i];
        if (c == ' ' || c == ',' || c == ':')
            return false;
    }

    return true;
}
```

### 3.5 PRIVMSG - メッセージ送信

```cpp
void CommandHandler::handlePrivmsg(Client* client, const Command& cmd) {
    // 認証チェック
    if (!client->isRegistered()) {
        sendError(client, ERR_NOTREGISTERED, "",
                 "You have not registered");
        return;
    }

    // パラメータチェック
    if (cmd.params.empty()) {
        sendError(client, ERR_NORECIPIENT, "",
                 "No recipient given (PRIVMSG)");
        return;
    }

    if (cmd.params.size() < 2 || cmd.params[1].empty()) {
        sendError(client, ERR_NOTEXTTOSEND, "",
                 "No text to send");
        return;
    }

    const std::string& target = cmd.params[0];
    const std::string& message = cmd.params[1];

    // ターゲットがチャンネルかユーザーか判定
    if (target[0] == '#' || target[0] == '&') {
        // チャンネルへのメッセージ
        sendToChannel(client, target, message);
    } else {
        // ユーザーへのメッセージ
        sendToUser(client, target, message);
    }
}

void CommandHandler::sendToChannel(Client* client,
                                   const std::string& channel_name,
                                   const std::string& message) {
    Channel* channel = server->getChannel(channel_name);

    if (channel == NULL) {
        sendError(client, ERR_NOSUCHCHANNEL, channel_name,
                 "No such channel");
        return;
    }

    // チャンネルメンバーかチェック
    if (!channel->hasMember(client)) {
        sendError(client, ERR_CANNOTSENDTOCHAN, channel_name,
                 "Cannot send to channel");
        return;
    }

    // メッセージを作成
    std::string msg = ":" + client->getPrefix() +
                     " PRIVMSG " + channel_name +
                     " :" + message + "\r\n";

    // 送信者以外のメンバーに送信
    channel->broadcast(msg, client);
}

void CommandHandler::sendToUser(Client* client,
                                const std::string& nickname,
                                const std::string& message) {
    Client* target = server->getClientByNick(nickname);

    if (target == NULL) {
        sendError(client, ERR_NOSUCHNICK, nickname,
                 "No such nick/channel");
        return;
    }

    // メッセージを作成
    std::string msg = ":" + client->getPrefix() +
                     " PRIVMSG " + nickname +
                     " :" + message + "\r\n";

    // ターゲットに送信
    target->sendMessage(msg);
}
```

### 3.6 KICK - ユーザー追放

```cpp
void CommandHandler::handleKick(Client* client, const Command& cmd) {
    // 認証チェック
    if (!client->isRegistered()) {
        sendError(client, ERR_NOTREGISTERED, "",
                 "You have not registered");
        return;
    }

    // パラメータチェック
    if (cmd.params.size() < 2) {
        sendError(client, ERR_NEEDMOREPARAMS, "KICK",
                 "Not enough parameters");
        return;
    }

    const std::string& channel_name = cmd.params[0];
    const std::string& target_nick = cmd.params[1];
    std::string reason = (cmd.params.size() > 2) ?
                         cmd.params[2] : client->getNickname();

    // チャンネル存在チェック
    Channel* channel = server->getChannel(channel_name);
    if (channel == NULL) {
        sendError(client, ERR_NOSUCHCHANNEL, channel_name,
                 "No such channel");
        return;
    }

    // 自分がチャンネルメンバーかチェック
    if (!channel->hasMember(client)) {
        sendError(client, ERR_NOTONCHANNEL, channel_name,
                 "You're not on that channel");
        return;
    }

    // オペレーター権限チェック
    if (!channel->isOperator(client)) {
        sendError(client, ERR_CHANOPRIVSNEEDED, channel_name,
                 "You're not channel operator");
        return;
    }

    // ターゲットユーザー取得
    Client* target = server->getClientByNick(target_nick);
    if (target == NULL || !channel->hasMember(target)) {
        sendError(client, ERR_USERNOTINCHANNEL,
                 target_nick + " " + channel_name,
                 "They aren't on that channel");
        return;
    }

    // KICK通知を全メンバーに送信
    std::string kick_msg = ":" + client->getPrefix() +
                          " KICK " + channel_name + " " +
                          target_nick + " :" + reason + "\r\n";
    channel->broadcast(kick_msg);

    // ターゲットをチャンネルから削除
    channel->removeMember(target);
    target->removeChannel(channel);
}
```

### 3.7 MODE - モード変更

```cpp
void CommandHandler::handleMode(Client* client, const Command& cmd) {
    // 認証チェック
    if (!client->isRegistered()) {
        sendError(client, ERR_NOTREGISTERED, "",
                 "You have not registered");
        return;
    }

    // パラメータチェック
    if (cmd.params.empty()) {
        sendError(client, ERR_NEEDMOREPARAMS, "MODE",
                 "Not enough parameters");
        return;
    }

    const std::string& target = cmd.params[0];

    // チャンネルモードかユーザーモードか判定
    if (target[0] == '#' || target[0] == '&') {
        handleChannelMode(client, cmd);
    } else {
        handleUserMode(client, cmd);
    }
}

void CommandHandler::handleChannelMode(Client* client,
                                       const Command& cmd) {
    const std::string& channel_name = cmd.params[0];

    Channel* channel = server->getChannel(channel_name);
    if (channel == NULL) {
        sendError(client, ERR_NOSUCHCHANNEL, channel_name,
                 "No such channel");
        return;
    }

    // モード表示
    if (cmd.params.size() == 1) {
        sendChannelMode(client, channel);
        return;
    }

    // モード変更はオペレーターのみ
    if (!channel->isOperator(client)) {
        sendError(client, ERR_CHANOPRIVSNEEDED, channel_name,
                 "You're not channel operator");
        return;
    }

    const std::string& mode_string = cmd.params[1];
    size_t param_index = 2;
    bool adding = true;

    for (size_t i = 0; i < mode_string.length(); i++) {
        char c = mode_string[i];

        if (c == '+') {
            adding = true;
        } else if (c == '-') {
            adding = false;
        } else {
            // モード処理
            processChannelMode(client, channel, c, adding,
                             cmd.params, param_index);
        }
    }

    // MODE変更通知
    std::string mode_msg = ":" + client->getPrefix() +
                          " MODE " + channel_name + " " +
                          mode_string;

    // パラメータがあれば追加
    for (size_t i = 2; i < cmd.params.size(); i++) {
        mode_msg += " " + cmd.params[i];
    }
    mode_msg += "\r\n";

    channel->broadcast(mode_msg);
}

void CommandHandler::processChannelMode(Client* client,
                                       Channel* channel,
                                       char mode,
                                       bool adding,
                                       const std::vector<std::string>& params,
                                       size_t& param_index) {
    switch (mode) {
        case 'i':  // invite-only
            channel->setMode('i', adding);
            break;

        case 't':  // topic
            channel->setMode('t', adding);
            break;

        case 'k':  // key
            if (adding) {
                if (param_index < params.size()) {
                    channel->setKey(params[param_index++]);
                    channel->setMode('k', true);
                }
            } else {
                channel->setKey("");
                channel->setMode('k', false);
            }
            break;

        case 'o':  // operator
            if (param_index < params.size()) {
                std::string nick = params[param_index++];
                Client* target = server->getClientByNick(nick);

                if (target && channel->hasMember(target)) {
                    if (adding) {
                        channel->addOperator(target);
                    } else {
                        channel->removeOperator(target);
                    }
                }
            }
            break;

        case 'l':  // limit
            if (adding) {
                if (param_index < params.size()) {
                    int limit = std::atoi(params[param_index++].c_str());
                    channel->setLimit(limit);
                    channel->setMode('l', true);
                }
            } else {
                channel->setLimit(0);
                channel->setMode('l', false);
            }
            break;

        default:
            sendError(client, ERR_UNKNOWNMODE,
                     std::string(1, mode),
                     "is unknown mode char to me");
            break;
    }
}
```

---

## 4. ユーティリティ関数

### 4.1 文字列分割

```cpp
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
```

### 4.2 エラー送信

```cpp
void CommandHandler::sendError(Client* client, int code,
                              const std::string& param,
                              const std::string& message) {
    std::ostringstream oss;
    oss << ":server "
        << std::setw(3) << std::setfill('0') << code << " "
        << (client->getNickname().empty() ? "*" : client->getNickname())
        << " " << param << " :" << message << "\r\n";

    client->sendMessage(oss.str());
}
```

---

## 5. エラーコード定数

```cpp
// エラーコード
#define ERR_NOSUCHNICK 401
#define ERR_NOSUCHCHANNEL 403
#define ERR_CANNOTSENDTOCHAN 404
#define ERR_TOOMANYCHANNELS 405
#define ERR_NORECIPIENT 411
#define ERR_NOTEXTTOSEND 412
#define ERR_UNKNOWNCOMMAND 421
#define ERR_NONICKNAMEGIVEN 431
#define ERR_ERRONEUSNICKNAME 432
#define ERR_NICKNAMEINUSE 433
#define ERR_USERNOTINCHANNEL 441
#define ERR_NOTONCHANNEL 442
#define ERR_USERONCHANNEL 443
#define ERR_NOTREGISTERED 451
#define ERR_NEEDMOREPARAMS 461
#define ERR_ALREADYREGISTRED 462
#define ERR_PASSWDMISMATCH 464
#define ERR_CHANNELISFULL 471
#define ERR_UNKNOWNMODE 472
#define ERR_INVITEONLYCHAN 473
#define ERR_BADCHANNELKEY 475
#define ERR_CHANOPRIVSNEEDED 482

// 成功リプライ
#define RPL_WELCOME 001
#define RPL_YOURHOST 002
#define RPL_CREATED 003
#define RPL_MYINFO 004
#define RPL_NOTOPIC 331
#define RPL_TOPIC 332
#define RPL_NAMREPLY 353
#define RPL_ENDOFNAMES 366
```

---

## 6. チェックリスト

- [ ] コマンドマップでディスパッチ実装
- [ ] PASS/NICK/USER実装
- [ ] JOIN/PART実装
- [ ] PRIVMSG/NOTICE実装
- [ ] KICK/INVITE実装
- [ ] TOPIC/MODE実装
- [ ] PING/PONG実装
- [ ] 適切なエラーコードを返す
- [ ] パラメータ検証を実装
- [ ] 権限チェックを実装

---

## まとめ

コマンドハンドラの重要ポイント：

1. **コマンドマップ**: 効率的なディスパッチ
2. **パラメータ検証**: すべてのコマンドで必須
3. **権限チェック**: オペレーター限定コマンド
4. **エラーハンドリング**: 適切な数値リプライ
5. **ブロードキャスト**: チャンネルメンバーへの通知

**次に進む**: [チャンネル管理子エージェント](channel_management_agent.md)
