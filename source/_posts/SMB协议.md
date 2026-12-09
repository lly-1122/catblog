---
title: "SMB协议"
date: 2026-10-28 16:06:06
categories:
  - 网络安全
  - 应急响应
  - 知识补充
tags:
  - 应急响应
---

<!-- more -->

在这之前先来了解了解NetBIOS

## NetBIOS是什么？

NetBIOS（网络基本输入输出系统）诞生于1983年，由IBM开发，最初用于局域网（LAN）中实现计算机之间的通信。他是一组应用程序编程接口

（API），允许程序在网络上发送和接收数据。

### 基本定义

- 非路由协议：NetBIOS本身不依赖IP协议，而是直接工作在数据链路层（如以太网），因此无法跨越不同子网（需配合NetBIOS over TCP/IP实现跨网段通信）。

- 名称解析为核心：通过每台计算机分配唯一的NetBIOS名称（如Computer1），实现设备间的寻址和通信。

### 关键组件

NetBIOS协议包含三个核心服务：

- 名称服务（Name Service）：注册和解析NetBIOS名称（通过广播或WINS服务器）。

- 会话服务（Session Service）：建立和维护计算机之间的连接（如文件传输）。

- 数据服务（Datagram Service）：无法连接通信（如广播消息）。

## NetBIOS作用

### 局域网内的设备发现与通信

- 名称注册与解析：计算机在启动时向网络注册自己的NetBIOS名称（如COMPUTER1），其他设备通过名称找到目标计算机。

- 支持早期网络应用：Windows文件共享（SMB）、打印机共享、远程管理（如net use命令）等功能依赖NetBIOS。

### 支持SMB协议的基础

- 在Windows NT和早起版本中，SMB协议（文件共享）基于NetBIOS实现，**使用139端口（NetBIOS Session Service）。**

- 例如，通过\\Computer1\share访问共享文件夹，需要NetBIOS名称解析。

### 兼容性保障

- 在混合网络（新旧设备共存）中，NetBIOS不支持现代协议（如DNS）的老旧系统提供通信能力

## NetBIOS的工作原理

### 名称解析

- 广播方式：计算机在局域网内广播自己的名称，其他设别监听并记录（无需中心服务器）。

- WINS服务器：在大型网络中，使用Windows Internet Name Service（WINS）集中管理NetBIOS名称和IP的映射，避免广播风暴。

### 会话建立

- 两台计算机通过NetBIOS名称建立会话后，可以传输文件或执行远程操作（如net send消息）。

数据传输

- 无连接通信，适用于广播通知（如服务状态更新）。

## NetBIOS不足

- 依赖广播通信，扩展性差

- 安全性薄弱

	- 明文传输

	- 名称劫持

	- 信息泄露（nbtstat）

- 依赖中心化服务（WINS）

- 与现代网络协议不兼容

- 性能瓶颈

## NetBIOS的现代替代方案

### DNS（域名系统

- 提供全局名称解析，支持IPv4/IPv6，无需依赖广播或WINS服务器。

- 例如，通过compter1.example.com替代NetBIOS名称Computer1

### SMB over TCP/IP（445端口

现代Windows系统默认使用445端口直接通过TCP/IP运行SMB协议，不在依赖NetBIOS Session Service（139端口）。

### Active Directory（AD）

提供集中化身份验证和资源管理，取代NetBIOS分散式名称服务器。

## 如何禁用NetBIOS（提升安全性）


### Windows系统





#### 禁用NetBIOS over TCP/IP：





1. 打开“网络连接属性” → “Internet协议版本4 (TCP/IPv4)” → “高级” → “WINS”选项卡 → 选择“禁用TCP/IP上的NetBIOS”。





#### 关闭139端口：


- 通过防火墙阻止139端口的入站和出站流量。





- 停用相关服务：


- 禁用“TCP/IP NetBIOS Helper”服务（服务名称：lmhosts）。





#### 企业网络


- 使用组策略（GPO）**统一禁用NetBIOS**，强制使用DNS和SMB over TCP/IP。


- **部署IPS/IDS监控NetBIOS相关流量**，防止攻击。

## 1、什么是SMB协议？


SMB（全称是Server Message Block）是一个协议服务器信息块，它是一种客户机/服务器、请求/响应协议，通过SMB协议可以在计算机间共享文件、打印机、命名管道等资源，电脑上的**网上邻居**就是靠SMB实现的；SMB协议工作在**应用层**和**会话层**，可以用在TCP/IP协议之上，SMB使用TCP139端口和TCP445端口。

## 2、SMB工作原理是什么？

- 首先客户端发送一个SMB negport请求数据包，并列出它所支持的所有SMB协议版本。服务器收到请求消息后响应请求，并列出系统使用SMB的协议版本。如果没有可以使用的协议版本则返回0XFFFFH，结束通信。

- 协议确定后，客户端进程向服务器发起一个用户或共享的认证，这个过程是通过发送SessetupX请求数据包实现的。客户端发送一对用户名和密码或一个简单密码到服务器，然后通过服务器发送一个SessetupX应答数据包来允许或拒绝本次连接。

- 当客户端和服务器完成磋商和认证之后，他会发送一个Tcon或TconX SMB数据包，并列出他想访问的网络资源名称，之后会发送一个TconX应答数据包表示此次连接是否接受或拒绝。

- 连接相应的资源后，SMB客户端就能通过open SMB打开一个文件，通过read SMB读取文件，通过write SMB写入文件，通过close SMB关闭文件。

# 安全问题：

## 永恒之蓝

永恒之蓝（Eternal Blue）是一种利用Windows系统**SMBv1协议**漏洞（**MS17-010**）进行攻击的恶意工具，其核心原理就是通过**缓冲溢出**实现**远程代码执行**，进而完全控制目标计算机。以下是其工作原理：

## 1.漏洞背景：SMBv1协议的缺陷

- SMB协议：Windows系统用于文件共享、打印机共享的协议，默认使用445端口（现代一般用445端口，通过SMB over TCP/IP直接共享）。

- 漏洞根源：SMBv1在处理某些特定请求（如**SMB_COM_TRANSACTION2命令**）时，未对输入**数据长度**进行严格校验，导致缓冲区溢出。

现代2025/03/02 11:29基本上不适用SMB_COM_TRANSACTIONS2这个命令传输大量数据（现代：如 SMB2 READ 和 SMB2 WRITE）

## 2. 攻击流程

### 步骤1：发送恶意SMB数据包

- 攻击者向目标主机的445端口发送特质的SMBv1请求包。

- 数据包中包含超长且精心构造的字段（如**Transaction2请求**的S**econdarOffset**和**TotalDataCount参数**），目的是出发缓冲区溢出。

### 步骤2：出发缓冲区溢出

- 目标系统的SMB服务在解析恶意数据包时，由于**未检查数据长度**，导致**内存越界写入**。

- 溢出的数据**覆盖**了内存中的**关键区域**（如**函数返回地址**或**函数指针**），从而**劫持程序执行流程**。

### 步骤3：执行Shellcode

- 攻击者在溢出的数据中嵌入一段Shellcode（恶意机器码），通过覆盖内存将程序执行流指向这段代码。

- Shellcode的作用：

	- 创建系统权限的线程（如SYSTEM权限）。

	- 植入后门（如反向连接攻击者的服务器）。

	- 部署恶意负载（如勒索病毒WannaCry）。

### 步骤4：权限提升与横向移动

- 利用Windows内核的漏洞（如**DoublePulsar后门**），将权限提升至最高级别（SYSTEM）。

- 扫描内网中其他**未修复漏洞**的主机，通过SMB漏洞重复上述过程，实现**自动化传播**。

## 3.关键技术细节

### （1）缓冲区溢出设计

- 溢出位置：攻击者通过构造Transaction2请求的Data字段，覆盖了SMB服务进程（srv.sys）的内存池（Pool Memory）。

- 内存布局操控：利用Windows内核内存分配机制（如大小内存池的交替分配），精准覆盖关键数据。

### （2）Shellcode 的隐身性


- 无文件攻击：Shellcode 直接注入内存执行，**无需在磁盘写入文件**，**避免被传统杀毒软件检测**。





- 代码混淆：使用**加密**或分**段加载技术**绕过行为**监控**。

### （3）传播机制


- 局域网扫描：感染一台主机后，自动扫描内网中开放 445 端口的其他主机。


- 蠕虫式扩散：无需用户交互，通过漏洞自动传播。

如果想要了解永恒之蓝的历史，可以去看看勒索病毒Wannacry事件的经过：

[什么是 WannaCry 勒索软件攻击？ | Cloudflare](https://www.cloudflare-cn.com/learning/security/ransomware/wannacry-ransomware/#:~:text=2017%20%E5%B9%B4%205%20%E6%9C%88%2012%20%E6%97%A5%EF%BC%8CWannaCry%20%E5%8B%92%E7%B4%A2%E8%BD%AF%E4%BB%B6%E8%A0%95%E8%99%AB%E4%BC%A0%E6%92%AD%E5%88%B0%20150,%E7%9F%A5%E5%90%8D%E7%9A%84%E5%8F%97%E5%AE%B3%E8%80%85%E5%8C%85%E6%8B%AC%20FedEx%E3%80%81Honda%E3%80%81Nissan%20%E5%92%8C%E8%8B%B1%E5%9B%BD%E5%9B%BD%E5%AE%B6%E5%8D%AB%E7%94%9F%E6%9C%8D%E5%8A%A1%E7%B3%BB%E7%BB%9F%20%28NHS%29%EF%BC%8C%E5%90%8E%E8%80%85%E8%A2%AB%E8%BF%AB%E5%B0%86%E5%85%B6%E9%83%A8%E5%88%86%E6%95%91%E6%8A%A4%E8%BD%A6%E8%BD%AC%E7%A7%BB%E5%88%B0%E5%A4%87%E7%94%A8%E5%8C%BB%E9%99%A2%E3%80%82%20%E5%9C%A8%E6%94%BB%E5%87%BB%E5%8F%91%E7%94%9F%E5%90%8E%E7%9A%84%E5%87%A0%E4%B8%AA%E5%B0%8F%E6%97%B6%E5%86%85%EF%BC%8CWannaCry%20%E8%A2%AB%E6%9A%82%E6%97%B6%E8%A7%A3%E9%99%A4%E4%BA%86%E3%80%82%20%E4%B8%80%E4%BD%8D%E5%AE%89%E5%85%A8%E7%A0%94%E7%A9%B6%E4%BA%BA%E5%91%98%E5%8F%91%E7%8E%B0%E4%BA%86%E4%B8%80%E4%B8%AA%E2%80%9C%E8%87%AA%E6%AF%81%E5%BC%80%E5%85%B3%E2%80%9D%EF%BC%8C%E5%9F%BA%E6%9C%AC%E4%B8%8A%E5%85%B3%E9%97%AD%E4%BA%86%20%E6%81%B6%E6%84%8F%E8%BD%AF%E4%BB%B6%E3%80%82)