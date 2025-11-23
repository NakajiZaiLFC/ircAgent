# IRCプロトコル子エージェント

## 専門領域
IRC (Internet Relay Chat) プロトコル（RFC 1459）の仕様とメッセージフォーマット

## 対象者
IRCプロトコルの詳細を学び、RFC 1459準拠のサーバーを実装したい方

---

## 1. IRCプロトコルの概要

### 1.1 IRCとは

**IRC (Internet Relay Chat)** は、1988年に開発されたテキストベースのリアルタイムチャットプロトコルです。

**特徴**:
- テキストベースの通信
- クライアント・サーバーモデル
- チャンネル（グループチャット）とプライベートメッセージ
- ニックネーム識別
- オペレーター権限システム

### 1.2 RFC 1459

**RFC 1459** は、IRCプロトコルの基本仕様を定義する標準文書です。

**主要セクション**:
1. プロトコル概要
2. アーキテクチャ
3. メッセージ詳細
4. 数値リプライ
5. セキュリティ考慮事項

**参照**: https://tools.ietf.org/html/rfc1459

---

## 2. IRCメッセージフォーマット

### 2.1 基本構造

すべてのIRCメッセージは以下の形式に従います：

```
[:<prefix>] <command> [<params>] <CRLF>
```

**構成要素**:
- `<prefix>`: オプション。送信元（サーバーまたはクライアント）
- `<command>`: コマンド名または3桁の数値
- `<params>`: コマンドパラメータ（最大15個）
- `<CRLF>`: 改行（`\r\n`）

**重要**: メッセージは必ず `\r\n` (CRLF) で終了する必要があります。

### 2.2 メッセージの例

#### クライアントからサーバーへ
```
NICK john
USER john 0 * :John Doe
JOIN #general
PRIVMSG #general :Hello everyone!
```

#### サーバーからクライアントへ
```
:server.example.com 001 john :Welcome to the IRC Network john!john@host
:server.example.com 332 john #general :Welcome to the general channel
:alice!alice@host PRIVMSG #general :Hi John!
```

### 2.3 プレフィックス（Prefix）

プレフィックスは送信元を示し、以下の形式です：

```
:<servername>
または
:<nickname>[!<user>][@<host>]
```

**例**:
```
:irc.example.com           # サーバーからのメッセージ
:john!john@192.168.1.100   # ユーザーからのメッセージ
```

### 2.4 パラメータ

**ルール**:
- パラメータはスペースで区切られる
- 最大15個のパラメータ
- 最後のパラメータが空白を含む場合、コロン `:` で始める

**例**:
```
PRIVMSG #channel :This message contains spaces
KICK #channel nick :You have been kicked
USER username 0 * :Real Name Here
```

### 2.5 メッセージ長の制限

**RFC 1459**: メッセージは **最大512文字**（CRLFを含む）

**実装時の注意**:
```cpp
#define IRC_MESSAGE_MAX_LEN 512
#define IRC_BUFFER_SIZE 513  // NULL終端用に+1

char buffer[IRC_BUFFER_SIZE];
```

---

## 3. 主要なIRCコマンド

### 3.1 接続登録コマンド

#### PASS - パスワード認証
```
PASS <password>
```

**用途**: サーバーへの接続パスワードを設定

**例**:
```
PASS secretpassword
```

**実装のポイント**:
- 最初に送信されるべきコマンド
- NICK/USER の前に実行
- パスワードが一致しない場合は `ERR_PASSWDMISMATCH (464)`

#### NICK - ニックネーム設定
```
NICK <nickname>
```

**用途**: ニックネームを設定または変更

**例**:
```
NICK john
```

**制約**:
- 最大9文字（RFC 1459）
- 英数字とハイフン、アンダースコアのみ
- 数字で始まらない
- 既に使用中の場合は `ERR_NICKNAMEINUSE (433)`

**ニックネームの正規表現**:
```cpp
// C++98でのニックネーム検証
bool isValidNickname(const std::string& nick) {
    if (nick.empty() || nick.length() > 9)
        return false;

    // 最初の文字は英字のみ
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

#### USER - ユーザー情報設定
```
USER <username> <hostname> <servername> <realname>
```

**用途**: ユーザーの詳細情報を設定

**例**:
```
USER john 0 * :John Doe
```

**パラメータ**:
- `<username>`: ユーザー名
- `<hostname>`: ホスト名（通常は `0` または無視）
- `<servername>`: サーバー名（通常は `*` または無視）
- `<realname>`: 実名（スペース可、コロンで始める）

**実装のポイント**:
- 接続ごとに1回のみ実行可能
- 再実行時は `ERR_ALREADYREGISTRED (462)`

**登録完了フロー**:
```
Client → Server: PASS password
Client → Server: NICK john
Client → Server: USER john 0 * :John Doe
Server → Client: :server 001 john :Welcome to the IRC Network john!john@host
```

### 3.2 チャンネル操作コマンド

#### JOIN - チャンネル参加
```
JOIN <channel>{,<channel>} [<key>{,<key>}]
```

**用途**: チャンネルに参加（存在しない場合は作成）

**例**:
```
JOIN #general
JOIN #private secretkey
JOIN #chan1,#chan2 key1,key2
```

**チャンネル名の規則**:
- `#` または `&` で始まる
- `#`: ネットワークグローバル
- `&`: ローカルサーバーのみ
- 最大50文字
- スペース、コンマ、コロン不可

**成功時のサーバーレスポンス**:
```
:john!john@host JOIN #general
:server 332 john #general :Channel topic
:server 353 john = #general :john alice bob
:server 366 john #general :End of /NAMES list
```

**エラーレスポンス**:
- `ERR_NEEDMOREPARAMS (461)`: パラメータ不足
- `ERR_BANNEDFROMCHAN (474)`: BANされている
- `ERR_INVITEONLYCHAN (473)`: 招待制チャンネル
- `ERR_BADCHANNELKEY (475)`: パスワード不一致
- `ERR_CHANNELISFULL (471)`: チャンネルが満員

#### PART - チャンネル退出
```
PART <channel>{,<channel>} [:<reason>]
```

**用途**: チャンネルから退出

**例**:
```
PART #general
PART #chan1,#chan2 :Goodbye!
```

**サーバーレスポンス**:
```
:john!john@host PART #general :Goodbye!
```

#### TOPIC - トピック管理
```
TOPIC <channel> [:<topic>]
```

**用途**: チャンネルトピックの表示または設定

**例**:
```
TOPIC #general                      # トピック表示
TOPIC #general :Welcome everyone!   # トピック設定
```

**サーバーレスポンス**:
```
# トピック表示時
:server 332 john #general :Welcome everyone!
:server 333 john #general alice 1234567890

# トピック設定時
:john!john@host TOPIC #general :New topic here
```

**エラーレスポンス**:
- `ERR_NOTONCHANNEL (442)`: チャンネルにいない
- `ERR_CHANOPRIVSNEEDED (482)`: トピック変更にOP権限が必要（+tモード時）

#### NAMES - メンバーリスト表示
```
NAMES [<channel>{,<channel>}]
```

**用途**: チャンネルメンバーの一覧を表示

**例**:
```
NAMES #general
```

**サーバーレスポンス**:
```
:server 353 john = #general :@alice +bob john
:server 366 john #general :End of /NAMES list
```

**プレフィックスの意味**:
- `@`: オペレーター
- `+`: 発言権あり（voice）

### 3.3 メッセージ送信コマンド

#### PRIVMSG - メッセージ送信
```
PRIVMSG <target> :<message>
```

**用途**: チャンネルまたはユーザーにメッセージ送信

**例**:
```
PRIVMSG #general :Hello everyone!
PRIVMSG alice :Hi Alice, how are you?
```

**サーバーの処理**:
1. 送信者の権限チェック
2. ターゲットの存在確認
3. 受信者へメッセージを中継

**受信者への配信**:
```
:john!john@host PRIVMSG #general :Hello everyone!
```

**エラーレスポンス**:
- `ERR_NORECIPIENT (411)`: 受信者が指定されていない
- `ERR_NOTEXTTOSEND (412)`: メッセージが空
- `ERR_NOSUCHNICK (401)`: ユーザーが存在しない
- `ERR_NOSUCHCHANNEL (403)`: チャンネルが存在しない
- `ERR_CANNOTSENDTOCHAN (404)`: チャンネルにメッセージ送信不可

#### NOTICE - 通知送信
```
NOTICE <target> :<message>
```

**用途**: PRIVMSGと同様だが、自動応答を引き起こさない

**PRIVMSGとの違い**:
- NOTICEに対してはエラーレスポンスを返さない
- ボットの無限ループ防止

**例**:
```
NOTICE alice :This is a notice
```

### 3.4 オペレーター関連コマンド

#### KICK - ユーザー追放
```
KICK <channel> <user> [:<comment>]
```

**用途**: チャンネルからユーザーを強制退出

**例**:
```
KICK #general john :Spamming
```

**権限**: チャンネルオペレーターのみ

**サーバーレスポンス**:
```
:alice!alice@host KICK #general john :Spamming
```

**エラーレスポンス**:
- `ERR_CHANOPRIVSNEEDED (482)`: オペレーター権限が必要
- `ERR_USERNOTINCHANNEL (441)`: ユーザーがチャンネルにいない
- `ERR_NOTONCHANNEL (442)`: 自分がチャンネルにいない

#### INVITE - ユーザー招待
```
INVITE <nickname> <channel>
```

**用途**: ユーザーをチャンネルに招待

**例**:
```
INVITE bob #private
```

**サーバーレスポンス**:
```
:server 341 alice bob #private
:alice!alice@host INVITE bob :#private
```

**エラーレスポンス**:
- `ERR_CHANOPRIVSNEEDED (482)`: 招待制チャンネルでOP権限が必要
- `ERR_USERONCHANNEL (443)`: ユーザーは既にチャンネルにいる

#### MODE - モード変更
```
MODE <channel> <+|-><modes> [<parameters>]
MODE <nickname> <+|-><modes>
```

**用途**: チャンネルまたはユーザーのモードを変更

**チャンネルモード例**:
```
MODE #general +i          # 招待制に設定
MODE #general +t          # トピック制限（OPのみ変更可）
MODE #general +k password # チャンネルキー設定
MODE #general +o alice    # aliceにオペレーター権限付与
MODE #general +l 50       # 最大ユーザー数を50に設定
MODE #general -i          # 招待制解除
```

**ft_ircで実装すべきチャンネルモード**:
- `i`: invite-only（招待制）
- `t`: topic（トピック変更制限）
- `k`: key（チャンネルパスワード）
- `o`: operator（オペレーター権限）
- `l`: limit（ユーザー数制限）

**サーバーレスポンス**:
```
:alice!alice@host MODE #general +o bob
```

**エラーレスポンス**:
- `ERR_CHANOPRIVSNEEDED (482)`: オペレーター権限が必要
- `ERR_UNKNOWNMODE (472)`: 不明なモード

### 3.5 サーバー関連コマンド

#### PING - 接続確認
```
PING <server1> [<server2>]
```

**用途**: 接続の生存確認

**例**:
```
Server → Client: PING :server.example.com
Client → Server: PONG :server.example.com
```

#### PONG - PINGへの応答
```
PONG <server1> [<server2>]
```

**用途**: PINGコマンドへの応答

**実装のポイント**:
- クライアントはPINGを受信したら即座にPONGで応答
- 応答がない場合、サーバーは接続をタイムアウト

#### QUIT - 切断
```
QUIT [:<quit message>]
```

**用途**: サーバーから切断

**例**:
```
QUIT :Goodbye everyone!
```

**サーバーの処理**:
1. 全チャンネルメンバーに通知
2. 接続を切断

**通知メッセージ**:
```
:john!john@host QUIT :Goodbye everyone!
```

---

## 4. 数値リプライ

### 4.1 数値リプライの形式

```
:<server> <code> <target> <params> :<message>
```

**例**:
```
:server 001 john :Welcome to the IRC Network john!john@host
:server 433 * john :Nickname is already in use
```

### 4.2 成功リプライ（001-099）

| コード | 名前 | 説明 |
|--------|------|------|
| 001 | RPL_WELCOME | "Welcome to the IRC Network <nick>!<user>@<host>" |
| 002 | RPL_YOURHOST | "Your host is <servername>, running version <ver>" |
| 003 | RPL_CREATED | "This server was created <date>" |
| 004 | RPL_MYINFO | "<servername> <version> <user modes> <channel modes>" |

### 4.3 コマンドレスポンス（200-399）

| コード | 名前 | 説明 |
|--------|------|------|
| 221 | RPL_UMODEIS | "<user mode string>" |
| 324 | RPL_CHANNELMODEIS | "<channel> <mode> <mode params>" |
| 331 | RPL_NOTOPIC | "<channel> :No topic is set" |
| 332 | RPL_TOPIC | "<channel> :<topic>" |
| 341 | RPL_INVITING | "<channel> <nick>" |
| 353 | RPL_NAMREPLY | "= <channel> :<names>" |
| 366 | RPL_ENDOFNAMES | "<channel> :End of /NAMES list" |

### 4.4 エラーリプライ（400-599）

| コード | 名前 | 説明 |
|--------|------|------|
| 401 | ERR_NOSUCHNICK | "<nickname> :No such nick/channel" |
| 403 | ERR_NOSUCHCHANNEL | "<channel> :No such channel" |
| 404 | ERR_CANNOTSENDTOCHAN | "<channel> :Cannot send to channel" |
| 411 | ERR_NORECIPIENT | ":No recipient given (<command>)" |
| 412 | ERR_NOTEXTTOSEND | ":No text to send" |
| 431 | ERR_NONICKNAMEGIVEN | ":No nickname given" |
| 432 | ERR_ERRONEUSNICKNAME | "<nick> :Erroneous nickname" |
| 433 | ERR_NICKNAMEINUSE | "<nick> :Nickname is already in use" |
| 441 | ERR_USERNOTINCHANNEL | "<nick> <channel> :They aren't on that channel" |
| 442 | ERR_NOTONCHANNEL | "<channel> :You're not on that channel" |
| 443 | ERR_USERONCHANNEL | "<user> <channel> :is already on channel" |
| 461 | ERR_NEEDMOREPARAMS | "<command> :Not enough parameters" |
| 462 | ERR_ALREADYREGISTRED | ":You may not reregister" |
| 464 | ERR_PASSWDMISMATCH | ":Password incorrect" |
| 471 | ERR_CHANNELISFULL | "<channel> :Cannot join channel (+l)" |
| 473 | ERR_INVITEONLYCHAN | "<channel> :Cannot join channel (+i)" |
| 474 | ERR_BANNEDFROMCHAN | "<channel> :Cannot join channel (+b)" |
| 475 | ERR_BADCHANNELKEY | "<channel> :Cannot join channel (+k)" |
| 482 | ERR_CHANOPRIVSNEEDED | "<channel> :You're not channel operator" |

### 4.5 数値リプライの実装例

```cpp
// C++98での数値リプライ送信
class Server {
private:
    std::string serverName;

    void sendNumericReply(int client_fd, int code,
                         const std::string& target,
                         const std::string& message) {
        std::ostringstream oss;
        oss << ":" << serverName << " "
            << std::setw(3) << std::setfill('0') << code << " "
            << target << " "
            << message << "\r\n";

        std::string reply = oss.str();
        send(client_fd, reply.c_str(), reply.length(), 0);
    }

public:
    void sendWelcome(int client_fd, const std::string& nick,
                    const std::string& user, const std::string& host) {
        std::ostringstream msg;
        msg << ":Welcome to the IRC Network "
            << nick << "!" << user << "@" << host;
        sendNumericReply(client_fd, 001, nick, msg.str());
    }

    void sendNicknameInUse(int client_fd, const std::string& nick) {
        sendNumericReply(client_fd, 433, "*",
                        nick + " :Nickname is already in use");
    }

    void sendNoSuchChannel(int client_fd, const std::string& nick,
                          const std::string& channel) {
        sendNumericReply(client_fd, 403, nick,
                        channel + " :No such channel");
    }
};
```

---

## 5. メッセージパース処理

### 5.1 パーサーの実装例

```cpp
#include <string>
#include <vector>
#include <sstream>

struct IRCMessage {
    std::string prefix;
    std::string command;
    std::vector<std::string> params;

    IRCMessage() {}
};

class IRCParser {
public:
    static IRCMessage parse(const std::string& raw) {
        IRCMessage msg;
        std::string line = raw;

        // CRLFの削除
        size_t crlf = line.find("\r\n");
        if (crlf != std::string::npos)
            line = line.substr(0, crlf);

        size_t pos = 0;

        // プレフィックスの抽出
        if (!line.empty() && line[0] == ':') {
            size_t space = line.find(' ');
            if (space != std::string::npos) {
                msg.prefix = line.substr(1, space - 1);
                pos = space + 1;
            }
        }

        // コマンドの抽出
        size_t space = line.find(' ', pos);
        if (space == std::string::npos) {
            msg.command = line.substr(pos);
            return msg;
        }

        msg.command = line.substr(pos, space - pos);
        pos = space + 1;

        // パラメータの抽出
        while (pos < line.length()) {
            // トレーリングパラメータ（:で始まる）
            if (line[pos] == ':') {
                msg.params.push_back(line.substr(pos + 1));
                break;
            }

            // 通常のパラメータ
            space = line.find(' ', pos);
            if (space == std::string::npos) {
                msg.params.push_back(line.substr(pos));
                break;
            }

            msg.params.push_back(line.substr(pos, space - pos));
            pos = space + 1;
        }

        return msg;
    }
};

// 使用例
int main() {
    std::string raw = ":john!john@host PRIVMSG #general :Hello everyone!\r\n";
    IRCMessage msg = IRCParser::parse(raw);

    std::cout << "Prefix: " << msg.prefix << std::endl;
    std::cout << "Command: " << msg.command << std::endl;
    std::cout << "Params: ";
    for (size_t i = 0; i < msg.params.size(); i++) {
        std::cout << "[" << msg.params[i] << "] ";
    }
    std::cout << std::endl;

    return 0;
}
```

### 5.2 バッファリングと複数メッセージの処理

クライアントからのデータは複数のメッセージを含む可能性があります。

```cpp
class Client {
private:
    std::string buffer;  // 未処理データのバッファ

public:
    void appendData(const char* data, size_t len) {
        buffer.append(data, len);
        processMessages();
    }

private:
    void processMessages() {
        size_t pos;
        while ((pos = buffer.find("\r\n")) != std::string::npos) {
            std::string message = buffer.substr(0, pos + 2);
            buffer.erase(0, pos + 2);

            // メッセージを処理
            handleMessage(message);
        }

        // バッファサイズ制限（DoS対策）
        if (buffer.length() > 4096) {
            buffer.clear();
            // エラー処理
        }
    }

    void handleMessage(const std::string& raw) {
        IRCMessage msg = IRCParser::parse(raw);
        // コマンドディスパッチ
        executeCommand(msg);
    }

    void executeCommand(const IRCMessage& msg) {
        if (msg.command == "NICK") {
            // NICK処理
        } else if (msg.command == "JOIN") {
            // JOIN処理
        }
        // その他のコマンド
    }
};
```

---

## 6. IRCプロトコルのベストプラクティス

### 6.1 メッセージ送信時

1. **CRLFで終了**: すべてのメッセージに `\r\n` を付ける
2. **長さ制限**: 512文字（CRLFを含む）を超えない
3. **バッファリング**: 効率的な送信のためバッファリングを使用

```cpp
void sendMessage(int fd, const std::string& msg) {
    std::string full = msg;
    if (full.substr(full.length() - 2) != "\r\n")
        full += "\r\n";

    if (full.length() > 512) {
        full = full.substr(0, 510) + "\r\n";
    }

    send(fd, full.c_str(), full.length(), 0);
}
```

### 6.2 メッセージ受信時

1. **バッファリング**: 部分的に受信したメッセージを保持
2. **CRLF区切り**: `\r\n` でメッセージを分割
3. **サイズ制限**: バッファの最大サイズを制限（DoS対策）

### 6.3 エラーハンドリング

1. **適切なエラーコード**: 状況に応じた数値リプライを返す
2. **詳細なメッセージ**: ユーザーが理解しやすいエラーメッセージ
3. **ログ記録**: デバッグ用のログを記録

---

## 7. 実装チェックリスト

### メッセージパース
- [ ] プレフィックスを正しく抽出できる
- [ ] コマンドを正しく抽出できる
- [ ] パラメータを正しく抽出できる
- [ ] トレーリングパラメータ（:）を処理できる
- [ ] 複数メッセージをバッファリングできる

### 基本コマンド
- [ ] PASS - パスワード認証
- [ ] NICK - ニックネーム設定
- [ ] USER - ユーザー情報設定
- [ ] JOIN - チャンネル参加
- [ ] PART - チャンネル退出
- [ ] PRIVMSG - メッセージ送信
- [ ] QUIT - 切断

### オペレーターコマンド
- [ ] KICK - ユーザー追放
- [ ] INVITE - ユーザー招待
- [ ] TOPIC - トピック管理
- [ ] MODE - モード変更

### 数値リプライ
- [ ] 001 RPL_WELCOME
- [ ] 332 RPL_TOPIC
- [ ] 353 RPL_NAMREPLY
- [ ] 401 ERR_NOSUCHNICK
- [ ] 403 ERR_NOSUCHCHANNEL
- [ ] 433 ERR_NICKNAMEINUSE
- [ ] 461 ERR_NEEDMOREPARAMS
- [ ] 464 ERR_PASSWDMISMATCH
- [ ] 482 ERR_CHANOPRIVSNEEDED

---

## 8. テストシナリオ

### テスト1: 基本接続
```
Client → Server: PASS password
Client → Server: NICK testuser
Client → Server: USER testuser 0 * :Test User

Server → Client: :server 001 testuser :Welcome to the IRC Network
```

### テスト2: チャンネル操作
```
Client → Server: JOIN #test
Server → Client: :testuser!testuser@host JOIN #test
Server → Client: :server 353 testuser = #test :@testuser
Server → Client: :server 366 testuser #test :End of /NAMES list

Client → Server: TOPIC #test :Test channel
Server → Client: :testuser!testuser@host TOPIC #test :Test channel
```

### テスト3: エラーハンドリング
```
Client → Server: NICK
Server → Client: :server 431 * :No nickname given

Client → Server: NICK john
Server → Client: :server 433 * john :Nickname is already in use
```

---

## 9. 参考資料

### RFC文書
- [RFC 1459 - IRC Protocol](https://tools.ietf.org/html/rfc1459)
- [RFC 2812 - IRC Client Protocol](https://tools.ietf.org/html/rfc2812)

### オンラインリソース
- [modern.ircdocs.horse](https://modern.ircdocs.horse/) - 現代のIRC仕様
- [IRC Numeric Reference](https://www.alien.net.au/irc/irc2numerics.html)

---

## まとめ

IRCプロトコルの重要なポイント：

1. **メッセージフォーマット**: `[:<prefix>] <command> [<params>] <CRLF>`
2. **CRLF終端**: すべてのメッセージは `\r\n` で終了
3. **512文字制限**: メッセージの最大長
4. **数値リプライ**: 成功とエラーを示す3桁の数値コード
5. **コマンドセット**: 接続、チャンネル、メッセージ、オペレーター関連

次のステップは、これらのプロトコル知識を実際のサーバー実装に適用することです。

**次に進む**: [コマンドハンドラ子エージェント](command_handler_agent.md)
