# チャンネル管理子エージェント

## 専門領域
IRCチャンネルの作成、管理、モード制御、メンバー管理

## 対象者
チャンネル機能の実装方法を学びたい方

---

## 1. Channelクラスの設計

### 1.1 基本構造

```cpp
class Channel {
private:
    std::string name;
    std::string topic;
    std::string topic_setter;
    time_t topic_time;
    std::string key;  // パスワード (+k)
    int limit;        // ユーザー数制限 (+l)
    std::string modes;  // チャンネルモード文字列

    std::vector<Client*> members;
    std::vector<Client*> operators;
    std::vector<Client*> invited_users;

public:
    Channel(const std::string& name);
    ~Channel();

    // ゲッター
    std::string getName() const { return name; }
    std::string getTopic() const { return topic; }
    std::string getKey() const { return key; }
    int getLimit() const { return limit; }
    size_t getMemberCount() const { return members.size(); }

    // メンバー管理
    void addMember(Client* client);
    void removeMember(Client* client);
    bool hasMember(Client* client) const;
    std::vector<Client*> getMembers() const { return members; }

    // オペレーター管理
    void addOperator(Client* client);
    void removeOperator(Client* client);
    bool isOperator(Client* client) const;

    // 招待管理
    void addInvite(Client* client);
    void removeInvite(Client* client);
    bool isInvited(Client* client) const;

    // トピック管理
    void setTopic(const std::string& topic, Client* setter);
    bool hasTopic() const { return !topic.empty(); }

    // モード管理
    void setMode(char mode, bool enable);
    bool hasMode(char mode) const;
    void setKey(const std::string& key);
    void setLimit(int limit);

    // ブロードキャスト
    void broadcast(const std::string& message);
    void broadcast(const std::string& message, Client* exclude);
};
```

---

## 2. Channelクラスの実装

### 2.1 コンストラクタとデストラクタ

```cpp
Channel::Channel(const std::string& channel_name)
    : name(channel_name), topic(""), topic_setter(""),
      topic_time(0), key(""), limit(0), modes("") {
}

Channel::~Channel() {
    // メンバーのクリーンアップは不要
    // (Clientオブジェクトはサーバーが管理)
}
```

### 2.2 メンバー管理

```cpp
void Channel::addMember(Client* client) {
    // 既に存在するかチェック
    if (hasMember(client))
        return;

    members.push_back(client);
}

void Channel::removeMember(Client* client) {
    // メンバーから削除
    for (std::vector<Client*>::iterator it = members.begin();
         it != members.end(); ++it) {
        if (*it == client) {
            members.erase(it);
            break;
        }
    }

    // オペレーターからも削除
    removeOperator(client);

    // 招待リストからも削除
    removeInvite(client);
}

bool Channel::hasMember(Client* client) const {
    for (std::vector<Client*>::const_iterator it = members.begin();
         it != members.end(); ++it) {
        if (*it == client)
            return true;
    }
    return false;
}
```

### 2.3 オペレーター管理

```cpp
void Channel::addOperator(Client* client) {
    // 既に存在するかチェック
    if (isOperator(client))
        return;

    operators.push_back(client);
}

void Channel::removeOperator(Client* client) {
    for (std::vector<Client*>::iterator it = operators.begin();
         it != operators.end(); ++it) {
        if (*it == client) {
            operators.erase(it);
            return;
        }
    }
}

bool Channel::isOperator(Client* client) const {
    for (std::vector<Client*>::const_iterator it = operators.begin();
         it != operators.end(); ++it) {
        if (*it == client)
            return true;
    }
    return false;
}
```

### 2.4 招待管理

```cpp
void Channel::addInvite(Client* client) {
    if (isInvited(client))
        return;

    invited_users.push_back(client);
}

void Channel::removeInvite(Client* client) {
    for (std::vector<Client*>::iterator it = invited_users.begin();
         it != invited_users.end(); ++it) {
        if (*it == client) {
            invited_users.erase(it);
            return;
        }
    }
}

bool Channel::isInvited(Client* client) const {
    for (std::vector<Client*>::const_iterator it = invited_users.begin();
         it != invited_users.end(); ++it) {
        if (*it == client)
            return true;
    }
    return false;
}
```

### 2.5 トピック管理

```cpp
void Channel::setTopic(const std::string& new_topic, Client* setter) {
    topic = new_topic;

    if (setter) {
        topic_setter = setter->getNickname();
        topic_time = std::time(NULL);
    }
}
```

### 2.6 モード管理

```cpp
void Channel::setMode(char mode, bool enable) {
    size_t pos = modes.find(mode);

    if (enable) {
        // モード追加
        if (pos == std::string::npos) {
            modes += mode;
        }
    } else {
        // モード削除
        if (pos != std::string::npos) {
            modes.erase(pos, 1);
        }
    }
}

bool Channel::hasMode(char mode) const {
    return modes.find(mode) != std::string::npos;
}

void Channel::setKey(const std::string& new_key) {
    key = new_key;
}

void Channel::setLimit(int new_limit) {
    limit = new_limit;
}
```

### 2.7 ブロードキャスト

```cpp
void Channel::broadcast(const std::string& message) {
    broadcast(message, NULL);
}

void Channel::broadcast(const std::string& message, Client* exclude) {
    for (std::vector<Client*>::iterator it = members.begin();
         it != members.end(); ++it) {
        if (*it != exclude) {
            (*it)->sendMessage(message);
        }
    }
}
```

---

## 3. チャンネルモードの詳細

### 3.1 ft_ircで実装すべきモード

| モード | 名前 | 説明 | パラメータ |
|--------|------|------|-----------|
| i | invite-only | 招待制 | なし |
| t | topic | トピック変更制限（OPのみ） | なし |
| k | key | チャンネルパスワード | パスワード |
| o | operator | オペレーター権限 | ニックネーム |
| l | limit | ユーザー数制限 | 数値 |

### 3.2 invite-only (+i)

```cpp
// JOIN時のチェック
if (channel->hasMode('i') && !channel->isInvited(client)) {
    sendError(client, ERR_INVITEONLYCHAN, channel_name,
             "Cannot join channel (+i)");
    return;
}

// JOIN成功後、招待リストから削除
channel->removeInvite(client);
```

**INVITE実装**:
```cpp
void CommandHandler::handleInvite(Client* client, const Command& cmd) {
    if (cmd.params.size() < 2) {
        sendError(client, ERR_NEEDMOREPARAMS, "INVITE",
                 "Not enough parameters");
        return;
    }

    const std::string& target_nick = cmd.params[0];
    const std::string& channel_name = cmd.params[1];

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

    // invite-onlyの場合、オペレーター権限が必要
    if (channel->hasMode('i') && !channel->isOperator(client)) {
        sendError(client, ERR_CHANOPRIVSNEEDED, channel_name,
                 "You're not channel operator");
        return;
    }

    // ターゲットユーザー取得
    Client* target = server->getClientByNick(target_nick);
    if (target == NULL) {
        sendError(client, ERR_NOSUCHNICK, target_nick,
                 "No such nick/channel");
        return;
    }

    // 既にチャンネルにいるかチェック
    if (channel->hasMember(target)) {
        sendError(client, ERR_USERONCHANNEL,
                 target_nick + " " + channel_name,
                 "is already on channel");
        return;
    }

    // 招待リストに追加
    channel->addInvite(target);

    // 招待者に確認送信
    std::ostringstream msg;
    msg << ":server 341 " << client->getNickname() << " "
        << target_nick << " " << channel_name << "\r\n";
    client->sendMessage(msg.str());

    // ターゲットに招待通知送信
    msg.str("");
    msg << ":" << client->getPrefix() << " INVITE "
        << target_nick << " :" << channel_name << "\r\n";
    target->sendMessage(msg.str());
}
```

### 3.3 topic (+t)

```cpp
void CommandHandler::handleTopic(Client* client, const Command& cmd) {
    if (cmd.params.empty()) {
        sendError(client, ERR_NEEDMOREPARAMS, "TOPIC",
                 "Not enough parameters");
        return;
    }

    const std::string& channel_name = cmd.params[0];

    Channel* channel = server->getChannel(channel_name);
    if (channel == NULL) {
        sendError(client, ERR_NOSUCHCHANNEL, channel_name,
                 "No such channel");
        return;
    }

    if (!channel->hasMember(client)) {
        sendError(client, ERR_NOTONCHANNEL, channel_name,
                 "You're not on that channel");
        return;
    }

    // トピック表示
    if (cmd.params.size() == 1) {
        if (channel->hasTopic()) {
            sendChannelTopic(client, channel);
        } else {
            sendNoTopic(client, channel_name);
        }
        return;
    }

    // トピック設定
    // +t モードの場合、オペレーター権限が必要
    if (channel->hasMode('t') && !channel->isOperator(client)) {
        sendError(client, ERR_CHANOPRIVSNEEDED, channel_name,
                 "You're not channel operator");
        return;
    }

    const std::string& new_topic = cmd.params[1];
    channel->setTopic(new_topic, client);

    // TOPIC変更通知
    std::string topic_msg = ":" + client->getPrefix() +
                           " TOPIC " + channel_name +
                           " :" + new_topic + "\r\n";
    channel->broadcast(topic_msg);
}

void CommandHandler::sendChannelTopic(Client* client, Channel* channel) {
    std::ostringstream msg;

    // 332 RPL_TOPIC
    msg << ":server 332 " << client->getNickname() << " "
        << channel->getName() << " :" << channel->getTopic() << "\r\n";
    client->sendMessage(msg.str());

    // 333 (誰がいつトピックを設定したか)
    msg.str("");
    msg << ":server 333 " << client->getNickname() << " "
        << channel->getName() << " " << channel->getTopicSetter()
        << " " << channel->getTopicTime() << "\r\n";
    client->sendMessage(msg.str());
}

void CommandHandler::sendNoTopic(Client* client,
                                const std::string& channel_name) {
    std::ostringstream msg;
    msg << ":server 331 " << client->getNickname() << " "
        << channel_name << " :No topic is set\r\n";
    client->sendMessage(msg.str());
}
```

### 3.4 key (+k)

```cpp
// JOIN時のチェック
if (channel->hasMode('k')) {
    if (key != channel->getKey()) {
        sendError(client, ERR_BADCHANNELKEY, channel_name,
                 "Cannot join channel (+k)");
        return;
    }
}

// MODE +k password
// MODE -k
void CommandHandler::processChannelMode(...) {
    // ...
    case 'k':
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
    // ...
}
```

### 3.5 operator (+o)

```cpp
// MODE +o nickname
// MODE -o nickname
void CommandHandler::processChannelMode(...) {
    // ...
    case 'o':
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
    // ...
}
```

### 3.6 limit (+l)

```cpp
// JOIN時のチェック
if (channel->hasMode('l')) {
    if (channel->getMemberCount() >= channel->getLimit()) {
        sendError(client, ERR_CHANNELISFULL, channel_name,
                 "Cannot join channel (+l)");
        return;
    }
}

// MODE +l 10
// MODE -l
void CommandHandler::processChannelMode(...) {
    // ...
    case 'l':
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
    // ...
}
```

---

## 4. メンバーリスト送信（NAMES）

```cpp
void CommandHandler::sendNamesList(Client* client, Channel* channel) {
    std::vector<Client*> members = channel->getMembers();
    std::string names_list;

    for (std::vector<Client*>::iterator it = members.begin();
         it != members.end(); ++it) {
        if (!names_list.empty())
            names_list += " ";

        // オペレーターには @ プレフィックス
        if (channel->isOperator(*it)) {
            names_list += "@";
        }

        names_list += (*it)->getNickname();
    }

    // 353 RPL_NAMREPLY
    std::ostringstream msg;
    msg << ":server 353 " << client->getNickname()
        << " = " << channel->getName()
        << " :" << names_list << "\r\n";
    client->sendMessage(msg.str());

    // 366 RPL_ENDOFNAMES
    msg.str("");
    msg << ":server 366 " << client->getNickname() << " "
        << channel->getName() << " :End of /NAMES list\r\n";
    client->sendMessage(msg.str());
}
```

---

## 5. チャンネルの削除

最後のメンバーが退出したらチャンネルを削除します。

```cpp
class Server {
public:
    void removeClientFromChannel(Client* client, Channel* channel) {
        channel->removeMember(client);
        client->removeChannel(channel);

        // チャンネルが空になったら削除
        if (channel->getMemberCount() == 0) {
            deleteChannel(channel);
        }
    }

private:
    void deleteChannel(Channel* channel) {
        std::string name = channel->getName();

        // チャンネルマップから削除
        channels.erase(name);

        // メモリ解放
        delete channel;
    }
};
```

---

## 6. Serverクラスのチャンネル管理

```cpp
class Server {
private:
    std::map<std::string, Channel*> channels;

public:
    Channel* getChannel(const std::string& name) {
        std::map<std::string, Channel*>::iterator it = channels.find(name);
        if (it != channels.end())
            return it->second;
        return NULL;
    }

    Channel* createChannel(const std::string& name) {
        Channel* channel = new Channel(name);
        channels[name] = channel;
        return channel;
    }

    Channel* getOrCreateChannel(const std::string& name) {
        Channel* channel = getChannel(name);
        if (channel == NULL)
            channel = createChannel(name);
        return channel;
    }

    void deleteChannel(const std::string& name) {
        std::map<std::string, Channel*>::iterator it = channels.find(name);
        if (it != channels.end()) {
            delete it->second;
            channels.erase(it);
        }
    }

    ~Server() {
        // すべてのチャンネルを削除
        for (std::map<std::string, Channel*>::iterator it = channels.begin();
             it != channels.end(); ++it) {
            delete it->second;
        }
        channels.clear();
    }
};
```

---

## 7. チェックリスト

- [ ] Channelクラス実装
- [ ] メンバー管理機能
- [ ] オペレーター管理機能
- [ ] 招待管理機能
- [ ] トピック管理機能
- [ ] モード管理機能（i, t, k, o, l）
- [ ] ブロードキャスト機能
- [ ] NAMES リスト送信
- [ ] 空チャンネルの自動削除

---

## まとめ

チャンネル管理の重要ポイント：

1. **メンバー管理**: 追加/削除/確認
2. **オペレーター権限**: 特権コマンドの実行
3. **モード制御**: i, t, k, o, l
4. **招待システム**: invite-only チャンネル
5. **ブロードキャスト**: メンバー全員への通知

**次に進む**: [ユーザー認証子エージェント](user_authentication_agent.md)
