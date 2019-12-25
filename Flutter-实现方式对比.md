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
        // 由于没有 Client 引用，所以需要额外传递
        { 'clientId', clientId },
        { 'name', name },
        { 'memberIdList', memberIdList },
        // 如果参数中包含自定义类型，这里要序列化为 Map，比较麻烦
        ...
      };
      Map<String, dynamic> conversationData = await platform.invokeMethod('createConversation', args);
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
  } else {
    result.notImplemented();
  }
}
```

```objc
// iOS 桥接方法
// 略，这里主要体现还需要和 java 相等的工作量
```

### 接口调用 / 事件回调

开发点基本上与「序列化」部分类似。

### 问题总结

#### MethodChannel 静态性

由于 Flutter 对象和 Native 对象没有引用关系，**只能靠 id 映射**。
所以，如果要修改消息，在 Native Bridge 层，需要知道 Client Id，Conversation Id，Message Id 所有链条参数，才能在内存缓存中找到具体的消息对象。

#### 对象的生命周期

Flutter 和 Native 中的对象间没有引用关系，导致生命周期不一致。
所以对于两侧的通信，都属于「无状态」调用。

## 直接实现

Flutter 提供具体实现；Native 提供平台数据和特性。
Flutter 侧提供「一致」的策略，如应用切到后台，立刻断开 RTM 长连接；恢复前台后，立刻重连。

### Flutter

- 框架，接口，事件设计（需要把其他平台 SDK 复制一份）
- 断线重连策略
- 协议解析
- 消息的持久化（可二期开发）

### Native

- Android 需要提供一个独立的 PushService，包括后台长连接和厂商推送功能，可通过提供 FlutterApplication 做初始化。
- iOS 需要注册 APNs，提供 Device Token 的获取和缓存功能。

### MethodChannel



## 调试及测试

- 代理方式的调试，需要有 Native 支持.
- 直接实现可直接通过 flutter 单元测试完成大部分，平台相关部分需要 Native 支持（如推送）。

## 关于跨平台其他需求，如 .Net

.Net SDK 是「直接实现」的，好处如下：
- 可以在 Unity Editor 环境下（Windows/MacOS）直接开发；反之如果依赖于 Native，则需要打包成 xcode 工程，再编译到 iOS 上。 