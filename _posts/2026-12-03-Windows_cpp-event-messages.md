---
title: Windows 中用 C++ 通过 Event 进行跨进程通讯
key: 2026-12-03
tags: C++ Windows Event
---

Windows 中, 只要在创建事件时, 事件名相同, 就会得到同一个事件的句柄, 以此为基础可以进行跨进程通讯.



<!--more-->

先看一下msdn上的定义和解释(下面我大概翻译了一下, 具体内容参阅 : <https://docs.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-createeventa>)

### 定义

```c++
HANDLE CreateEventA(
  [in, optional] LPSECURITY_ATTRIBUTES lpEventAttributes,
  [in]           BOOL                  bManualReset,
  [in]           BOOL                  bInitialState,
  [in, optional] LPCSTR                lpName
);
```

### 参数

`[in, optional] lpEventAttributes`

SECURITY_ATTRIBUTES 结构体的指针. 如果此参数为 **NULL**, 则创建的 Event 不能被子进程继承.

`[in] bManualReset`

该参数指明创建的 Event 当被激活后会不会自动复位, 如果这个参数为 **FALSE**, 则每次事件被激活后, 需要手动调用 `ResetEvent` 来将事件复位.

`[in] bInitialState`

如果该参数为 **TRUE**, 则 Event 创建后的初始状态即为激活态.

`[in, optional] lpName`

Event 的名称, 最大长度为 **MAX_PATH** 个字符且这个名称是大小写敏感的.

当要 Create 一个 `lpName` 已经存在的 Event 时,要确保程序拥有 `EVENT_ALL_ACCESS` 权限. 在 Create 已经创建了的 Event 时, 由于事件已经被创建, 当前函数调用中的 `bManualReset` 参数和 `bInitialState` 参数会被忽略, 与此同时,  `lpEventAttributes` 参数将只能决定这个 Event 能否被子进程进程, 而 `SECURITY_ATTRIBUTES` 中的安全描述符属性会被忽略.

如果一个拥有 `lpName` 的 HANDLE 已经被与 CreateEvent 相同命名空间中的其它函数( `CreateMutex` 等等 )创建, 再次 Create 相同的 `lpName` 就会导致函数失败, 同时 `GetLastError` 返回 ERROR_INVALID_HANDLE. 此处还是比较容易理解的, 我们创建一把名为"张三"的锁, 然后再创建一个名为"张三"的事件, Windows 不允许这种事情发生.

如果不想让创建的Event成为公共的, 参阅 : <https://docs.microsoft.com/zh-cn/windows/win32/termserv/kernel-object-namespaces>  和  <https://docs.microsoft.com/zh-cn/windows/win32/sync/object-namespaces>

### 返回值

成功返回 HANDLE, 失败返回 NULL. 可以使用 `GetLastError` 来检查错误

## 示例

```c++

#include <Windows.h>

int ev1() {
	HANDLE hEvent = CreateEvent(NULL, FALSE, FALSE,  L"helloworld");

	while (1) {
		std::cout << "set event: helloworld" << std::endl;
		SetEvent(hEvent);
		Sleep(5000);
	}

	return 0;
}

int ev2() {

	HANDLE hEvent = CreateEvent(NULL, FALSE, FALSE, L"helloworld");
	while (1) {
		WaitForSingleObject(hEvent, INFINITE);
		std::cout << "event: helloworld" << std::endl;
		ResetEvent(hEvent);
	}
	return 0;
}
```

## Deepseek 解释

你现在的代码只用了**命名事件（Event）**，它本质上是一个“信号旗”：只能告诉对方“事情发生了”，但**不能携带任何数据**。要传递自定义数据，需要换一种能传输字节的 IPC 机制。

针对你的场景（同一台机器上的两个进程），最直接、最常用的选择是**命名管道（Named Pipe）**。它允许双方像读写文件一样收发数据，并且 Windows 提供了现成的消息模式，能帮你保留每条消息的边界。

### 为什么命名事件不够用
`CreateEvent` 创建的是同步对象，跨进程打开同名事件确实可以通信，但它传递的信息量只有“有信号 / 无信号”两种状态。你无法把一段字符串、一个结构体塞进 Event 里让另一个进程读取。

### 推荐方案：命名管道
命名管道是 Windows 上同机进程间通信的首选方案之一。它的核心流程是：
- **服务端**（比如你的 ev2）用 `CreateNamedPipe` 创建一个带名字的管道，然后 `ConnectNamedPipe` 等待客户端连上来。
- **客户端**（比如你的 ev1）用 `CreateFile` 打开 `\\.\pipe\你的管道名`，双方连接建立。
- 之后双方都可以用 `WriteFile` / `ReadFile` 收发任意数据。

和你现在的 Event 方案相比，管道可以直接传数据，而且如果指定了 `PIPE_TYPE_MESSAGE` 模式，每次 `WriteFile` 写入的内容会被对方当作一条完整消息接收，不需要你自己处理“从哪里断句”的问题。

### 如果坚持用 Event + 共享内存
还有一种组合方案：用**共享内存**（`CreateFileMapping` + `MapViewOfFile`）存放实际数据，用**命名事件**做“数据写好了”的同步通知。服务端往共享内存写数据，然后 `SetEvent`；客户端等到 Event 后，从共享内存读数据。这种方式性能最高，但同步逻辑全要你自己保证，比管道复杂不少，适合传输大量高频数据（比如图像帧）。对你目前“传自定义数据”的需求，管道更省事。

### 一个最小改动思路
你不需要把两个进程完全重写。可以保留 Event 做“通知”，把数据本身通过管道传：
1. ev1（发送方）启动时，除了创建 Event，再作为**客户端**连接到一个命名管道。
2. ev2（接收方）作为**服务端**创建管道并等待连接。
3. ev1 想发数据时：先把数据 `WriteFile` 到管道，再 `SetEvent` 通知 ev2。
4. ev2 等到 Event 后，从管道 `ReadFile` 把数据读出来。

这样你原来的 Event 逻辑基本不动，只是把“空信号”升级成了“信号 + 数据”。如果你需要，我可以给你一份基于命名管道的 C++ 最小收发示例代码。
