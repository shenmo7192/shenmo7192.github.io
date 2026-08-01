---
title: "GXDE Wayland 重新启航"
date: 2026-07-14T22:44:29+08:00
avatar: /img/avatar.jpeg
categories:
  - Linux
tags:
  - Linux
draft: false
---

咳咳，距离日用其实距离很远，现在是大问题没有，小问题不断，用起来非常别手

<!--more-->

![图片.png](https://storage.deepin.org/thread/202607141438256766_图片.png)

咳咳，距离日用其实距离很远，现在是大问题没有，小问题不断，用起来非常别手

dde-daemon需要大范围修改，大部分qt5的dtk2应用都会有奇奇怪怪的问题，需要更新到qt6才能部分修复，launcher，控制中心等也急需改造

但是很高兴，我们终于能启动wayland session了，能听音乐能开微信QQ

> 
争取在 treeland 之前完成 GXDE Wayland session 的 beta

加入内测的用户可以通过一些指令更新到最新的 wayland 进度，但暂时还不建议用

进度追踪：https://gitee.com/GXDE-OS/GXDE/issues/IK11KY

特别鸣谢 @CharOfString 为 GXDE 完成了大部分的 wayland 应用改造和 gxde-wlcom 的改造（包括改造样式以接近DDE 15风格，支持kwin协议、GXDE DTK DBlurEffect 以及 部分deepin treeland私有协议等）

> 
此外，对于麒麟芯片的实验性支持计划会在wayland session完成后逐步开展
