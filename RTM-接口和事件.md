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

// 加入会话

// 退出会话

// 踢出会话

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

// 名字
String name;

// 创建者 id
String creatorId;

// 成员 id 列表
List<String> memberIdList;
```

```dart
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
