---
title: "GXDE OS 25.5Beta for Kirin9000C 更新"
date: 2026-08-25T01:31:08+08:00
avatar: /img/avatar.jpeg
categories:
  - Linux
tags:
  - Linux
draft: false
---

上一期：https://bbs.deepin.org.cn/zh/post/300843

<!--more-->

上一期：https://bbs.deepin.org.cn/zh/post/300843

---

更新：

![Screenshot_gxde-desktop-panel_20260825003648.png](https://storage.deepin.org/thread/202608241724263433_Screenshot_gxde-desktop-panel_20260825003648.png)

已知问题以及修复方案：

1. 安装时语言选择界面无法弹出——虽然英文也能用，但是这导致calamares安装时卸载spark-store而安装dde-store——即使 当前选择的语言是中文！calamares似乎不会依据选择的语言，而是当前环境语言选择是否安装spark-store
2. 全新安装，直接进wayland，从来没进过x11，按win无法弹出launcher，但是点击弹出后再按win可以消失
3. gxde-desktop-panel在dock下展示item的问题反复了
4. 最小化默认动画变成魔灯动画且无法在控制中心被更改——默认动画应当是缩放而不是魔灯，且应当可以在控制中心被修改
5. 部分应用需要手动 --disable-gpu 方可启动——这不是 GXDE 的问题，华为的驱动有问题，但仍需要解决，如 mihomo-party
6. wayland 下，Win A 窗口，点击选中窗口会杀死窗口，可能是关闭按钮的生效范围不对

---

临时解决：

* 安装完毕后，执行 sudo aptss update && sudo aptss install spark-store -y
* launcher问题似乎重启之后好了
* 其他的等我们推修复

---

下载地址：

可使用 ventoy 安装

链接: [https://pan.baidu.com/s/1nmIJFsLOblsVhkuWQ3CLmg?pwd=0721](https://pan.baidu.com/s/1nmIJFsLOblsVhkuWQ3CLmg?pwd=0721) 提取码: 0721


