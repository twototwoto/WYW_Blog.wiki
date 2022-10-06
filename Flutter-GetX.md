## 使用 GetX 注意事项

### Get.arguments
注意需要使用 Get.arguments，而不是Get.arguments()。

否则会出现的一些报错。如

```dart
The following NoSuchMethodError was thrown building Builder(dirty):
Class 'String' has no instance method 'call'.
Receiver: "argumentsValue"
Tried calling: call()
```

### 触发组件更新的方式
组件对应的Rx 数据更新时除了直接修改 xxx.value，还可通过触发相应 Rx 类型数据的 update,refresh 方式触发数据更新，组件会响应式同步更新。

## GetX 参考学习资源
- GetX 修改主题：[Flutter dynamic themes in 3 lines!](https://medium.com/swlh/flutter-dynamic-themes-in-3-lines-c3b375f292e3)
  - [示例代码](https://gist.github.com/RodBr/37310335c6639f486bb3c8a628052405)
- GetX 导航相关视频：[Complete GetX™ Navigation](https://www.youtube.com/watch?v=RaqPIoJSTtI)
  - [系列视频](https://www.youtube.com/playlist?list=PL26uY6-lIzqkmvpNr9gMCrIvl8k5Mqrhs)
- [GetX 状态管理基础](https://www.youtube.com/watch?v=CNpXbeI_slw&ab_channel=TadasPetra)
- [GetX 的多语言、存储、主题切换](https://www.youtube.com/watch?v=ttQtlX_Q0eU&ab_channel=TadasPetra)
  - [示例代码](https://github.com/tadaspetra/getx_examples/tree/master/other_features)
- [ToDo App 使用 firebase 授权登录，查看数据库信息。](https://www.youtube.com/watch?v=BiV0DcXgk58&ab_channel=TadasPetra)
- [ToDoApp 注册、登录、切换到首页等逻辑](https://www.youtube.com/watch?v=-H-T_BSgfOE&ab_channel=TadasPetra)
  - [示例代码](https://github.com/tadaspetra/getx_examples/tree/master/todo_app)
- [The Flutter GetX™ Ecosystem ~ State Management](https://medium.com/flutter-community/the-flutter-getx-ecosystem-state-management-881c7235511d)
- [The Flutter GetX Ecosystem ~ Dependency Injection](https://medium.com/flutter-community/the-flutter-getx-ecosystem-dependency-injection-8e763d0ec6b9)
- Flutter 一行行写一个 Counter：[GetX, the all-in-one Flutter package](https://www.youtube.com/watch?v=IYQgtu9TM74)
  - [Demo](https://github.com/carnevalli/flutter-getx-tutorial)
  - [ToDoList App 视频](https://www.youtube.com/watch?v=EcnqFasHf18&ab_channel=ThadCarnevalli)
    - [ToDoList Demo](https://github.com/carnevalli/getx_todo_app_tutorial)
- [Firebase 授权文章](https://jeffmcmorris.medium.com/getx-flutter-firebase-auth-example-b383c1dd1de2)
  - [Firebase 授权 Demo](https://github.com/delay/flutter_starter)
- 国内文章
  - [Flutter GetX use --- simple charm!](https://github.com/CNAD666/getx_template/blob/main/docs/Use%20of%20Flutter%20GetX---simple%20charm!.md)  CNAD666
    - [Flutter GetX使用---简洁的魅力！](https://juejin.cn/post/6924104248275763208)



