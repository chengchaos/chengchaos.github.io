---
title: Python 调用 C++ 代码
key: 2026-12-17
tags: C++ Python 
---

这里用 Ctypes 

<!--more-->
## 基础知识:ctypes库介绍

在 Python 中调用 C 函数,最常用的方法是使用 ctypes 库。这是 Python 的外部函数库(FFI),允许调用C兼容的动态链接库(.so、.dll等)。

### Ctypes 的基本用

以下是使用ctypes的基本步骤:
- 导入ctypes库
- 加载共享库
- 指定函数参数类型
- 调用C函数

示例代码:
```python
import ctypes

# 加载共享库
libc = ctypes.CDLL("libc.so.6")

# 指定参数类型
libc.printf.argtypes = [ctypes.c_char_p]

# 调用C函数
libc.printf(b"Hello, %s!\n", b"World")
```
###  ctypes 数据类型映射

了解Python类型和C类型的对应关系很重要:

| Python类型 | C类型    | ctypes类型  |
| ------     | ------- | ---------- | 
| `int`      | `int`    | `c_int`    |
| `float`    | `double` | `c_double` |
| `bytes`    | `char*`  | `c_char_p` |
| `bool`     | `bool`   | `c_bool`   |


> 注意:这只是部分映射,ctypes提供了更多类型。

###  ctypes 数据类型映射

了解Python类型和C类型的对应关系很重要:
Python类型 	C类型 	ctypes类型
int 	int 	c_int
float 	double 	c_double
bytes 	char* 	c_char_p
bool 	bool 	c_bool

注意:这只是部分映射,ctypes提供了更多类型。

## 示例

### Visual Studio 中开发

创建建项目 `->` 动态链接库 (DLL)

> libmathops.h

```c++
#pragma once

// libmathops.h

#define BUILD_TEST
#ifdef BUILD_TEST
#define API_SYMBOL __declspec(dllexport)
#else
#define API_SYMBOL __declspec(dllimport)
#endif

// extern "C"：管“名字怎么生成”（C 风格符号名，不做 C++ 修饰）。
// API_SYMBOL：管“符号是否导出/可见”（通常是 __declspec(dllexport) / __declspec(dllimport) 或 __attribute__((visibility("default"))) 的宏）。
#ifdef __cplusplus
extern "C" {
#endif
	API_SYMBOL int add(int a, int b);
	API_SYMBOL double multiply(double a, double b);
#ifdef __cplusplus
}
#endif
```

> libmathops.cpp

```c++
// libmathops.cpp

#include "stdio.h"
#include "pch.h"
#include "libmathops.h"

//#define DLLEXPORT extern "C" __declspec(dllexport)
#ifdef _WIN32
#define DLLEXPORT __declspec(dllexport)
#else
#define DLLEXPORT
#endif

#ifdef __cplusplus
extern "C" {
#endif
	DLLEXPORT int add(int a, int b) {
		return a + b;
	}

	DLLEXPORT double multiply(double a, double b) {
		return a * b;
	}
#ifdef __cplusplus
}
#endif

```

> use_math_ops.py

```py

import ctypes
import os

def main():

    current_dir = os.path.dirname(os.path.abspath(__file__))
    print(f"current dir: {current_dir}")
    print(f"os.name: {os.name}")

    if os.name == "posix":
        lib = ctypes.CDLL(os.path.join(current_dir, "libmathops.so"))
    elif os.name == "nt":
        print(f"os.path.join(current_dir, 'Dll2.dll') -> {os.path.join(current_dir, 'Dll2.dll')}")
        lib = ctypes.CDLL(os.path.join(current_dir, "Dll2.dll"))

    # 函数参数和返回类型
    lib.add.argtypes = [ctypes.c_int, ctypes.c_int]
    lib.add.restype = ctypes.c_int

    lib.multiply.argtypes = [ctypes.c_double, ctypes.c_double]
    lib.multiply.restype = ctypes.c_double

    # 调用
    result_add = lib.add(5, 3)
    result_multiply = lib.multiply(5, 3.0)

    print(f"result_add: {result_add}")
    print(f"result_multiply: {result_multiply}")

if __name__ == "__main__":
    main()

```


### C 语言

1. 创建一个名为math_ops.c的文件:

```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

double multiply(double a, double b) {
    return a * b;
}
```

2. 编译共享库

在Unix/Linux系统中:

```sh
gcc -shared -fPIC -o libmathops.so math_ops.c
```

在Windows系统中:

```sh
gcc -shared -o mathops.dll math_ops.c
```

## 高级技巧:结构体、回调和错误处理

### 使用结构体

C 结构体在 Python 中可以用 `ctypes.Structure` 表示:

```python
class Point(ctypes.Structure):
    _fields_ = [("x", ctypes.c_int),
                ("y", ctypes.c_int)]

# 假设有一个C函数 int distance(Point p1, Point p2)
lib.distance.argtypes = [Point, Point]
lib.distance.restype = ctypes.c_int

p1 = Point(x=1, y=2)
p2 = Point(x=4, y=6)
dist = lib.distance(p1, p2)
```

### 回调函数

Python 函数可以作为回调传递给 C 函数:

```python
CMPFUNC = ctypes.CFUNCTYPE(ctypes.c_int, 
  ctypes.POINTER(ctypes.c_int), ctypes.POINTER(ctypes.c_int))

def py_cmp_func(a, b):
    return a[0] - b[0]

cmp_func = CMPFUNC(py_cmp_func)
# 假设有一个C函数 void qsort(int* arr, size_t n, size_t size, int (*compar)(const void*, const void*))
lib.qsort.argtypes = [ctypes.POINTER(ctypes.c_int), ctypes.c_size_t, ctypes.c_size_t, CMPFUNC]
lib.qsort.restype = None

# 使用
arr = (ctypes.c_int * 5)(5, 2, 8, 1, 9)
lib.qsort(arr, len(arr), ctypes.sizeof(ctypes.c_int), cmp_func)

```

> 示例1

```c++
	DLLEXPORT
		int add3(int a, int b, int c, int (*f)(int, int)) {
		int d = f(b, c);
		return f(a, d);
	}
```

```python

import ctypes
import os

CMPFUNC = ctypes.CFUNCTYPE(ctypes.c_int,
                           ctypes.POINTER(ctypes.c_int),
                           ctypes.POINTER(ctypes.c_int))

CMPFUNC_1 = ctypes.CFUNCTYPE(ctypes.c_int, ctypes.c_int, ctypes.c_int)

def py_cmp_func(a, b):
    return a[0] - b[0]

def py_call_func(a, b) -> float:
    return a + b


cmp_func = CMPFUNC(py_cmp_func)

cmp_func_1 = CMPFUNC_1(py_call_func)


# 假设有一个 C 函数
# void qsort(int* arr, size_t n,
#     size_t size, int (*compar) (const void*, const void*))

# int add3(int a, int b, int c, int (*f)(int, int));

def main():

    current_dir = os.path.dirname(os.path.abspath(__file__))
    print(f"current dir: {current_dir}")
    print(f"os.name: {os.name}")

    if os.name == "posix":
        lib = ctypes.CDLL(os.path.join(current_dir, "libmathops.so"))
    elif os.name == "nt":
        print(f"os.path.join(current_dir, 'Dll2.dll') -> {os.path.join(current_dir, 'Dll2.dll')}")
        lib = ctypes.CDLL(os.path.join(current_dir, "Dll2.dll"))

    # 函数参数和返回类型
    lib.add.argtypes = [ctypes.c_int, ctypes.c_int]
    lib.add.restype = ctypes.c_int

    lib.multiply.argtypes = [ctypes.c_double, ctypes.c_double]
    lib.multiply.restype = ctypes.c_double

    lib.add3.argtypes = [ctypes.c_int, ctypes.c_int, ctypes.c_int,
                         CMPFUNC_1]
    lib.add3.restype = ctypes.c_int

    # 调用
    result_add = lib.add(5, 3)
    result_multiply = lib.multiply(5, 3.0)

    result_add3 = lib.add3(2, 2, 2, cmp_func_1)

    print(f"result_add: {result_add}")
    print(f"result_multiply: {result_multiply}")
    print(f"result_add3: {result_add3}")

if __name__ == "__main__":
    main()

```

### 错误处理

C 函数可能会设置 errno 来指示错误。在 Python 中,我们可以这样处理:

```python
import errno

errno_location = libc.__errno_location
errno_location.restype = ctypes.POINTER(ctypes.c_int)

def get_errno():
    return errno_location().contents.value

# 使用
result = lib.some_c_function()
if result == -1:
    err = get_errno()
    print(f"Error occurred: {os.strerror(err)}")


```


## 参考(and 照抄)

- [Python调用C函数的完整指南:从入门到精通](https://yaoweibin.cn/python%e8%b0%83%e7%94%a8c%e5%87%bd%e6%95%b0%e7%9a%84%e5%ae%8c%e6%95%b4%e6%8c%87%e5%8d%97%e4%bb%8e%e5%85%a5%e9%97%a8%e5%88%b0%e7%b2%be%e9%80%9a/)


- 英语
- 阅读
- 体能
- 与人打交道
