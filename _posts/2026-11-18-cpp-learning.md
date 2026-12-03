---
title: C++ Learning
key: 2026-11-18
tags: C++
---

让我们从一个小的 C++ 程序开始

<!--more-->

```cpp
#include <iostream>

int main() {
  std::cout << "Hello, World!" << std::endl;
  return 0;
}

```

**表达式** 会让编译器对某些事物进行运算. 运算会产生一个**结果**. 同时还有可能会有**副作用** -- 也就是说, 副作用不是结果的直接部分, 但它会影响程序或系统环境的状态.

例如 `3 + 4` 是一个表达式, 它产生的结果是 7, 这个运算没有副作用. 而 `std::cout << "Hello, world!" << std::endl` 就是一个有副作用的表达式, 他会把 "Hello, World!" 写进标准输出流而且会结束当前行.

```sh
g++ -o hello_world hello_world.cpp 
```


```cpp
#include <iostream>
#include <string>

int main() {
    std::cout << "Please enter your first name: ";
    std::string name;
    std::cin >> name;
    std::cout << "Hello, " << name << "!" << std::endl;
    return 0;
}
```


and

```cpp
#include <iostream>
#include <string>

int main() {
    std::cout << "Please enter your first name: ";
    std::string name;
    std::cin >> name;

    const std::string greeting = {"Hello, " + name + "!"};

    const std::string spaces(greeting.size(), ' ');
    const std::string second = "* " + spaces + " *";

    const std::string first(second.size(), '*');

    std::cout << std::endl;
    std::cout << first << std::endl;
    std::cout << second << std::endl;
    std::cout << "* " << greeting << " *" << std::endl;
    std::cout << second << std::endl;
    std::cout << first << std::endl;
    return 0;
}
```
