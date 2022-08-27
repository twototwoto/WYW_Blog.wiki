## 使用 GetX 注意事项

注意需要使用 Get.arguments，而不是Get.arguments()。

否则会出现的一些报错。如

```dart
The following NoSuchMethodError was thrown building Builder(dirty):
Class 'String' has no instance method 'call'.
Receiver: "argumentsValue"
Tried calling: call()
```

