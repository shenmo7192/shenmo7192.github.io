---
title: "适配擎云w515x / 麒麟9000C 的 GXDE OS 测试版发布"
date: 2026-08-15T17:51:28+08:00
avatar: /img/avatar.jpeg
categories:
  - Linux
tags:
  - Linux
draft: false
---

往期：

<!--more-->

往期：

https://bbs.deepin.org.cn/post/300643 硬件加速

https://bbs.deepin.org.cn/post/300382 初步适配

---


![20260815_17h44m54s_grim.png](https://storage.deepin.org/thread/202608150947147053_20260815_17h44m54s_grim.png)

经过长期的开发，GXDE  已完成了大部分的 wayland session 功能，实现了与x11 session 80%以上的体验共享，已可以日常使用

感谢 [@CharOfString](https://bbs.deepin.org.cn/user/328925) 的鼎力支持

在 deepseek 的帮助下，对 马良910 GPU 的基础硬件加速的支持也基本完善了，可以实现基本不卡顿掉帧的日常使用体验

因此，我制作了以下 ISO 安装包以分享给各位使用，无论是办公日用，还是作为服务器使用都可以替代老旧又收费的 UOS 或 银河麒麟

希望可以让老机重焕新生

可使用 ventoy 安装

链接: https://pan.baidu.com/s/1nmIJFsLOblsVhkuWQ3CLmg?pwd=0721 提取码: 0721

---

和普通 ISO 的区别：

* 9000C专用内核
* 安装了 gxde-hisi-9000c-compat 兼容包，hw-系列驱动包和libgl4es
* 默认使用 gxdm 而不是 lightdm
* 启动桌面时可在右下角选择使用 x11 或者 gxde-wlcom session 启动。推荐使用 wlcom 启动 Wayland, x11下无法使用加速
* 安装live的登录密码是 live
  
  ---

当前对此设备的支持仍在实验性支持中，不建议小白使用

建议使用时经常进行系统更新，开发组仍在持续修复 wayland 下的 bug

可能仍存在 https://bbs.deepin.org.cn/post/300382 提到的安装启动项时出错的问题，有相关设备的朋友可以

GXDE 25.4 以来的更新内容预览可见 https://gitee.com/GXDE-OS/GXDE/issues/IK8XNK


