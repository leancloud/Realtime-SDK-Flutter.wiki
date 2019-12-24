## 用户

### IMClient

#### 属性

```dart
// 用户唯一 Id
String id;
```

#### 方法

```dart
// 创建用户
IMClient(String clientId);
IMClient(AVUser user);

// 创建会话
Future<Conversation> createConversation(String name, List<String> clientIdList, { bool isUnique = true });

// 查询会话
Future<Conversation> getConversation(String id);

// 接收消息

```

退出

联网状态变化通知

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
Mesage lastMessage;

// 是否静音
bool isMuted;

// 未读消息数量
int unreadMessageCount;

// 未读消息是否 @ 了当前的 Client
bool isUnreadMessageContainMention;

// 会话是否过期
bool isOutdated;

// 会话所属的 Client
IMClient client;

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
Future<Void> sendMesssage(Message message);
```

### ChatRoom : Conversation

### ServiceConversation : Conversation

### TemporaryConversation : Conversation

### 其他

## 消息

### Message

#### 属性

#### 方法

### TextMessage : Message

### ImageMessage : Message

### AudioMessage : Message

### VideoMessage : Message

### LocationMessage : Message
