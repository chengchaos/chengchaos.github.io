---
title: Visual Studio Code 设置 C++ 开发环境
key: 2026-12-02
tags: C++
---

参考: [VSCode配置C/C++环境](https://zhuanlan.zhihu.com/p/87864677)

在 VSCode 中配置 C++ 环境的关键步骤是：安装 VS Code、安装 MinGW‑w64 或 MSYS2 编译器、配置环境变量（如 C:\msys64\ucrt64\bin）、安装 C/C++ 扩展，并生成 `c_cpp_properties.json`、`tasks.json`、`launch.json` 来完成编译与调试。

<!--more-->

## 1 安装 VS Code

略 ...

## 2 安装 C++ 编译器 (MinGW-64 或 MSYS2)

> 推荐: (MSYS2)

- 下载 MSYS2 [Getting Started](https://www.msys2.org/)
- 安装

安装后运行 MSYS2 终端, 执行:

```sh
pacman -S --needed base-devel mingw-w64-ucrt-x86_64-toolchain

```

加入路径到环境变量:

```sh
C:\msys64\ucrt64\bin
```

在 CMD 中验证

```sh
gcc --version
g++ --version
gdb --version


C:\msys64\ucrt64>bin\g++ --version
g++ (Rev7, Built by MSYS2 project) 16.2.0
Copyright (C) 2026 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.


```

备选：MinGW‑w64

从 MinGW‑w64 或 SourceForge 下载对应版本。
安装路径必须 无空格、无中文（如 D:\mingw64）。 知乎知乎
将 bin 目录加入 PATH。
CMD 输入 g++ -v 验证安装成功。

## 3 安装 VSCode C/C++ 扩展

在扩展商店搜索并安装：

- C/C++ Extension Pack（包含 IntelliSense、调试支持等）
- 可选：Chinese (Simplified) 汉化插件

## 4 配置 VSCode 的 C++ 环境

1. 生成 c_cpp_properties.json（配置编译器路径）

按 `Ctrl+Shift+P` → 输入 `C/C++: Edit Configurations (UI)`

设置: 

生成的文件位于 .vscode/c_cpp_properties.json。

```json
{
    "configurations": [
        {
            "name": "Win32",
            "includePath": [
                "${workspaceFolder}/**",
                "${vcpkgRoot}/x64-windows/include"
            ],
            "defines": [
                "_DEBUG",
                "UNICODE",
                "_UNICODE"
            ],
            "windowsSdkVersion": "10.0.26100.0",
            "compilerPath": "C:/msys64/ucrt64/bin/g++.exe",
            "cStandard": "c17",
            "cppStandard": "c++17",
            "intelliSenseMode": "windows-gcc-x64"
        }
    ],
    "version": 4
}
```


2. 创建编译任务 tasks.json

按 `Ctrl+Shift+P` → 输入 `tasks`, 选择 `Tasks:Configure Default Build Task`, 
再选择 `C/C++: g++.exe build active file`.

会生成 tasks.json 文件:


```json
{
    "tasks": [
        {
            "type": "cppbuild",
            "label": "C/C++: g++.exe build active file",
            "command": "C:/msys64/ucrt64/bin/g++.exe",
            "args": [
                "-fdiagnostics-color=always",
                "-g",
                "${file}",
                "-o",
                "${fileDirname}\\${fileBasenameNoExtension}.exe"
            ],
            "options": {
                "cwd": "C:/msys64/ucrt64/bin"
            },
            "problemMatcher": [
                "$gcc"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "detail": "compiler: C:/msys64/ucrt64/bin/g++.exe"
        }
    ],
    "version": "2.0.0"
}
```

`group.isDefault = true` 的意思是: 快捷键 `Ctrl+Shift+B` 可以运行该任务

3. 配置调试文件 launch.json

这里主要是为了在 .vscode 文件夹中产生一个 launch.json 文件，用来配置调试的相关信息。点击菜单栏的 Debug-->Start Debugging：

```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) Launch",
            //调试前执行的任务，就是之前配置的tasks.json中的label字段
            "preLaunchTask": "C/C++: g++.exe build active file",
            //配置类型，只能为cppdbg
            "type": "cppdbg",
            //请求配置类型，可以为launch（启动）或 attach （附加）
            "request": "launch",
            //调试程序的路径名称
            "program": "${fileDirname}\\${fileBasenameNoExtension}.exe",
            //调试传递参数
            "args": [],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            //true显示外置的控制台窗口，false显示内置终端
            "externalConsole": true,
            "MIMode": "gdb",
            "miDebuggerPath": "C:/msys64/ucrt64/bin/gdb.exe",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ]
        }

    ]
}
```

## 5 测试运行

新建 hello.cpp：

```cpp
#include <iostream>

using namespace std;

int main() {
    cout << "Hello VSCode C++!" << endl;
    return 0;
}
```

按 Ctrl+Shift+B 编译
按 F5 调试运行
