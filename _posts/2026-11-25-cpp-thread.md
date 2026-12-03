---
title: C++ 多线程
key: 2026-11-25
tags: C++
---



<!--more-->

## 0x01 Linux 线程的创建

Linux 平台上使用 `pthread_create` 这个 API 来创建线程, 签名如下:

```c++
int pthread_create(pthread_t *thread,
  const pthread_attr_t *attr,
  void *(*start_routine) (void *),
  voidi *arg);
  
```

- `thread` 是一个输出参数, 如果线程创建成功, 则通过这个参数可以得到创建成功的线程 ID.
- `attr` 指定了该线程的属性, 一般被设置为 `NULL`, 表示使用默认属性;
- `start_routine` 指定了线程函数, 这个函数的调用必须是 `__cdecl`, 这是 C Declaration 的所需, `__cdecl` 是在 C/C++ 中定义全局函数时默认的调用方式. 在 Windows 上使用 `CreateThread` 创建线程函数时要求线程函数必须使用 `__stdcal` 调用方式, 但是定义的函数默认是 `__cdecl` 调用方式, 所以必须显式声明 Windows 的线程函数为 `__stdcall` 调用方式.

```c++
// 不显式指定函数调用方式, 默认为 __cdecl
void* start_routine(void* args) {

}

// 显式指定函数调用方式为 __cdecl
void* __codel start_routine(void* args) {

}
```

- 参数 `arg` 用于在创建线程时将某个参数传入线程函数中, 由于它是 void* 类型, 所以可以方便我们最大化地传入任意信息给线程函数; 对于代码的返回值, 如果创建成功则返回 0, 如果创建失败则返回相应的错误码, 常见的有 `EAGAIN`, `EINVAL`, `EPERM` .

示例:

```c++
#include <pthread.h>
#include <unistd.h>
#include <stdio.h>

void* threadfunc(void* arg) {
  while(1) {
    // 睡眠 1 秒
    sleep(1);
    printf("I am a New Threaed\n");
  }
  return NULL;
}

int main() {
  pthread_t threadid;
  pthread_create(&threadid, NULL, threadfunc, NULL);
  // 让主线程不要退出
  while (1) {

  }
  return 0;
}
```

## 0x02 Windows 线程的创建

在 Windows 上创建线程要用到 `CreateThread` 其函数签名如下: 

```c++
CreateThread(
    _In_opt_ LPSECURITY_ATTRIBUTES lpThreadAttributes,
    _In_ SIZE_T dwStackSize,
    _In_ LPTHREAD_START_ROUTINE lpStartAddress,
    _In_opt_ __drv_aliasesMem LPVOID lpParameter,
    _In_ DWORD dwCreationFlags,
    _Out_opt_ LPDWORD lpThreadId
    );
```

- `lpThreadAttributes` 表示线程的安全属性, 一般被设置为 `NULL`;
- `dwStackSize` 指线程的栈空间大小, 单位为字节数, 一般设置为 0 , 表示使用默认的大小;
- `lpStartAddress` 线程函数, 其类型是 `LPTHREAD_START_ROUTINE` (函数指针类型)定义如下 :

```++
typedef DWORD (WINAPI *PTHREAD_START_ROUTINE)(
    LPVOID lpThreadParameter
    );
typedef PTHREAD_START_ROUTINE LPTHREAD_START_ROUTINE;c++

```

在 Windows 上使用 CreateThread 创建的线程函数, 调用方式必须是 `__stdcall`:

```c++
DWORD __stdcall threadfunc(LPVOID lpThreaedParameter);
```

在 Windows 上, `WINAPI` 和 `CALLBACK` 这两个宏的值都是 `__stdcall`, 因此很多项目中看到的线程函数签名大多有如下写法: 

```c++
// 写法1
DWORD WINAPI threadfunc(LPVOID lpThreadParameter);

// 写法2
DWORD CALLBACK threadfunc(LPVOID lpThreadParameter);
```

- `lpParameter` 是传递给线程函数的参数, 和 Linux 下的 `arg` 一样, 实际上都是 `void*` 类型 (`LPVOID` 类型实际上是用 `typedef` 包装后的 `void *` 类型):

```c++
typedef void* LPVOID;
```

- `dwCreationFlags` 是一个 32 位无符号整型 (DWORD), 一般被设置为 0, 表示创建好线程后立即启动线程的运行; 如果不希望线程创建后立即执行, 可以设置为 4 (对应 Windows 定义的宏 `CREATE_SUSPENED`), 在需要时再使用 `ResumeThread` 这个 API 运行线程.

- `lpThreadId` 表示线程创建成功后返回的线程 ID, 一个 32 位无符号整数(DWORD) 的指针 (LPDWORD).

在 Windows 上使用句柄 (HANDLE 类型) 来管理线程对象, 句柄在本质上是内核句柄表中的索引值. 如果成功创建线程, 则返回该线程的句柄, 否则返回 `NULL`.

```c++

#include <Windows.h>
#include <stdio.h>


static DWORD WINAPI ThreadProc(LPVOID ipParameters) {
	while (true) {
		// 睡眠 1 秒, Windows 上的 Sleep 函数的时间单位是 毫秒.
		Sleep(1000);
		cout << "I am New Thread" << endl;
	}

	return 0;
}

static void thread_demo() {
	DWORD dwThreadID;
	HANDLE hThread = CreateThread(NULL,
		0,
		ThreadProc,
		NULL,
		0,
		&dwThreadID);
	if (hThread == NULL) {
		cout << "Failed to CreateThread" << endl;
		return;
	}
	// 权宜之计, 让主线程不要退出.
	while (true) {

	}
}

int main() {
  thread_demo();
  return 0;
}
```
## 0x03 Windows CRT 线程床架你函数.

CRT (C Runtime, C 运行时) 通俗地说就是 C 函数库. 在 Windows 上, 微软实现的 C 库也提供了一套用于创建线程的函数. 在实际项目开发中推荐使用这个函数来创建线程. 而不是用 `CreateThread` 函数.

Windows C 库创建线程时常用的函数时 `_beginthreadex`, 其声明位于 `process.h` 头文件中. 声明如下:

```c++
_ACRTIMP uintptr_t __cdecl _beginthreadex(
    _In_opt_  void*                    _Security,
    _In_      unsigned                 _StackSize,
    _In_      _beginthreadex_proc_type _StartAddress,
    _In_opt_  void*                    _ArgList,
    _In_      unsigned                 _InitFlag,
    _Out_opt_ unsigned*                _ThrdAddr
    );
```

用法:

```c++
#include <process.h>

unsigned int __stdcall threadfun(void* args) {
	while (true) {
		Sleep(1000);
		std::cout << "I am New Thread too." << endl;
	}
}

static void thread_demo2() {
	unsigned int threadid;
	_beginthreadex(0, 0, threadfun, 0, 0, &threadid);
	while(true) {}

}
```
## 0x04 C++11 提供的 std::thread 类

无论在 Linux 上还是 Windows 上创建线程的 API 都有一个非常不方便的地方, 就是线程函数签名必须使用规定的格式 (参数个数/类型/返回值都有要求). C++11 新标准引入了一个新的类 `std::thread` (需要包含头文件 `<thread>`), 使用这个类可以将任意签名形式的函数最为线程函数.

```c++

static void threadproc1() {
	while (true) {
		Sleep(1000);
		cout << "I am New Thread 1!" << endl;
	}
}

static void threadproc2(int a, int b) {
	while (true) {
		Sleep(1000);
		cout << "I am New Thread 2!" << endl;
	}
}

#include <thread>

static void thread_demo3() {
	
	std::thread t1(threadproc1);
	std::thread t2(threadproc2, 1, 2);
	while (true) {

	}
}

```

不过, `std::thread` 在使用上容易出错, 即 `std::thread` 对象在线程函数运行期间必须时有效的. 例如:

```c++

static void threadporc4() {
	while (true) {
		Sleep(1000);
		printf("I am New Thread 4. \n");
	}
}

static void thread_demo4() {
	std::thread t4(threadporc4);
}

int main() {
	thread_demo4();
	while (true) {
	}
	return 0;
}

```

如上, 在 `main()` 函数中调用了 `thread_demo4()` 函数, 在 `thread_demo4()` 函数中创建了一个线程, 貌似好像没什么问题, 但是实际运行时会崩溃. 原因是, `thread_demo4()` 函数结束后, `thread_demo4()` 中的局部变量 `t4` (线程对象) 被销毁, 而此时线程函数仍在运行.

所以在使用 `std::thread` 类时, 必须保证在线程函数 `thread_demo4()` 运行期间期线程对象 `t4` 有效.

`std::thread` 对象提供了一个 `detach()` 方法, 可以让线程对象与线程函数脱离关系, 这样即使线程对象被销毁, 也不影响线程函数的运行.

```c++
static void thread_demo4() {
	std::thread t4(threadporc4);
	t4.detach();
}
```
## 0x05 等待线程结束

### 1 在 Linux 下等待线程结束

Linux 线程库提供了 `pthread_join` 函数, 用来等待某线程的退出并接收它的返回值. 这种操作被称为 '汇接' (join). `pthread_join` 函数签名如下:

```c++
int pthread_join(pthread_t thread, void** retval);
```

- `thread` : 需要等待的线程 ID
- `retval` : 输出参数, 用于接收等待退出的线程的退出码 (Exit code)

可以调用 `pthread_exit` 退出线程时指定线程退出码, 也可以在线程函数中通过  `return` 返回线程退出码. `pthread_exit` 函数签名如下: 

```c++
#inclu9de <pthread.h>
void pthread_exit(void* vaule_ptr);
```
参数 `value_ptr` 的值可以通过 `pthread_join` 函数的第二个参数得到, 如果不需要使用这个参数, 可以设置位 `NULL`.

`pthread_join` 函数在等待目标线程退出期间会挂起当前线程 (调用 `pthreaed_join` 的线程), 被挂起的线程处于等待状态, 不会小号任何 CPU 时间片, 直到目标线程退出后, 调用 `pthread_join` 的线程才会被唤醒, 继续执行接下来的逻辑. 

### 2 在 Windows 下等待线程结束

### 3 C++11 提供的等待线程结束

c++11 的 `std::thread` 的 `join` 方法就是用来等待线程退出的方法. 使用这个函数时, 必须保证该线程处于**运行状态**.也就是说: 等待的线程必须时可以 join 的. 如果需要等待的线程已经退出, 则此时调用 `join` 方法, 程序就会崩溃. 因此 C++11 的线程库同时提供了一个 `joinable` 方法来判断某个线程是否可以 join.

```c++

```
