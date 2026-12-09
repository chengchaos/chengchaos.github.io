---
title: C++ 中的网络编程
key: 2026-12-09
tags: C++ network socket
---

下面，我们将详细介绍网络的原理以及具体实现。

<!--more-->

## socket 函数

Windows 和 Linux 上常用的 Socket API 函数并不多，除了特定操作系统提供的一些基于自身系统特性的API，
大多数 socket API 都源于 BSD Socket（Berkeley Sockets，伯克利套接字），因此这些 socket
函数在不同的平台上都有相似的签名和参数。

一个 `socket` 句柄，在 Windows 上叫作 "socket"，在 Linux 上叫作 "file descriptor"（即fd）。

## socket 函数列表
| 函数名称 | 简单说明 | 
| -------- | -------- |
| `socket` | 创造某种类型的 Socket |
| `bind` | 将一个 `socket` 绑定到一个 IP 与端口的二元组上 | 
| `listen` | 将一个 `socket` 变为监听状态 |
| `connect` | 试图建立一个 TCP 连接, 一般用于客户端 |
| `accept` | 尝试接收一个连接, 一般用于服务端 |
| `send` | 通过一个 `socket` 发送数据 |
| `recv` | 通过一个 `socket`  接收数据 |
| `select` | 判断一个 `socket` 上的读写和异常事件 |
| `gethostbyname` | 通过域名获取机器地址 |
| `close` | 关闭一个 Socket, 回收该 `socket` 对应的资源, 在 Windows 中对应的是 `closesocket` |
| `shutdown` | 关闭 `select` 收发通道 |
| `setsockopt` | 设置一个 Socket 选项 |
| `getsockopt` | 获取一个 Socket 选项 |

查看 `socket` 函数的帮助信息
- Linux 可以使用 `man` 命令

## TCP 网络通信的基本流程

服务器端:

- 调用 `socket` 函数创建 Socket.
- 调用 `bind` 函数将 Socket 绑定到 IP 和端口的二元组上.
- 调用 `listen` 函数开启监听.
- 当有客户端请求连接上来时, 调用 `accept` 函数接受连接, 产生一个新的 Socket (客户端的 Socket).
- 基于新产生的 Socket 调用 `send` 或 `recv` 函数, 开始与客户端进行数据交流.
- 通信结束后, 调用 `close` 函数关闭 Socket.

客户端:

- 调用 `socket` 函数创建 Socket.
- 调用 `connect `函数尝试连接服务器.
- 连接成功后调用 `send` 或 `recv` 函数, 开始与服务端进行数据交流.
- 通信结束后, 调用 `close` 函数关闭 Socket.

## 示例代码

```c++
// win_socket_01.cpp : 此文件包含 "main" 函数。程序执行将在此处开始并结束。
// 不要试图在 Windows 上寻找或下载 <sys/socket.h>，正确的做法是修改代码，在 Windows 平台下包含对应的头文件。
// 在 Windows 下，你需要使用 <winsock2.h> 和 <ws2tcpip.h> 来替代 Linux 下的 socket 相关头文件。

#ifdef _WIN32
    #include <winsock2.h>
    #include <ws2tcpip.h>
    #pragma comment(lib, "ws2_32.lib") // 告诉链接器链接 Winsock 库
#define GetSocketError() WSAGetLastError()
#define CLOSE_SOCKET(s) closesocket(s) // Linux 和 Windows 的关闭函数不同, 这里统一一个. 
#define INVALID_SOCKET_VALUE INVALID_SOCKET
typedef SOCKET SOCKET_TYPE;

#else

    #include <sys/socket.h>
    #include <netinet/in.h>
    #include <arpa/inet.h>
    #include <unistd.h>
    #include <ws2tcpip.h>
#define GetSocketError() errorno
#define CLOSE_SOCKET(s) close(s) // Linux 和 Windows 的关闭函数不同, 这里统一一个. 
#definie SOCKET_ERROR (-1)
#define INVALID_SOCKET_VALUE (-1)
typedef int SOCKET_TYPE;
#endif


#include <iostream>
#include <string>


constexpr auto SERVER_ADDRESS = "127.0.0.1";
constexpr auto SERVER_PORT = 3000;
constexpr auto SEND_DATA = "Hello, My name is Cheng Chao.";


// WSA: Windows Socket API.
// WSAStartup 是 Windows API 提供的 C 函数，声明在全局命名空间里。正常情况下直接写 
// WSAStartup()
// 就能找到它。加::的意义在于消除歧义：当当前作用域里存在同名的东西时，::强制编译器去全局找。
static void UninitSocket() {
    ::WSACleanup();
}

static bool InitSocket() {
    // 指定版本号
    WORD wVersionRequested = MAKEWORD(2, 2);
    WSADATA wsaData{};
    int nErrorID = ::WSAStartup(wVersionRequested, &wsaData);
    if (nErrorID != 0) {
        return false;
    }
    if (LOBYTE(wsaData.wVersion) != 2 || HIBYTE(wsaData.wVersion) != 2) {
        UninitSocket();
        return false;
    }
    return true;
}

static bool InitSocket_v0() {
    // Windows 使用套接字前必须调用 WSAStartup，否则所有 socket 函数都会失败。
    // 如果你还没加，需要在 main 函数开头初始化：
    WSADATA wsaData;
    if (::WSAStartup(MAKEWORD(2, 2), &wsaData) != 0) {
        std::cerr << "Invoke WSAStartup fialure. " << std::endl;
        return false;
    }
    return true;
}


static int Server() {
    // 1. 创建一个监听 Socket
    // Windows 的 socket 函数定义在 <winsock2.h> 中，它接受的套接字类型参数是 
    // SOCK_STREAM（用于 TCP）或 SOCK_DGRAM（用于 UDP）等。_LOCK_STREAM 并
    // 非标准或 Windows 定义的常量，编译器自然会报错。
    // 另外，Windows 下 socket 返回的句柄类型是 SOCKET，失败时返回 INVALID_SOCKET，
    // 而不是 Linux 下的 int 和 -1。虽然用 int 接收通常也能编译，但为了类型正确和跨平台兼容，
    // 建议后续一并修正。
    SOCKET_TYPE listenfd = socket(AF_INET, SOCK_STREAM, 0);
    if (listenfd == INVALID_SOCKET_VALUE) {
        std::cerr << "Create listen socket error: " << GetSocketError() << std::endl;
        return -1;
    }
    std::cout << "Create listen socket ... [OK]" << std::endl;

    // 2. 初始化服务器地址
    struct sockaddr_in bindaddr;
    bindaddr.sin_family = AF_INET;
    bindaddr.sin_addr.s_addr = htonl(INADDR_ANY);
    bindaddr.sin_port = htons(SERVER_PORT);
    
    if (bind(listenfd, (struct sockaddr*)&bindaddr, sizeof(bindaddr)) == -1) {
        std::cerr << "Bind listen socket error. " << std::endl;
        return -1;
    }
    std::cout << "Bind listen socket " << bindaddr.sin_addr.s_addr << ":" << bindaddr.sin_port << " ... [OK]" << std::endl;

    // 3. 启动监听
    if (listen(listenfd, SOMAXCONN) == -1) {
        std::cerr << "Listen error. " << std::endl;
        return -1;
    }
    std::cout << "Listen ... " << std::endl;

    while (true) {
        struct sockaddr_in clientaddr {};
        socklen_t clientaddrlen = sizeof(clientaddr);
        // 4. 接受客户端连接
        SOCKET_TYPE clientfd = accept(listenfd, (struct sockaddr*)&clientaddr, &clientaddrlen);
        if (clientfd != INVALID_SOCKET_VALUE) {
            char recvBuf[32]{};
            // 5. 从客户端接收数据
            int ret = recv(clientfd, recvBuf, 32, 0);
            if (ret > 0) {
                std::cout << "Recv data from client, data: " << recvBuf << std::endl;
                // 6. 将收到的数据原封不动地发给客户端
                ret = send(clientfd, recvBuf, static_cast<int>(strlen(recvBuf)), 0);
                if (ret != strlen(recvBuf)) {
                    std::cerr << "Send data error. " << std::endl;
                }
                else {
                    std::cout << "Send data to client successfully, data: " << recvBuf << std::endl;
                }
            }
            else {
                std::cerr << "Recv data error." << std::endl;
            }
            CLOSE_SOCKET(clientfd);
        }

        return 0;
    }

    // 7. 关闭监听 socket
    CLOSE_SOCKET(listenfd);
}



static int Client() {
    // 1. 创建一个 socket
    SOCKET_TYPE clientfd = socket(AF_INET, SOCK_STREAM, 0);
    if (clientfd == INVALID_SOCKET_VALUE) {
        std::cerr << "Create client socket error. " << std::endl;
        return -1;
    }
    std::cout << "Create client socket OK." << std::endl;
    // 2. 连接服务器
    struct sockaddr_in serveraddr {};
    serveraddr.sin_family = AF_INET;
    //serveraddr.sin_addr.s_addr = inet_addr(SERVER_ADDRESS);
    // 如果转换成功，InetPton 返回 1；失败返回 0 或 -1
    if (InetPtonA(AF_INET, SERVER_ADDRESS, &serveraddr.sin_addr) != 1) {
        // 处理无效 IP 地址
        std::cerr << "Invalid IP Addr: " << SERVER_ADDRESS << std::endl;
        return -1;
    }

    serveraddr.sin_port = htons(SERVER_PORT);

    if (connect(clientfd, (struct sockaddr*)&serveraddr, sizeof(serveraddr)) == INVALID_SOCKET_VALUE) {
        std::cerr << "Connect socket error. " << std::endl;
        return -1;
    }

    // 3. 向服务器发送数据
    int ret = send(clientfd, SEND_DATA, static_cast<int>(strlen(SEND_DATA)), 0);
    if (ret != strlen(SEND_DATA)) {
        std::cerr << "Send data error. " << std::endl;
        return -1;
    }

    std::cout << "Send data suuccessfully, data: " << SEND_DATA << std::endl;

    // 4. 从服务器收取数据
    char recvBuf[32]{ 0 };
    ret = recv(clientfd, recvBuf, 32, 0);
    if (ret > 0) {
        std::cout << "Recv data successfully. data: " << recvBuf << std::endl;
    }
    else {
        std::cerr << "Recv data error, data: " << recvBuf << std::endl;
    }
    // 5. 关闭
    CLOSE_SOCKET(clientfd);

    return 0;
}

int main(int argc, char* argv[]) {

    if (not InitSocket()) {
        return -1;
    }

    if (argc == 1) {
        int server_status = Server();

        if (0 != server_status) {
            return server_status;
        }
    } else {
        int client_status = Client();
    }


    UninitSocket();

    return 0;
}

```

输入与输出:

```sh
## Server
.\win_socket_01.exe
Create listen socket ... [OK]
Bind listen socket 0:47115 ... [OK]
Listen ...
Recv data from client, data: Hello, My name is Cheng Chao.
Send data to client successfully, data: Hello, My name is Cheng Chao.

## Client
.\win_socket_01.exe c
Create client socket OK.
Send data suuccessfully, data: Hello, My name is Cheng Chao.
Recv data successfully. data: Hello, My name is Cheng Chao.
```

## 跨平台时 socket 函数用法

这里说的跨平台，指的是在 Windows和 Linux上使用相关 socket 函数，虽然二者的设计均参考了 Berkeley Sockets，但是在演化过程中仍然存在不少区别，这里整理了一些常见的注意事项。

### socket 数据类型

在 Windows上，一个 Socket 对象的类型是 `SOCKET`，它是一个句柄对象（本质上也是 `int` 类型）。
在 Linux 上，一个 Socket 对象的类型是 `int`。我们习惯将 Socket 对象在 Windows 上称为 `socket`，在 Linux 上称为 
`fd` 。所以在很多网络库中使用了如下定义来包裹一个跨平台使用的 Socket 类型：

```c++
#ifdef _WIN32
typedef SOCKET SOCKET_TYPE;
#else
typedef int SOCKET_TYPE;
#endif
```

这样就可以同时在 Windows 和 Linux 上使用 `SOCKET_TYPE` 类型代表 Socket 了。

无论是 Windows 还是 Linux，创建一个套接字的函数 `socket` 调用失败时均会返回 `-1`。Windows 为这种情形定义了一个
 `INVALID_HANDLE` 宏：
 
```C++
 /*
 * This is used instead of -1, since the
 * SOCKET type is unsigned.
 */
#define INVALID_SOCKET  (SOCKET)(~0)
#define SOCKET_ERROR            (-1)
```
 
 
在 Linux 上不存在 `INVALID_HANDLE` 宏，我们可以通过以下语句定义它。

```c++
#ifdef _WIN32

#define INVALID_SOCKET_VALUE INVALID_SOCKET
typedef SOCKET SOCKET_TYPE;

#else

#define INVALID_SOCKET_VALUE (-1)
typedef int SOCKET_TYPE;

#endif
```

### 在 Windows 上调用 socket 函数

Linux 程序可以直接使用 `socket` 函数，但是对于 Windows 平台，必须先调用 `WSAStartup` 函数显式地将与 `socket` 函数相关的 dll 文件加载到进程地址空间中，在程序退出时需要调用 `WSACleanup` 函数卸载相关的 dll 文件。

这两个函数的用法示例如下：

```c++
static void UninitSocket() {
    ::WSACleanup();
}

static bool InitSocket() {
    // 指定版本号
    WORD wVersionRequested = MAKEWORD(2, 2);
    WSADATA wsaData{};
    int nErrorID = ::WSAStartup(wVersionRequested, &wsaData);
    if (nErrorID != 0) {
        return false;
    }
    if (LOBYTE(wsaData.wVersion) != 2 || HIBYTE(wsaData.wVersion) != 2) {
        UninitSocket();
        return false;
    }
    return true;
}
```

需要注意的是，`WSAStartup` 函数和 `WSACleanup` 函数是进程相关的，任何一个线程都可以调用。
对于 `WSAStartup` 函数，某个线程调用一次之后，其他线程可以正常使用；反过来，如果某个线程不再使
用相关的 `socket` 函数，则其调用 `WSACleanup` 函数时，会导致其他线程无法继续使用相关的 `socket` 函数。
因此，我们在调用 `WSACleanup` 函数之前应该确保整个程序不再有使用 `socket`函数的地方。
鉴于此，一般在进程退出时才调用该函数。

### 关闭 socket 函数

出于历史原因，Windows 从来没有以良好兼容的方式实现 Berkeley 套接字API。
关闭套接字的接口时，在 Linux（Unix）中使用 `close` 函数，在 Windows 中使用 `closesocket` 函数，
问题是 `Windows` 也定义了一个 `close` 函数，该函数还不能用于关闭 `socket`。
如果调用该函数关闭 `socket`，则会导致程序崩溃。这是让很多开发者犯错的地方。可以这样进行包装：


这样在 Linux 上就可以使用 `closesocket` 关闭 `socket` 了。

```c++
#ifdef _WIN32

#define CLOSE_SOCKET(s) closesocket(s) // Linux 和 Windows 的关闭函数不同, 这里统一一个. 


#else

#define CLOSE_SOCKET(s) close(s) // Linux 和 Windows 的关闭函数不同, 这里统一一个. 

#endif
```

### 获取 socket 函数的错误码

若某个 `socket` 函数调用失败时，在 Windows 上则需要调用 `WSAGetLastError()` 这个 API 获取错误码，在 Linux 上则直接使用 `errno` 变量获取错误码。所以我们可能会在一些网络库中看到如下代码：

```c++
#ifdef _WIN32
#define GetSocketError() WSAGetLastError()

#else

#define GetSocketError() errorno
#endif
```
这样就可以使用 `GetSocketError()` 函数统一进行处理了。


### socket 函数的返回值

无论是 Windows 还是 Linux，大多数 `socket` 函数在调用失败后都会
返回 `-1`，在 Windows 上为这种情形专门定义了一个宏 `SOCKET_ERROR`：

```c++
#define SOCKET_ERROR (-1)
```

可以在Linux上也定义这样一个宏，这样就方便统一书写了：

```c++
#ifndef WIN32
#define SOCKET_ERROR (-1)
#endif
```

### select 函数第 1 个参数问题

`select` 函数的原型如下:

```c++
int select(int nfds,
  fd_set *readfds,
  fd_set *writefds,
  fd_set *exceptfds,
  struct timeval *timeout);
```

使用示例:

```c++
fd_set writerset;
FD_ZERO(&writeset);
FD_SET(m_hSocket, &writeset);
struct timeval tv;
tv.tv_sec = 3;
tv.tv_usec = 100;
select(m_hSocket + 1, NULL, &writeset, NULL, &tv);

```

无论是 Windows 还是 Linux，`select` 函数的参数 `readfds`、`writefds` 和 `exceptfds` 都是一个包含一组 `socket` 描述符数组的结构体。

在 Linux 上，第 1 个参数 `nfds` 必须被设置为 `readfds`、`writefds` 或 `exceptfds`，所有 `socket` 描述符句柄中的最大值都加 1。但是在 Windows 上，`select` 函数不使用第 1 个参数 `nfds`，可以随意设置，这个参数用于保持与 Berkeley 套接字兼容。

一般为了兼容，在 Windows 上也会将这个参数的值设置为这三个 `fd_se`t 集合中的最大套接字值加 1。

### 错误码 WSAEWOULDBLOCK 和 EWOULDBLOCK

在某些套接字的函数操作不能立即完成时，在 Windows 上会返回错误码 `WSAEWOULDBLOCK`，该错误码在 Linux 上对应错误码 
`EWOULDBLOCK`（在Linux还存在一个错误码 `EAGAIN`，与此同义）。

为了统一写法，我们可以在 Windows 上使用如下代码来兼容：

```c++
#ifdef WIN32
#define EWOULDBLOCK WSAEWOULDBLOCK
#endif
```

对于 I/O 复用技术，Windows 和 Linux 都支持 `select` 模型；

Linux 特有的 `poll`、`epoll` 模型；Windows 特有的 `WSAPoll` 和完成端口模型 （IOCP）。

此外，在 Windows 和 Linux 上有许多自己特有的 API 和网络通信模
型，Windows 自我扩展的套接字函数一般以 `WSA`（Windows Socket
API）开头，例如 `WSASend`、`WSARecv` 等。Windows 提供了方便使用的 `WSAEventSelect` 和 `WSAAsyncSelect` 等网络通信模型，Linux 则提供了 `accept4`、`socketpair` 等方便使用的 API。总之，二者的发展相互借鉴，无所谓孰优孰劣。

## bind 函数

上面的代码, `bind` 的地址使用了一个宏叫 `INADDR_ANY`, 如果比关系 bind 的 IP, 则可以使用 `INADDR_ANY` (IPv6 是 `in6addr_any` ), 底层的服务会自动选择一个合适的 IP 地址, 相当于地址 `0.0.0.0`.

### bind 函数的端口号

Unix 系统一般规定端口号为 1024 以下的端口是保留端口，不建议用户程序使用。

而对于 Windows 系统，MSDN 甚至明确地说明：Vista 及以后的 Windows，可用的动态端口范围是 49152～65535；而 Windows Server 及更早的系统，可用的动态端口范围是 1025～5000（我们可以通过修改注册表来改变这一设置）。

## select 函数的用法和原理

`select` 函数是网络通信编程中很常用的一个函数，我们应该熟练掌握它。虽然它是 BSD 标准之一的 `socket` 函数，但在 Linux 和 Windows 上，其行为表现还是有点区别的。先来看看 Linux 上的 `select` 函数。

### Linux 上的 select 函数

`select` 函数用于检测在一组 `socket` 中是否有事件就绪。这里的事件就绪一般分为如下三类。

- 读事件就绪
  - 在 `socket` 内核中，接收缓冲区中的字节数大于或等于低水位标记 `SO_RCVLOWAT`，此时调用 `recv` 或 `read` 函数可以无阻塞地读该文件描述符，并且返回值大于 0。
  - TCP 连接的对端关闭连接，此时本端调用 `recv` 或 `read` 函数对 `socket` 进行读操作，`recv` 或 `read`函数会返回 0 值。
  - 在监听 `socket` 上有新的连接请求。
  - 在 `socket` 上有未处理的错误。
- 写事件就绪
  - 在 `socket` 内核中，发送缓冲区中的可用字节数（发送缓冲区的空闲位置大小）大于或等于低水位标记 `SO_SNDLOWAT` 时，可以无阻塞地写，并且返回值大 于0。
  - `socket` 的写操作被关闭（调用了 `close` 或 `shutdown` 函数）时，对一个写操作被关闭的 `socket`进行写操作，会触发 `SIGPIPE`信号。
  - `socket` 使用非阻塞 `connect` 连接成功或失败时。
- 异常事件就绪

在 `socket` 上收到带外数据, 函数签名如下:

```c++
#if INCL_WINSOCK_API_PROTOTYPES
WINSOCK_API_LINKAGE
int
WSAAPI
select(
    _In_ int nfds,
    _Inout_opt_ fd_set FAR * readfds,
    _Inout_opt_ fd_set FAR * writefds,
    _Inout_opt_ fd_set FAR * exceptfds,
    _In_opt_ const struct timeval FAR * timeout
    );
#endif /* INCL_WINSOCK_API_PROTOTYPES */
```

对其中的参数说明如下。
- `nfds`： Linux 上的 `socket` 也叫作 `fd`，将这个参数的值设置为所有需要使用 `select` 函数检测事件的 `fd` 中的最大值加 1。
- `readfds`： 需要监听可读事件的 `fd` 集合。
- `writefds`： 需要监听可写事件的 `fd` 集合。
- `exceptfds`： 需要监听异常事件的 `fd` 集合。
- `timeout`： 超时时间，即在这个参数设定的时间内检测这些 `fd` 的事件，超过这个时间后，`select` 函数将立即返回。这是一个 `timeval` 类型的结构体，其定义如下：

```c++
/*
 * Structure used in select() call, taken from the BSD file sys/time.h.
 */
struct timeval {
        long    tv_sec;         /* seconds */
        long    tv_usec;        /* and microseconds */
};

```

`select` 函数的总超时时间是 `timeout->tv_sec` 和 `timeout->tv_usec` 的和，前者的时间单位是秒，后者的时间单位是**微秒**。

... 待补充 ...


## socket 的阻塞模式和非阻塞模式.

... 待补充 ...

## 参考(and 照抄)

- C++ 服务器开发精髓
