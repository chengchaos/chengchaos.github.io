---
title: 修改 MySQL 数据库存储位置
key: 2026-12-10
tags: MySQL
---

修改 MySQL 数据库存储位置主要通过修改配置文件 my.ini 或 my.cnf 的 `datadir` 参数，并迁移数据文件实现

<!--more-->

## Windows 系统操作步骤

1. 查看当前数据目录

打开 Navicat 或命令行执行 `show variables like 'datadir'`; 可以查看当前数据库文件存储路径 

2. 停止 MySQL 服务

3. 创建新存储目录

在目标盘（如 D 盘）创建对应目录，例如 `D:\ProgramData\MySQL\MySQL Server 8.0\Data`

复制数据文件
将原数据目录下的 Data 文件夹复制到新目录，注意复制而非剪切，以防操作失败 

4. 修改配置文件

使用 VSCode 或专用 ini 编辑器打开 my.ini 文件，找到 `datadir` 参数，将路径修改为新目录，例如

```sh
 D:\ProgramData\MySQL\MySQL Server 8.0\Data 
```

避免使用记事本直接修改可能导致编码问题。

5. 重启 MySQL 服务并验证

启动 MySQL 服务后，再次执行 `show variables like 'datadir'`; 确认路径已修改成功。可尝试打开数据库表验证数据完整性 。

## Linux 系统操作步骤

1. 创建新数据目录

```sh
mysql -u root -p
Enter password: 
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 8.0.46 MySQL Community Server - GPL

Copyright (c) 2000, 2026, Oracle and/or its affiliates.

Oracle is a registered trademark of Oracle Corporation and/or its
affiliates. Other names may be trademarks of their respective
owners.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

mysql> show variables like 'datadir';
+---------------+-----------------+
| Variable_name | Value           |
+---------------+-----------------+
| datadir       | /var/lib/mysql/ |
+---------------+-----------------+
1 row in set (0.00 sec)

sudo mkdir -p /data/mysql/lib/mysql

```

2. 停止 MySQL 服务

```sh
systemctl stop mysql.service
```

3. 备份并复制数据

```sh
cp -a /var/lib/mysql/* /bigdata/new_mysqldata/
```

4. 编辑 /etc/my.cnf 或 /etc/mysql/my.cnf，将 datadir 设置为新目录：

```ini
datadir=/bigdata/new_mysqldata
```

5. 调整权限

确保 MySQL 用户对新目录有读写权限：

```sh
chown -R mysql:mysql /bigdata/new_mysqldata
```

6. 重启 MySQL 并验证

```sh
systemctl start mysql.service
show databases;
show variables like '%datadir%';
```

7. 清理旧数据目录

确认新目录正常运行后，可将旧数据目录移动或删除 

## 注意事项
Windows 系统下修改数据目录可能受权限或 AppArmor 限制，需要确保 MySQL 服务有访问新目录的权限。

修改配置文件时，建议使用支持 UTF-8 或 ANSI 的编辑器，避免保存格式错误导致服务无法启动。

操作前务必备份数据，以防迁移过程中出现意外。

通过以上步骤，可以安全地将 MySQL 数据库存储位置迁移到新的磁盘或目录，释放系统盘空间或优化存储性能。

## 参考(and 照抄)

- Bing
