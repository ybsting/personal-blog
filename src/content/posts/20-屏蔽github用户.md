---
title: "屏蔽github用户"
date: 2026-12-24
description: "搜索时屏蔽github上指定用户发布的项目。"
---

## 1. 问题背景

最近使用github搜索项目时，经常发现一些恶心用户发布的搜索无关的恶心项目。试图屏蔽。

## 2. 解决方案

首先github平台本身没有好的机制可以屏蔽。虽然有用户提出过需求，但是截止目前，官方没有提供屏蔽的手段。

搜索资料，在浏览器安装脚本是较为方便的手段。

gpt为我推荐了`GitHub 中文化`脚本。这款脚本除了支持汉化，还支持净化搜索，自带内置规则黑名单，也支持自定义规则。

脚本链接：

- edge 浏览器：
https://microsoftedge.microsoft.com/addons/detail/github-%E4%B8%AD%E6%96%87%E5%8C%96/ahhkmjnecgfpaegcfpolmlfijmldhmbk

- Chrome 浏览器：
https://chromewebstore.google.com/detail/github-chinese/bgjbinlidnenibphgepagdkodcohgibe

如果想要跨设备共享屏蔽黑名单：可以不同的设备登录同一个edge账号，这样可以同步插件信息；也可以在云端保存一个黑名单，不同设备浏览器插件都调用获取该黑名单信息。

## 3. 题外话

edge推送的年度回顾，回顾内容竟然是edge一年的进步，而非edge与用户的一年。