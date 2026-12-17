---
title: MSVC MySQL
key: 2026-12-15
tags: MySQL C++
---

MSVC 开发 MySQL 应用.

<!--more-->
## 配置

### 1. 配置头文件路径

路径：C/C++ → 常规 → 附加包含目录

填入：你的Connector路径\include, 例如

```sh
C:\Program Files\MySQL\MySQL Connector C++ 8.0\include
```


### 2. 配置库文件路径

路径：链接器 → 常规 → 附加库目录

填入：你的Connector路径\lib64\vsNN（64位）或 lib\vsNN（32位）, 例如:

```sh
C:\Program Files\MySQL\MySQL Connector C++ 8.0\lib64
```

### 3. 指定要链接的库

路径：链接器 → 输入 → 附加依赖项

动态链接填：mysqlcppconn.lib（旧版 JDBC API）或 mysqlcppconn8.lib（X DevAPI）, 例如:

```sh
"C:\Program Files\MySQL\MySQL Connector C++ 8.0\lib64\vs14\mysqlcppconn.lib"
```

## Debug

MySQL 的 Release dll 和 Debug dll 是两套不同的. 需要单独下载, 单独指定.

## 示例

```c++

#include <iostream>
#include <string>
#include <vector>


#include <mysql/jdbc.h>
#include <memory>

static void mysql_demo() {

    try {
        sql::Driver* driver = sql::mysql::get_driver_instance();
        std::cout << "Create Driver ... " << driver << " ... [OK]" << std::endl;

        std::unique_ptr<sql::Connection> conn(
            driver->connect(sql::SQLString("192.168.1.240:3306"),
                sql::SQLString("chengchao"),
                sql::SQLString("Mima2016")));
        std::cout << "connect to database ... [OK]" << std::endl;

        conn->setSchema("asp_demo");
        std::unique_ptr<sql::Statement> stmt(conn->createStatement());
        std::unique_ptr<sql::ResultSet> rset(
            stmt->executeQuery("SELECT * FROM asp_user")
        );
        while (rset->next()) {
            std::cout << "\tUsername: " << rset->getString("user_name") << std::endl;
            std::cout << "\tPassword:  " << rset->getString("pass_word") << std::endl;
        }

    }
    catch (sql::SQLException& e) {
        std::cerr << "Error: " << e.what()
            << " | Code: " << e.getErrorCode()
            << " | SQLState: " << e.getSQLState() << std::endl;
    }

}

```

然后, 还得把对应的 dll 文件复制到应用的目录.

## 参考(and 照抄)

- Bing


