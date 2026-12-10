---
title: C++ 中的输入和输出
key: 2026-12-10
tags: C++
---

我们一起学习一下

<!--more-->

输入输出在 C++ 开发中非常常用. C++ 把输入输出进行了统一.

- 控制台输出 ostream
- 控制台输入 istream
- 字符串输入/输出/拼接 iostream
- 文件输入/输出


## 控制台输出 ostream

### `cout` / `cerr` 输出格式

`cout`, 是一个 ostream 对象.:
- 1, Standard Output (STDOUT)
- 有缓冲

`cerr`:
- 2, STandard Error Output (STDERR)
- 无缓冲


```c++

#include <iostream>
using namespace std;

int main(int argc, char** argv) {

    cout << 100 << endl; // 默认 10 进制
    cout << oct << 100 << endl; // 8 进制
    cout << hex << 100 << endl; // 16 进制
    cout << dec << 100 << endl; // 恢复回 10 进制

    cout << true << "." << false << endl; // 输出 0.1
    cout << boolalpha << true << "." << false << endl; // 输出 true.flase 
    return 0;
}
```
### `cout` 无格式输出

- 写字符 ch 到输出流.
- 输出无格式整块内容.


```c++
basic_ostream& put(char_type ch);
ostream& put(char ch);

basic_ostream& write(const char_type* s, std::streamsize count);
ostream& write(const char* s, long long count);
```

```c++
int main(int argc, char** argv) {
    cout << ":: 无格式输出 ::" << endl;

    cout.put('A').put('B').put(67).put(68).put('\n');
    cout.write("123", 3).write("\n", 1);
    string str = "teststring";
    cout.write(str.c_str(), str.length());
    std::cout << "Wo " << std::flush; // 刷新缓冲区
    std::cout << "Kao" << std::endl; // 刷新缓冲区还加一个换行符.
    
    return 0;
}
```
### 标准输出和错误输出重定向到文件

这个使用控制台指令就可以.

```sh
test > 1.txt
test 1> file.out 2>file.err
test > file.txt 2>&1

```

## 控制台输入 istream/cin

- 单行输入 `getLine`
- 单个字符输入 `get`
- 格式化输入和错误处理

```c++

int main(int argc, char** argv) {

    for (;;) {
        cout << "请输入数字: " << flush;
        int x{ 0 };
        
        cin >> x;
        //if (cin.rdstate() == std::ios_base::failbit) 
        if(cin.fail()) {
            cin.clear(); // 恢复状态位正常
            string line;
            getline(cin, line); // 把错误取出来
            cout << "cin fail. " << line << endl;
            continue;
        }
        else {
            cout << "你输入了: " << x << endl;
        }
    }
    // 单个字符输入 get
    cout << "单个字符输入 get" << endl;
    string cmd;
    for (;;) {
        char c = cin.get(); // 每次接收一个字符
        if (c == '\n' or c == ';') {
            if (cmd == "exit") {
                break;
            }
            cout << "Cmd: " << cmd << endl;
            cmd = "";
            continue;
        }
        cmd += c;
        // cout << "Get :" << c << endl;
    }
    
    // 单行输入 getLine 1
    cout << "单行输入 getLine" << endl;
    for (;;) {
        string line;
        getline(cin, line); // 直接用 getline
        if (line == "exit") {
            break;
        }
        cout << "GetLine: " << line << endl;
    }

    // 单行输入 getLine 2
    cout << "单行输入 cin.getLine" << endl;
    for (;;) {
        char buf[1024]{};
        cin.getline(buf, sizeof(buf) - 1);
        cout << "Receive: " << buf << endl;
        if (strstr(buf, "exit")) {
            break;
        }

    }

    return 0;
}
```

`cin` 操作完成后, 有个判断函数:  `good()`, `fail()`, `eof()`, `bad()` 判断状态.

`cin.rdstate()` 
- `goodbit`: 无错误 0
- `badbit`: 不可恢复的流错误 1
- `failbit`: 输入/输出操作失败 (格式错误) 2
- `eofbit`: 关联的输出序列已抵达文件末尾 3



## 字符串输入/输出/拼接 iostream stringstream

常见用法:
- 拼接字符串
- 处理字符串: 格式化输入
- 处理字符串: 按行读取

```c++
#include <sstream>

int main(int argc, char** argv) {
    // stringstream 格式输入
    {
        string data = "test1 test2 test3";
        stringstream ss(data);
        string tmp;
        ss >> tmp; cout << tmp << ",";
        ss >> tmp; cout << tmp << ",";
        ss >> tmp; cout << tmp << ",";
        cout << endl;
    }
    // stringstream 单行读取
    {
        string data = "test1 test2 test3\ntest4 test5 test6\ntest7 test8 test9";
        string line;
        stringstream ss(data);
        for (;;) {
            getline(ss, line);
            cout << "line: " << line << endl;
            if (ss.eof()) break;
        }
    }

    // stringstream 基础用法
    {
        stringstream ss;
        ss << "test stringstream: " << 100;
        ss << true;
        cout << ss.str() << endl;

        ss << boolalpha;
        ss << hex;
        ss << '\n' << false << " " << 100 << endl;
        ss << noboolalpha;
        ss << dec;

        ss.str(""); // 清空
    }

    return 0;
}
```

## 文件输入/输出

- `fstream`/`ifstream`/`ofstream`
- 打开关闭文件

```c++
std::ifstream f("test.txt");
f.open("test.txt");
void close();
is_open
```
  
- 文件打开模式 `openmode`
  - `app`: 每次写入前寻位到流结尾 (追加)
  - `binary`: 二进制模式打开
  - `in`: 为读取打开
  - `out`: 为写入打开
  - `trunc`: 在打开时舍弃流的内容 (默认方式)
  - `ate`: 打开后立即寻位到流结尾 (读, 知道文件的大小了.)
- 文件状态 `iostate`
  - `goodbit`: 无错误
  - `badbit`: 不可恢复的错误
  - `failbit`: 输入/输出操作失败(格式化或提取错误)
  - `eofbit`: 关联的输出序列已达文件结尾
- 移动文件读写位置 `seekdir`
  - `beg`: 流的开始
  - `end`: 流的结尾
  - `cur`: 流位置指示器的当前位置
  - `seekg(off_type off, std::iso_base::seekdir dir)`, `pos_type tellg()` (g == get, p == put)
  - `seekp(off_type off, std::ios_base::seekdir dir)`, `pos_type tellp()`
- 读写文件
  - 格式化读写 `<<` `>>`
  - `read`, `std::streamsize gcount()` 获取读到多少内容.
  - `write`
- 将输入缓冲区与关联数据源同步
  - `sync()`
  - `flush()`

... 待补充 ...

## 日志模块实战


## 参考(and 照抄)

- 夏老师的视频.
