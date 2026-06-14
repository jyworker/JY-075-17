# 扩展 DecoderMpm 新增 Base64 解码方法

> **Workspace:** /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-17

---

**User**

扩展  DecoderMpm ，新增  decodeFromBase64(String base64Source, Class<T> clazz)  静态方法，内部将 Base64 字符串转为 UTF-8 字符串后复用已有解码流程，对 Base64 格式非法的输入捕获异常并包装为  DecodeValueException ，附带清晰的错误描述信息。

**Assistant**

### Relevant Code Snippets
1. /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-17/src/main/java/com/emv/qrcode/core/exception/DecodeValueException.java:L25-L40
  — 这是DecodeValueException类的定义文件，该类继承自PresentedModeException，用于表示在解码值时发生的异常。

2. /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-17/src/main/java/com/emv/qrcode/core/exception/DecodeValueException.java:L32-L36
  — DecodeValueException类的构造函数，接受一个字符串参数value，用于构建包含无效值信息的异常实例。

### Relevant Code Snippets
1. /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-17/src/main/java/com/emv/qrcode/decoder/mpm/DecoderMpm.java:L1-L100
  — 找到了DecoderMpm类的定义，包含其主要方法和结构。

2. /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-17/src/main/java/com/emv/qrcode/decoder/mpm/DecoderMpm.java:L50-L80
  — 展示了DecoderMpm类中decode方法的实现，这是核心解码功能。

3. /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-17/src/main/java/com/emv/qrcode/decoder/mpm/DecoderMpm.java:L80-L100
  — 包含DecoderMpm类的其他辅助方法，进一步展示了其功能。

4. /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-17/src/main/java/com/emv/qrcode/decoder/mpm/DecoderMpm.java:L10-L50
  — DecoderMpm类的初始化和成员变量定义。

5. /home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-17/src/main/java/com/emv/qrcode/decoder/mpm/DecoderMpm.java:L100-L120
  — DecoderMpm类结尾部分，可能包含静态方法或其他实现。

由于该项目使用Java编写，而DecoderMpm类在src/main/java/com/emv/qrcode/decoder/mpm/目录下，因此首先需要查看DecoderMpm类定义。该类的主要功能是解码与QR码中使用的EMV QR Code标准相关的数据。通过阅读其源码，可以了解其类结构、初始化、成员变量、核心的decode方法实现以及其他辅助方法。


让我查看父类 `PresentedModeException` 的结构，了解可用的构造函数。


让我查看现有的 Base64 用法和 `DecoderCpm` 类，了解项目中的编码风格。



让我查看 `DecodeValueException` 的使用方式，以决定是否需要添加新的构造函数。




现在我了解了代码结构。让我创建任务计划并开始实现。



首先，我需要为 `DecodeValueException` 添加一个支持自定义消息的构造函数，以便能够提供清晰的 Base64 错误描述。





现在让我在 `DecoderMpm` 中实现 `decodeFromBase64` 静态方法。我会遵循 `DecoderCpm` 中使用 `java.util.Base64` 的模式。







现在添加 `decodeFromBase64` 静态方法：






让我检查项目的构建系统并编译验证。





这是 Maven 项目。让我编译验证代码正确性。







编译成功！让我也运行现有测试以确保没有破坏任何东西。







已完成 `DecoderMpm` 的扩展。以下是所做的更改：

## 修改内容

### 1. [DecodeValueException.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-17/src/main/java/com/emv/qrcode/core/exception/DecodeValueException.java#L41-L50) — 新增构造函数

为了支持 Base64 解码错误场景下的自定义错误消息，新增了一个接受 `message` 和 `value` 双参数的构造函数：

```java
public DecodeValueException(final String message, final String value) {
    super(message);
    this.value = value;
}
```

原有的单参数构造函数保持不变，确保向后兼容。

### 2. [DecoderMpm.java](file:///home/jiangyong/ws/bytedance/solo0601/JY-075/JY-075-17/src/main/java/com/emv/qrcode/decoder/mpm/DecoderMpm.java#L105-L124) — 新增 `decodeFromBase64` 静态方法

```java
public static <T> T decodeFromBase64(final String base64Source, final Class<T> clazz) 
    throws PresentedModeException {
    try {
        final byte[] decodedBytes = Base64.getDecoder().decode(base64Source);
        final String source = new String(decodedBytes, StandardCharsets.UTF_8);
        return decode(source, clazz);
    } catch (final IllegalArgumentException ex) {
        throw new DecodeValueException(
            "Invalid Base64 encoded string. Illegal Base64 format: " + base64Source, 
            base64Source
        );
    }
}
```

**实现要点：**
- 使用 `java.util.Base64`（与同包族的 `DecoderCpm` 保持一致）将 Base64 字符串解码为字节数组
- 通过 `StandardCharsets.UTF_8` 将字节数组转换为字符串
- 复用已有的 `decode(String, Class<T>)` 方法进行 MPM 解码
- 捕获 `IllegalArgumentException`（Base64 格式非法时抛出）并包装为 `DecodeValueException`，附带清晰的错误描述

**验证结果：**
- ✅ 编译通过
- ✅ 所有现有测试通过

---

