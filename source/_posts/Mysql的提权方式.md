---
title: "Mysql的提权方式"
date: 2026-10-28 16:06:27
categories:
  - 网络安全
  - 应急响应
  - 知识补充
tags:
  - 应急响应
---

<!-- more -->

参考文章：[MySQL提权 - Yuy0ung - 博客园](https://www.cnblogs.com/yuy0ung/articles/18296842)

# 一、UDF提权

UDF

全称为user defined function，用户自定义函数

用户可以添加自定义的函数到Mysql中，已达到功能扩充，调用方式与一般系统自带的函数相同，例如contact()，user()，version()等函数。

### UDF提权的作用

渗透过程中，拿下一台低权限的主机shell（尤其是windows）时，有些操作无法进行，而此时本地恰好存在mysql数据库，且mysql是root权限 (windows中mysql一般都是管理员权限)，就可以通过新建管理员用户等操作实现提权即udf提权，也可以称为通过mysql获得管理员权限

### 动态链接库

动态链接库：是吧程序代码中会使用的函数编译成机器码，保存在.dll文件中。在编译时，不会把函数的机器码复制一份可执行

注：在linux中对应为so文件





利用条件以及数据库版本问题


获得一个mysql数据库账号（最好是root），拥有insert、delete权限，拥有将xxx.dll写入相对应目录的权限

查看版本：





```
select version();
```

查看secure-file-priv是否有目录限制，执行：





```
show global variables like "secure%";
```

当secure_file_priv 的值为 NULL ，表示限制mysqld 不允许导入|导出，无法进行提权


当secure_file_priv 的值为 c:/ ，表示限制 mysqld 的导入|导出只能发生在c盘目录下，无法进行提权


当 secure_file_priv的值没有具体值时，表示不对 mysqld 的导入|导出做限制，可以提权


查看plugin目录是否存在：

```
select @@plugin_dir;#或show variables like 'plugin%';
```

udf利用的其中一步，是要将我们的xxx.dll文件上传到mysql检索目录中，mysql各版本的检索目录有所不同：





| 版本 | 路径 | 
| -- | -- |
| MySQL < 5.0 | 导出路径随意 | 
| 5.0 <= MySQL < 5.1 | 需要导出至目标服务器的系统目录（如：C:\windows\system32\） | 
| 5.1 < MySQL | 必须导出到MySQL安装目录下的 | 


版本大于5.1的时候，lib\plugin文件夹的创建方法：





```
select @@basedir;
#查找到mysql的目录
 
select 'It is dll' into dumpfile 'C:\\Program Files\\MySQL\\MySQL Server 5.1\\lib::$INDEX_ALLOCATION';
#利用NTFS ADS创建lib目录
 
select 'It is dll' into dumpfile 'C:\\Program Files\\MySQL\\MySQL Server 5.1\\lib\\plugin::$INDEX_ALLOCATION';
#利用NTFS ADS创建plugin目录
```