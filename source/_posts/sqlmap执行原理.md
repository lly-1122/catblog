---
title: "sqlmap执行原理"
date: 2026-10-28 16:06:27
categories:
  - 网络安全
  - 应急响应
  - 知识补充
tags:
  - 应急响应
---

<!-- more -->

## sqlmap --os-shell执行原理（mysql数据库

对于mysql数据库来说，--os-shell）

对于mysql数据库来说，--os-shell的本质就是写入两个shell文件，其中一个可以让我们用来执行命令，而另外一个，如果在网站访问的话，可以让我们上传文件。

说道写入shell，就要说一下两个限制条件，首先，我们需要知道上传的文件的两个限制条件，首先我们要知道网站的绝对路径（我们的shell写入到哪里），然后要有导入导出的权限。

导入导出的权限在mysql数据库中是由secure_fie_priv参数来控制的，当这个参数 后面为null时，表示不允许导入和导出，如果具体文件夹时，表示仅允许在这个文件夹下导入导出，如果后面没有值（为空）时，表示可以任何文件夹下导入导出。空字符串（即 ''）与 NULL 不同。空字符串代表该变量已被明确设置为 "空值"，而不是完全未设置。

例如：

```sql
secure_file_priv = ''
```

可以参考这篇文章[sqlmap --os-shell执行原理（mysql篇） - 小明-o3rr0r - 博客园](https://www.cnblogs.com/Xiaoming0/p/13951894.html)