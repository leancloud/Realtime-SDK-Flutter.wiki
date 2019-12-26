## 代理方式

Flutter 提供接口和事件的封装；Platform 提供具体实现。

由于 Flutter 与 Platform 通信支持基础类型和 List，Map 参数。所以，自定义类型将通过 Map 方式通信，则 Flutter 需要针对自定义类型做序列化支持；Platform Bridge 也需要将原生的自定义类型。

### Flutter

- 框架，接口，事件设计（需要把其他平台 SDK 复制一份）
- Flutter 与 Platform 之间「协议」的制定和开发（函数名，参数名）
- 自定义类型的序列化（与 Platform 通信）

### Platform

- Flutter 与 Platform 之间「协议」的制定和开发（函数名，参数名）
- 自定义类型的序列化（与 Flutter 通信）

### 代码示例

#### Flutter

```dart
// Dart 会话类
class Conversation {
  String id;
  String name;
  ...

  static Conversation from(Map<String, dynamic> data) {
    // 反序列化，用于 Platform Bridge 返回值反序列化为具体类型的对象
    ...
  }

  static Map<String, dynamic> to(Conversation conversation) {
    // 序列化，用于传递给 Platform Bridge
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

#### Android

```java
@Override
public void onMethodCall(@NonNull MethodCall call, @NonNull Result result) {
  if (call.method.equals("createConversation")) {
    // 获取 Flutter 传递的参数
    // 参数命名要统一
    String clientId = call.argument<String>("clientId");
    String name = call.argument<String>("name");
    List<String> memberIdList = call.argument<List<String>>("memberIdList");
    ...
    // Platform 中间层需要缓存 AVIMClient 对象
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

#### iOS

```objective-c
// 略，这里主要体现还需要和 java 相等的工作量
```

### 问题总结

#### MethodChannel 静态性

由于 Flutter 对象和 Platform 对象没有引用关系，**只能靠 id 映射**。

所以，如果要修改消息，在 Platform Bridge 层，需要知道 Client Id，Conversation Id，Message Id 所有链条参数，才能在内存缓存中找到具体的消息对象。

#### 对象的生命周期

Flutter 和 Platform 中的对象间没有引用关系，导致生命周期不一致。

所以对于两侧的通信，都属于「无状态」调用。

#### 调试及测试

强依赖于 Platform 的实现。

Flutter 支持 VSCode 热加载到设备上调试；但是这种代理模式不太适合 Unity Editor。

## 直接实现

Flutter 提供具体实现；Platform 提供平台数据和特性。

Flutter 侧提供「一致」的策略，如应用切到后台，立刻断开 RTM 长连接；恢复前台后，立刻重连。

### Flutter

- 框架，接口，事件设计（需要把其他平台 SDK 复制一份）
- 签名机制实现
- WebSocket，重连，超时，心跳等机制实现
- 协议解析
- 持久化（可二期开发）

### Platform

- Android 需要提供一个独立的 PushService，包括后台长连接和厂商推送功能，可通过提供 FlutterApplication 做初始化。
- iOS 需要注册 APNs，提供 Device Token 的获取和缓存功能。

### 代码示例

#### Flutter

```dart
// Dart Installation 
class Installation : Object {
  // 属性
  ...

  Future<void> save() async {
    Map<String, dynamic> deviceInfo = await platform.invokeMethod('getDeviceInfo');
    // 遍历 deviceInfo 后执行保存请求

  }
}
```

#### Android

```java
// FlutterApplication 用于初始化步骤
public class FlutterApplication : Application {
  public void onCreate() {
    // 初始化并缓存设备参数，如厂商信息，设备 Id
    ...
  }
}

// Java 桥接方法
@Override
public void onMethodCall(@NonNull MethodCall call, @NonNull Result result) {
  if (call.method.equals("getDeviceInfo")) {
    Map<String, Object> deviceInfo = new HashMap<String, Object>();
    // 在 FlutterApplication 初始化时拿到的厂商信息
    deviceInfo.put('vender', 'xiaomi/huawei/oppo/vivo');
    // 设备唯一 Id
    deviceInfo.put('device_token', deviceId);
    result.success(deviceInfo);
  } else {
    result.notImplemented();
  }
}
```

#### iOS

```objective-c
// FlutterAppDelegate
- (BOOL)application:(UIApplication *)application
    didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
  // 初始化并请求 Device Token
  ...
}

- (void)application:(UIApplication *)application didRegisterForRemoteNotificationsWithDeviceToken:(NSData *)deviceToken {
  // 将 deviceToken 缓存到内存中，后续提供给 Flutter 使用
}

// iOS 桥接方法
- (void)handleMethodCall:(FlutterMethodCall*)call result:(FlutterResult)result {
  if ([@"getDeviceInfo" isEqualToString:call.method]) {
    // 将初始化时的缓存下的 Device Token 返回
    result(deviceToken);
  } else {
    result(FlutterMethodNotImplemented);
  }
}
```

### 问题总结

- LeanCloud 提供的 FlutterApplication 和 FlutterAppDelegate 可能会和用户的继承关系有冲突，所以需要允许用户自行初始化。

## 其他跨平台方案的经验

.Net 在 Unity 中扮演的角色和 Flutter 差不多，我们使用 .Net 重新开发了一套 SDK 带来的好处是用户可以在 Unity Editor 中就可以直接调试（基于 .Net 在 Windows/MacOS 的实现），而不必打包成 Xcode/Android Studio 工程，再编译到设备上测试。

希望借 Flutter 的开发，可以统一平台相关的接口。这样，.Net 也可以在语言层面上翻译 Flutter 的实现，使用 .Net Bridge 实现「推送」功能（目前 .Net 还不支持推送）。

React Native 等其他跨平台框架也类似。