---
title: 从 c_char_p 到 create_string_buffer：Python 字符串缓冲区管理详解
key: 2026-11-26
tags: C++ python
---

转自: [从 c_char_p 到 create_string_buffer：Python 字符串缓冲区管理详解](https://runebook.dev/zh/docs/python/library/ctypes/ctypes.c_char_p)

`ctypes.c_char_p` 是 Python `ctypes` 模块中的一个数据类型，它设计用来表示 C 语言中的字符指针，通常对应于 `char *` 类型


<!--more-->

它的主要用途

将 Python 字符串 传递给期望接收 C 风格字符串（以 null 终止的字符数组） 的 C 函数，或者从 C 函数接收这样的指针。

**注意**

`c_char_p` 存储的是指向字符数组的指针，而不是实际的字符数组内容。

在使用 `c_char_p` 时，开发者经常会遇到以下几个问题

### 1

`c_char_p` 默认期望字节字符串（ `bytes` ）。如果您传入的是 Python 的 Unicode 字符串（`str`），`ctypes` 会尝试隐式转换，但这可能导致不可预测的行为，尤其是在跨平台或处理非 ASCII 字符时。 

**问题表现**

C 函数接收到的字符串是乱码或不完整。

**解决方法**

始终显式地将 Python 字符串编码为字节串（`bytes`）。对于 C 字符串，通常使用 'utf-8' 或 'ascii' 编码，并在末尾加上 b'\0'（null 终止符），尽管 `c_char_p(b"...")` 在创建时会自动添加。

```python
import ctypes

# 假设有一个 C 函数 `print_string` 接收 `char *`

# ---  错误做法：直接传入 str ---
# p_wrong = ctypes.c_char_p("你好") 
# 传入 str 类型可能会引发警告或意外结果，特别是在 Python 2/3 兼容代码中。
# 在 Python 3 中，ctypes 倾向于将 str 编码为 bytes。
# 最好是明确地自己编码。

# ---  正确做法：显式编码为 bytes ---
python_str = "你好，世界！"
byte_str = python_str.encode('utf-8')
p_correct = ctypes.c_char_p(byte_str) 

# C 函数调用示例 (假设 `lib.print_string` 存在)
# lib.print_string(p_correct) 

print(f"原始 Python 字符串: {python_str}")
print(f"编码后的字节串: {byte_str}")
print(f"c_char_p 对象: {p_correct}")
```

例如:

C++ 代码:

```c++
DLLEXPORT char* calc_str(const char* txt) {

    std::cout << "Received " << std::string(txt) << std::endl;
    return NULL;
}
```

Python 代码:

```python
python_str = "1,2,3,4 你好, 世界"
byte_str = python_str.encode('GBK')
p_correct = ctypes.c_char_p(byte_str)

print(f"原始 Python 字符串: {python_str}")
print(f"编码后的字节串: {byte_str}")
print(f"c_char_p 对象: {p_correct}")

test.calc_str(p_correct)

print(f"OK")
```

控制台输出:

```sh
原始 Python 字符串: 1,2,3,4 你好, 世界
编码后的字节串: b'1,2,3,4 \xc4\xe3\xba\xc3, \xca\xc0\xbd\xe7'
c_char_p 对象: c_char_p(2817983246032)
Received 1,2,3,4 你好, 世界
OK
```

### 2

`c_char_p` 通常用于向 C 传递字符串，但它不管理内存。 如果 C 函数需要修改传入的字符串内容，或者 C 函数返回一个 `char *` 指针，您需要格外小心。

**问题表现:**

如果 C 函数返回一个指向其内部临时缓冲区的 `char *`，一旦 C 函数返回，该缓冲区可能被释放或覆盖，导致 Python 中存储的指针指向无效内存（悬空指针）。

**解决方法:**

*传参*

如果 C 函数修改字符串，您应该使用 `ctypes.create_string_buffer()`，它分配了一个可修改的内存块。

*返回值*

如果 C 函数返回内存，必须确保该内存在 Python 中被正确释放（通常通过调用 C 库提供的释放函数）。

```python
import ctypes

# 假设 C 函数 `modify_string` 接收 `char *` 并修改其内容

buffer_size = 50
# 使用 create_string_buffer 创建一个可变的、由 ctypes 管理的内存区域
# 初始内容为 'Hello'，自动添加 null 终止符，总大小为 50 字节
mutable_buffer = ctypes.create_string_buffer(b'Hello', buffer_size)

# C 函数调用示例 (假设 `lib.modify_string(mutable_buffer, buffer_size)` 存在)
# C 函数会将 buffer 内容修改为 'World!'

# 打印修改后的结果 (需要解码)
# print(f"修改后的字符串: {mutable_buffer.value.decode('utf-8')}")
```

例如:

C++ 代码:

```c++
DLLEXPORT int update_str(char* mutable_buffer, int buffer_size) {
    const char *word = "World";
    strcpy_s(mutable_buffer, 5+1, word);
    return 0;
}
```

Python 代码:

```python

buffer_size = 1024
mutable_buffer = ctypes.create_string_buffer(b'Hello', buffer_size)

test.update_str(mutable_buffer, buffer_size)

print(f"修改后的字符串: {mutable_buffer.value.decode('utf-8')}")
print("OK")
```


控制台输出:

```sh
修改后的字符串: World
OK
```

### 3

如果 C 函数返回一个 `const char *`，表示一个只读的 C 字符串，您可以直接将其指定为 `c_char_p`。但要记住，Python 得到的只是一个副本或指向原始 C 内存的指针。

```python
import ctypes

# 假设 C 函数 `get_version` 返回一个 `const char *`
# lib.get_version.restype = ctypes.c_char_p

# 调用 C 函数 (假设 `lib.get_version()` 存在)
# version_ptr = lib.get_version()

# Python 会自动将 C 字符串（char *）的内容读取并转换为 bytes 类型
# version_bytes = version_ptr 

# version_str = version_bytes.decode('utf-8')
# print(f"C 函数返回的版本字符串: {version_str}")
```

C++ 代码:

```c++
DLLEXPORT char* rtn_str(int i) {
    std::string str1("Hello World!");
    char char_buff[1024]{};
    strcpy_s(char_buff, str1.length() + 1, str1.data());

    return char_buff;

}
```

Python 代码:

```python
test.rtn_str.restype = ctypes.c_char_p
version_ptr = test.rtn_str(1)
version_bytes = version_ptr

version_str = version_bytes.decode('utf-8')
print(f"C 函数返回的版本字符串: ({version_str})")
print("OK")

```

控制台输出:

```sh
C 函数返回的版本字符串: (Hello World!)
OK
```


### 总结

虽然 `c_char_p` 很常用，但针对特定场景，以下替代方案可能更安全、更清晰

| 替代方案 | 适用场景 | 优点 |
| ------- | ------- | ---- |
| `ctypes.POINTER(ctypes.c_char)` |	更精确地表示 C 中的 `char *`，尤其是在传递数组或可变数据时。 | `更接近 C 语义，允许像数组一样进行索引和操作。|
| `ctypes.create_string_buffer()` |	向 C 函数传递一个需要被 C 函数修改或需要预分配空间的字符串缓冲区。|	安全管理内存，C 函数可以安全地写入数据。 |

对于需要 C 写入数据的场景， `create_string_buffer` 是比直接使用 `c_char_p` 更好的选择，因为它分配了 Python 拥有并管理的内存。|


```python
import ctypes

# 假设 C 函数 `get_error_message(buffer, buffer_len)` 会把错误信息写入 buffer

MAX_ERROR_LEN = 256
# 创建一个 256 字节的缓冲区
error_buffer = ctypes.create_string_buffer(MAX_ERROR_LEN) 

# C 函数调用示例
# lib.get_error_message(error_buffer, MAX_ERROR_LEN)

# 读取 C 函数写入的数据 (使用 .value 获取 bytes，然后解码)
# error_message = error_buffer.value.decode('utf-8')
# print(f"C 函数返回的错误信息: {error_message}")
```

总而言之，使用 `c_char_p` 的关键在于: 明确编码（使用 bytes），并时刻注意内存的生命周期。

如果您需要操作可变字符串， `create_string_buffer` 是您的好帮手
