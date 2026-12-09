---
title: C++ 中的 htonl 和 htons
key: 2026-12-09
tags: C++ network socket
---

`htonl` 和 `htons` 是网络编程里用来做字节序转换的两个函数，名字来自 "host to network long / short"。

<!--more-->

## 名称拆解
- **h** = host（主机字节序）
- **to** = 转换到
- **n** = network（网络字节序）
- **l** = long（32 位整数）
- **s** = short（16 位整数）

所以 `htonl` 读作 "host to network long"，`htons` 读作 "host to network short"。相应地还有反向的 `ntohl`、`ntohs`（network to host）。

## 为什么需要转换

不同 CPU 架构存放多字节整数时，字节顺序不一样：
- **小端（little-endian）**：低位字节放在低地址，x86/x64 都是这种。
- **大端（big-endian）**：高位字节放在低地址，部分 ARM、PowerPC 等是这种。

网络协议规定**统一使用大端序**（也叫网络字节序）。所以你把本机的一个整数塞进 `sockaddr_in` 等结构体发给对方之前，必须转成网络字节序，否则对方收到后按大端解析就会得到错误的值。反过来，收到数据后要用 `ntohl`/`ntohs` 转回本机字节序。

## 用法区别

| 函数 | 处理的数据 | 典型用途 |
|---|---|---|
| `htons` | 16 位（`uint16_t`） | 端口号，如 `htons(8080)` |
| `htonl` | 32 位（`uint32_t`） | IPv4 地址的整数形式，如 `htonl(INADDR_ANY)` |

你之前写的代码里就有典型例子：

```cpp
addr.sin_port = htons(8080);        // 端口是 16 位
addr.sin_addr.s_addr = htonl(INADDR_ANY);  // 地址是 32 位
```

## 两个注意点

1. **如果本机本来就是大端**，这两个函数会原样返回，不做任何字节交换。所以它们在任何架构上调用都是安全的。
2. **不要对 `inet_pton` 转换后的结果再调 `htonl`**。`inet_pton`/`InetPton` 已经直接产出网络字节序的地址了，再转一次就错了。`htonl` 主要用于 `INADDR_ANY` 这类常量，或者你自己手动构造的整数地址。

在 Windows 上这两个函数同样可用，头文件是 `<winsock2.h>`，不需要额外链接别的库（`ws2_32` 已经覆盖）。

## 参考(and 照抄)

- deepseek
