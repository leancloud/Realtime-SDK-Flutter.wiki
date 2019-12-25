## 代理方式

Flutter 提供接口和事件的封装；Native 提供具体实现。

### 序列化

由于 Flutter 与 Native 通信支持基础类型和 List，Map 参数。所以，自定义类型将通过 Map 方式通信，则 Flutter 需要针对自定义类型做序列化支持；Native Bridge 也需要将原生的自定义类型。

```dart
// Dart 会话类
class Conversation {
  String id;
  String name;
  ...

  static Conversation from(Map<String, dynamic> data) {
    // 反序列化，用于 Native Bridge 返回值反序列化为具体类型的对象
    ...
  }

  static Map<String, dynamic> to(Conversation conversation) {
    // 序列化，用于传递给 Native Bridge
    ...
  }
}

// Dart 用户类
class Client {
  Future<Conversation> createConversation(String name, List<String> memberIdList, { bool isUnique = true, Map<String, dynamic> attributeMap }) async {
    try {
      Map<String, dynamic> args = {
        { 'name', name },
        { 'memberIdList', memberIdList },
        ...
      };
      Map<String, dynamic> conversationData = await platform.invokeMethod('createConversation', );
      Conversation conversation = Conversation.from(conversationData);
      return conversation;
    } on PlatformException catch (e) {
      ...
    }
  }
}
```

```java
// Java 桥接方法
@Override
public void onMethodCall(@NonNull MethodCall call, @NonNull Result result) {
  if (call.method.equals("createConversation")) {
    // 获取 Flutter 传递的参数
    // 参数命名要统一
    String clientId = call.argument<String>("clientId");
    String name = call.argument<String>("name");
    List<String> memberIdList = call.argument<List<String>>("memberIdList");
    ...
    // Native 中间层需要缓存 AVIMClient 对象
    AVIMClient client = getIMClient(clientId);
    client.createConversation(memberIdList, name, ..., new AVIMConversationCreatedCallback() {
      @Override
      public void done(AVIMConversation conversation, AVIMException e) {
        if (e == null) {
          // 这里要序列化为 Map 再传递给 Flutter
          Map<String, Object> conversationData = toMap(conversation);
          result.success(conversationData);
        }
      }
    });
    result.success("Android " + android.os.Build.VERSION.RELEASE);
  } else {
    result.notImplemented();
  }
}
```

### 接口调用

### 事件回调

### 问题

- 对象的生命周期不一致
- Flutter 和 Native 中要保持相同的映射关系，需要通过 id 来查询
- MethodCall 都变成了「静态方法」

## 直接实现

Flutter 提供具体实现；Native 提供平台数据和特性。



## 调试及测试



## 关于跨平台其他需求，如 C#