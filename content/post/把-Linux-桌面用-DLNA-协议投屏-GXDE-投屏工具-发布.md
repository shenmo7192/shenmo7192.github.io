---
title: "把 Linux 桌面用 DLNA 协议投屏： GXDE 投屏工具 发布"
date: 2026-08-08T22:06:05+08:00
avatar: /img/avatar.jpeg
categories:
  - Linux
tags:
  - Linux
draft: false
---

由于Linux下的无线网卡驱动常常缺少 Wifi Direct 支持，所以常规的 Miracast 经常不可用

<!--more-->

由于Linux下的无线网卡驱动常常缺少 Wifi Direct 支持，所以常规的 Miracast 经常不可用

为了改善这个情况，我突发奇想，用 ffmpeg 给 DLNA 推流，是否可以实现通过 DLNA 投屏呢？

最终成功了，向大家介绍： GXDE DLNA Caster ！

![1786195784138.png](https://storage.deepin.org/thread/202608081403462531_1786195784138.png)

支持投屏桌面或者本地媒体文件，会扫描所有的网卡，这样本地挂梯子或者Tailscale也不用担心找错了网卡识别不到投屏设备了

开源地址：https://gitee.com/GXDE-OS/gxde-dlna-caster

支持 DTK6 编译，微调 CMakeFile 和 debian/control 即可

下载：

![](https://storage.deepin.org/thread/202608081404557710_1786197712108.png)
