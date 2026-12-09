---
title: "linux系统文件"
date: 2026-10-28 16:06:29
categories:
  - 网络安全
  - 应急响应
  - 知识补充
tags:
  - 应急响应
---

<!-- more -->

/etc/passwd 文件示例





```bash
root:x:0:0:root:/root:/bin/bash
alice:x:1001:1001:Alice Smith:/home/alice:/bin/bash
bob:x:1002:1002:Bob Johnson:/home/bob:/bin/bash
```

- root 用户：


- 
用户名：root


- 
密码占位符：x（表示密码在 /etc/shadow 中）


- 
用户 ID (UID)：0


- 
组 ID (GID)：0


- 
用户描述：root


- 
主目录：/root


- 
登录 shell：/bin/bash


- 
alice 用户：


- 
用户名：alice


- 
密码占位符：x


- 
用户 ID (UID)：1001


- 
组 ID (GID)：1001


- 
用户描述：Alice Smith


- 
主目录：/home/alice


- 
登录 shell：/bin/bash


- 
/etc/shadow 文件示例





```bash
root:$6$randomsalt$hashedpassword:18264:0:99999:7:::
alice:$6$randomsalt$hashedpassword:18264:0:99999:7:::
bob:$6$randomsalt$hashedpassword:18264:0:99999:7:::
```

- root 用户：


- 
用户名：root


- 
加密后的密码：$6$randomsalt$hashedpassword


- 
上次更改密码的日期：18264（自 1970 年 1 月 1 日以来的天数）


- 密码最小使用期限：0（可以立即更改）


- 
密码最大使用期限：99999（密码永不过期）


- 
密码过期前的警告天数：7


- 
密码过期后的宽限天数：空（表示无宽限期）


- 
账户过期日期：空（表示永不过期）


- 
保留字段：空


- 
alice 用户：


- 
用户名：alice


- 
加密后的密码：$6$randomsalt$hashedpassword


- 
上次更改密码的日期：18264


- 
密码最小使用期限：0


- 
密码最大使用期限：99999


- 
密码过期前的警告天数：7


- 
密码过期后的宽限天数：空


- 
账户过期日期：空


- 
保留字段：空