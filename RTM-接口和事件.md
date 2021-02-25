## 用户

### Client

#### 属性

```dart
// 用户唯一 Id
String id;
```

#### 方法

```dart
// 创建用户
Client(String clientId);

// 与「存储」相关
Client(AVUser user);

// 建立连接
Future<Client> open();

// 创建普通会话
Future<Conversation> createConversation(String name, List<String> memberIdList, { bool isUnique = true, Map<String, dynamic> attributeMap });

// 创建聊天室
Future<ChatRoom> createChatRoom(String name, List<String> memberIdList, { bool isUnique = true, Map<String, dynamic> attributeMap });

// 创建临时会话
Future<TemporaryConversation> createTemporaryConversation(List<String> memberIdList, int ttl);

// 获取会话
Conversation getConversation(String id);

Future<Conversation> getConversation(String id);

// 退出
Future<void> close();
```

#### 事件

```dart
// 连接相关
// 连接断开事件
Function onConnectionPaused(Client client);

// 连接恢复事件
Function onConnectionResume(Client client);

// 单点登录被踢下线事件
Function onClientOffline(Client client, int code);

// 会话相关，以下事件都包含 Client 和 Conversation 参数
// 被拉黑
Function onBlocked(Client client, Conversation conversation, String byClientID, DateTime atDate);

// 被移除黑名单
Function onUnblocked(Client client, Conversation conversation, String byClientID, DateTime atDate);

// 会话属性变化
Function onInfoChanged(Map<String, dynamic> attributeMap, String operatorId);

// 被邀请加入会话
Function onInvited(String operatorId);

// 被踢出会话
Function onKicked(String operatorId);

// 被禁言
Function onMuted(Client client, Conversation conversation, String byClientID, DateTime atDate);

// 被解除禁言
Function onUnmuted(Client client, Conversation conversation, String byClientID, DateTime atDate);

// 会话成员被拉黑
Function onMembersBlocked(Client client, Conversation conversation,List members, String byClientID, DateTime atDate);

// 会话成员信息变更，iOS 和 Android 参数不一样
Function onMemberInfoUpdated();

// 会话新成员加入
Function onMemberJoined(List<String> memberIdList, String operatorId);

// 会话成员离开
Function onMemberLeft(List<String> memberIdList, String operatorId);

// 会话成员被禁言
Function onMembersMuted(Client client, Conversation conversation,List members, String byClientID, DateTime atDate);

// 会话成员被移除黑名单
Function onMembersUnBlocked(Client client, Conversation conversation,List members, String byClientID, DateTime atDate);

// 会话成员被解除禁言
Function onMembersUnmuted(Client client, Conversation conversation,List members, String byClientID, DateTime atDate);

// 会话消息被撤回
Function onMessageRecalled(Message message);

// 会话消息被更新（修改）
Function onMessageUpdated(Message message);

// 会话未读消息数量更新
Function onUnreadMessagesCountUpdated();

// 消息相关
// 收到消息
Function onMessage(Message message, Conversation conversation, Client client);

// 收到消息回执
Function onMessageReceipt(Message message, Conversation conversation, Client client);
```

## 会话

### Conversation

#### 属性

```dart
// 会话 Id
String id;

// 唯一 Id
String uniqueId;

// 是否是唯一会话
bool isUnique;

// 名字
String name;

// 创建者 id
String creatorId;

// 成员 id 列表
List<String> memberIdList;

// 创建时间
DateTime createdAt;

// 更新时间
DateTime updatedAt;

// 自定义属性
Map<String, dynamic> attributeMap;

// 最后一条消息
Message lastMessage;

// 是否静音
bool isMuted;

// 未读消息数量
int unreadMessageCount;

// 未读消息是否 @ 了当前的 Client
bool isUnreadMessageContainMention;

// 会话是否过期
bool isOutdated;

// 会话所属的 Client
Client client;

```

#### 方法

```dart
// 加入会话
Future<void> join();

// 退出会话
Future<void> leave();

// 踢出会话
Future<void> remove(List<String> memberIdList);

// 发送消息
Future<Void> send(Message message, { MessageOption option });

// 修改属性
void updateAttribute(String key, dynamic value);

// 修改消息
Future<void> updateMessage(Message oldMessage, Message newMessage);

// 拉黑某人
Future<MemberResult> blockMembers({Set<String> members})

// 从黑名单移除某人
Future<MemberResult> unblockMembers({Set<String> members})

// 禁言某人
Future<MemberResult> muteMembers({Set<String> members})

// 解除禁言
Future<MemberResult> unmuteMembers({Set<String> members})

// 获取成员数量
Future<int> getMemberCount();

// 获取最后一条消息
Future<Message> getLastMessage();

// 获取成员信息
Future<MemberInfo> getMemberInfo(String memberId);

// 获取黑名单
Future<QueryMemberResult> queryBlockedMembers({int limit = 50, String next})

// 获取禁言用户名单
Future<QueryMemberResult> queryMutedMembers({int limit = 50, String next})

// 查询消息
Future<List<Message>> queryMessageList({ int limit = 100 });

// 获取某种类型的消息
Future<List<Message>> queryMessageListWithType(MessageType type, { int limit = 100 });

// 获取指定时间区间内的消息
Future<List<Message>> queryMessageListWithType(MessageInterval interval, MessageQueryDirection direction, { int limit = 100 });

// 客户端消息缓存在 Swift 上实现机制不一样


```

### ChatRoom : Conversation


### ServiceConversation : Conversation

```dart
// 获取订阅用户数，iOS SDK 不支持
Future<int> getSubscriberCount();

// 订阅
Future<void> subscribe();

// 退订
Future<void> unsubscribe();
```

### TemporaryConversation : Conversation

```dart
// 是否过期
bool isExpired();
```

## 消息

### Message

#### 属性

```dart
String id;

// 会话 Id
String cId;

// 发送者 Id
String fromId;

// 发送时间
DateTime timestamp;

// 送达时间
DateTime deliveredAt;

// 消息状态（枚举：None, SENDING, SENT, DELIVERED, FAILED）
MessageStatus status;
```

### BinaryMessage

#### 属性

```dart
// 二进制数据
ByteBuffer buffer;
```

### TypedMessage

#### 属性

```dart
// 自定义属性
Map<String, dynamic> attributeMap;
```

#### 方法

### TextMessage : TypedMessage

#### 属性

```dart
// 消息内容
String text;
```

### FileMessage : TypedMessage

#### 属性

```dart
// 文件元数据
Map<String, dynamic> metaData;
```

### ImageMessage : FileMessage

#### 属性

```dart
// 宽度
int width;

// 高度
int height;
```

### AudioMessage : FileMessage

#### 属性

```dart
// 时长
double duration;
```

### VideoMessage : FileMessage

#### 属性

```dart
// 时长
double duration;
```

### LocationMessage : Message

#### 属性

```dart
// 位置，与「存储」相关
GeoPoint location;
```

### RecalledMessage : TypedMessage

## 其他

### 签名

Signature

#### 属性

```dart
// 签名
String signature;

// 时间戳
long timestamp;

// 随机字符串
String nonce;
```

SignatureFactory

#### 方法

```dart
// 登录签名
Future<Signature> loginSignature(String clientId);

// 会话相关签名
Future<Signature> getConversationSignature(String clientId, String conversationId, List<String> targetIdList,  String action);

// 黑名单相关签名
Future<Signature> getBlacklistSignature(String clientId, String conversationId, List<String> targetIdList, String action); 
```

### 会话查询

ConversationQuery

### 消息查询数据类

MessageInterval

#### 属性

```dart
// 起始
MessageIntervalBound startIntervalBound;

// 结束
MessageIntervalBound endIntervalBound;
```

MessageIntervalBound

#### 属性

```dart
// 消息 Id
String messageId;

// 时间戳
long timestamp;

// 是否闭区间
bool closed;
```
