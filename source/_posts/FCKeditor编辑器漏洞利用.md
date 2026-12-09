---
title: "FCKeditor编辑器漏洞利用"
date: 2026-10-28 16:06:26
categories:
  - 网络安全
  - 应急响应
  - 知识补充
tags:
  - 应急响应
---

<!-- more -->

## FCKeditor编辑器文件上传绕过

### 配合IIS6.0解析漏洞上传

一、判断FCKeditor版本





常见判断版本的网址：　　/FCKeditor/_whatsnew.html





/FCKeditor/editor/dialog/fck_about.html　

二、判断FCKeditor的上传界面　





常见判断上传界面的网址：/FCKeditor/editor/filemanager/connectors/test.html





/FCKeditor/editor/filemanager/connectors/uploadtest.html

### 方法一：00截断上传





尝试one.asp.jpg进行上传（发现报错，需要修改配置文件）