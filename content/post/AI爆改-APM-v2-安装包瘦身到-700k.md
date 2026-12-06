---
title: "AI爆改——APM v2 安装包瘦身到 700k"
date: 2026-11-21T15:38:02+08:00
avatar: /img/avatar.jpeg
categories:
  - Linux
tags:
  - Linux
draft: false
---

APM是由linglong-kill启发的 星火应用商店的跨发行版应用安装解决方案，可实现一处适配，处处运行。

<!--more-->

APM是由linglong-kill启发的 星火应用商店的跨发行版应用安装解决方案，可实现一处适配，处处运行。

![图片.png](https://storage.deepin.org/thread/202611210735228938_图片.png)

懒得写介绍了

官网：https://amber-pm.spark-app.store/

---

最开始APM只是一个demo，用来证明按照linglong-killer的设计思路可以非常简单地构建一套可用的容器包管理系统——甚至可以直接用 deb 实现，没必要开发那么复杂的东西。

所以APM最初只有容器挂载和应用启动功能，没有软件包管理功能——直接在宿主机安装 deb 就行了，依赖APM即可

后来给星火跨平台项目用了——Arch和Fedora没有apt啊，怎么办呢？那我自带一个Ubuntu Core 就完了！

所以APM v1.2 开始会自带一个Ubuntu，借用其中的apt来安装软件包，而为了在 Debian 上支持 apm install ，在 Debian 发行版上，也需要自带一个 Ubuntu

所以安装包膨胀到了40多M

> 如果你正在使用 APM v1 版本（apm --version 可以看到版本），那么 apm debug 可以进入这个 Ubuntu 环境

---

最近AI大爆发，有些内网环境的UOS、麒麟用户需要用新版的软件（比如Python 3.13 还有新版的一些GLibc应用），但是 APM v1 用的启动脚本会有转义问题，AI调APM应用参数容易出错，我就修了下——顺手让大肥鱼大人用一碗白米饭的代价直接写了一套兼容dpkg的包管理系统

https://gitee.com/amber-ce/amber-pm/releases/tag/v2.0.0-rc1

现在 APM v2 只需要 700k 即可运行，而且通用架构——一包配一切，x86 arm 和龙芯都用同一个包

![图片.png](https://storage.deepin.org/thread/202611210737192138_图片.png)

可以直接下载论坛附件

[apm_2.0.0~rc1_all.zip](https://storage.deepin.org/thread/202611210812429917_apm_2.0.0~rc1_all.zip "附件(Attached)")

```
shenmo-ikun@shenmo-ikun-PC:~$ apm debug
APM 调试信息（2.0.0~rc1）

== 主机 ==
内核:       Linux 6.18.60-arm64-gxde-desktop aarch64
发行版:     GXDE OS 25 (GXDE 25.5.1)
架构:       aarch64（APM 识别为 arm64）
桌面/会话:  Deepin / wayland
用户:       shenmo-ikun (uid=1000, euid=1000)
Shell:      /bin/bash
工作目录:   /home/shenmo-ikun
PATH:       /home/shenmo-ikun/.nvm/versions/node/v22.19.0/bin:/home/shenmo-ikun/.cargo/bin:/home/shenmo-ikun/.local/bin:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games:/sbin:/sbin
XDG 目录:   DATA_HOME=未设置 CONFIG_HOME=未设置 RUNTIME_DIR=/run/user/1000
权限:       非 root（安装/卸载需要 sudo）

== APM ==
版本:       2.0.0~rc1
程序目录:   /usr/libexec/apm
数据目录:   /var/lib/apm
配置目录:   /var/lib/apm/apm-conf
仓库地址:   https://d.spark-app.store/arm64-apm
仓库索引:   213 个包，更新于 2026-11-21 15:40:00
公钥:       /etc/apt/trusted.gpg.d/apm.gpg
签名校验:   启用
已安装:     4 个
  - amber-pm-trixie                  13.10.11           arm64
  - linuxqq                          3.2.35-54395       arm64
  - splayer                          3.1.1              arm64
  - wechat                           4.1.13.23~spark1   arm64
数据占用:   4.5G
下载缓存:   4.3M
配置覆盖:   /etc/apm/apt-fast.conf（已启用，优先于服务端 apt-fast.conf）
下载参数:   split=8 minsplit=1M piece=default retry=1 maxnum=5 maxconn=1
下载镜像:   5 个（https://erotica.spark-app.store/arm64-apm http://kirin.shenmo.tech:54144/arm64-apm ...）

== 运行环境 ==
bwrap:         /usr/bin/bwrap
fuse-overlayfs: /usr/bin/fuse-overlayfs
curl:          /usr/bin/curl
aria2c:        /usr/bin/aria2c
gpgv:          /usr/bin/gpgv
tar/xz/zstd:   /usr/bin/tar / /usr/bin/xz / /usr/bin/zstd

== base 环境 ==
  amber-pm-trixie                  2.1G [已初始化]
  apm                              24K [未初始化?]

== overlay 挂载 ==
  fuse-overlayfs on /run/user/1000/apm-run/linuxqq type fuse.fuse-overlayfs (rw,nosuid,nodev,noatime,user_id=1000,group_id=1000,default_permissions)
  fuse-overlayfs on /run/user/1000/apm-run/wechat type fuse.fuse-overlayfs (rw,nosuid,nodev,noatime,user_id=1000,group_id=1000,default_permissions)
  fuse-overlayfs on /run/user/1000/apm-run/splayer type fuse.fuse-overlayfs (rw,nosuid,nodev,noatime,user_id=1000,group_id=1000,default_permissions)

== 环境变量覆盖 ==
  APM_STATE_DIR=/var/lib/apm
  APM_SPARK_URL=https://d.spark-app.store
  APM_KEYRING=/etc/apt/trusted.gpg.d/apm.gpg
  APM_INSECURE=0
  APM_DEBUG=0
  APM_NO_TRIGGERS=0
  APM_DOWNLOAD_ENGINE=auto
```




